# File storage and sync

> A Dropbox or Google Drive style service stores users' files durably and keeps them in sync across devices. The design splits every file into content-addressed chunks kept in a blob store, keeps file names, folders, versions and permissions in a separate metadata service, and uses a per-folder change log so each device can ask "what changed since I last looked?"

## Requirements

### Functional

- Upload, download, rename, move and delete files and folders, up to large files (tens of GB).
- A desktop client syncs a local folder automatically; mobile and web clients browse and download on demand.
- Edits on one device appear on the user's other devices within seconds.
- Version history: restore any version from the last 30 days, and recover deleted files.
- Share a file or folder with other users (viewer or editor), or by link.
- Handle conflicting edits made on two devices at the same time, including while offline.

### Non-functional

- **Durability above all**: never lose a file. Object stores are typically designed for eleven nines of annual durability, achieved with replication or erasure coding across facilities.
- **Bandwidth efficiency**: editing one page of a 1 GB file should not re-upload 1 GB.
- **Strongly consistent metadata**: two devices must agree on what the latest version of a file is.
- **Scales** to hundreds of millions of users and very large total storage.
- **Secure**: encryption in transit and at rest, and permission checks on every access.

## Capacity estimate

All numbers are estimates.

| Quantity | Arithmetic | Result |
|---|---|---|
| Registered users | assumption | 100 million |
| Daily active users | assumption | 10 million |
| Average stored per user | assumption | 2 GB |
| Logical storage | 100M x 2 GB | ~200 PB |
| Files per user | assumption | ~1,000 |
| File metadata rows | 100M x 1,000 | ~100 billion |
| Metadata size | 100B x ~500 B | ~50 TB, so it must be sharded |
| File changes per day | 10M DAU x 20 | 200 million |
| Change rate | 200M / 86,400 | ~2,300/s |
| Changed bytes per change | assumption, after chunk dedup | ~1 MB |
| Upload bandwidth | 200M x 1 MB / 86,400 | ~2.3 GB/s |
| Chunk size | fixed or average | ~4 MB |

The blob store dominates bytes; the metadata store dominates the number of operations and the consistency requirements. They are different problems, which is why they are separate systems.

## API

```text
POST /v1/uploads                   {"path": "/docs/plan.pdf", "size": 9437184,
                                    "chunks": ["sha256:ab12...", "sha256:cd34...", "sha256:ef56..."]}
     200 {"upload_id": "up_7", "missing": [{"hash": "sha256:cd34...", "put_url": "<presigned URL>"}]}

PUT  <presigned URL>                raw chunk bytes, sent directly to the blob store

POST /v1/uploads/{upload_id}/commit {"base_version": 41}
     200 {"file_id": "f_88", "version": 42}
     409 {"error": "conflict", "current_version": 43}

GET  /v1/files/{file_id}/content?version=42   -> chunk list with presigned GET URLs
GET  /v1/changes?namespace=ns_5&cursor=1834&timeout=60   long poll for changes
POST /v1/shares                    {"file_id": "f_88", "principal": "user_9", "role": "viewer"}
```

A **presigned URL** is a time-limited URL, signed by your service, that lets the client upload or download one specific object directly from the blob store without the bytes passing through your servers.

## Data model

**Metadata store** (sharded relational database, sharded by `namespace_id`). A **namespace** is a user's root folder or a shared folder; it is the unit of sharding, permissions and sync.

| Table | Key columns | Notes |
|---|---|---|
| `namespaces` | `namespace_id`, `owner_id` | Root folder per user, one per shared folder |
| `files` | `file_id`, `namespace_id`, `parent_id`, `name`, `is_dir`, `latest_version`, `deleted_at` | The folder tree |
| `file_versions` | `file_id`, `version`, `chunk_hashes` (ordered list), `size`, `content_hash`, `modified_by`, `device_id`, `created_at` | One row per saved version |
| `journal` | `namespace_id`, `seq`, `file_id`, `op`, `version` | Append-only change log, `seq` increases per namespace |
| `acl` | `namespace_id` or `file_id`, `principal_id`, `role` | Who may read or write |
| `share_links` | `token`, `file_id`, `role`, `expires_at`, `password_hash` | Link sharing |

**Chunk index** (key-value store): `chunk_hash -> {size, storage_key, ref_count}`.

**Blob store** (object storage): chunks stored under their hash, `chunks/ab/12/ab12...`. Immutable: a chunk with a given hash never changes.

## High-level design

```mermaid
flowchart LR
    subgraph CLIENT["Desktop client"]
        W["File watcher"] --> CH["Chunker and hasher"]
        CH --> LDB[("Local state DB")]
    end
    CLIENT -->|"metadata calls"| API["Metadata API"]
    CLIENT -->|"chunk bytes via presigned URLs"| BLOB[("Blob store")]
    API --> MDB[("Metadata DB, sharded by namespace")]
    API --> CIDX[("Chunk index")]
    API --> AUTH["Permission checks"]
    API --> NOTIFY["Change notifier"]
    NOTIFY -->|"long poll or WebSocket"| OTHER["User's other devices"]
    MDB --> ASYNC["Async workers: virus scan, thumbnails, search index"]
    GC["Chunk garbage collector"] --> CIDX
    GC --> BLOB
```

The client does a lot of the work: it watches the local folder, splits changed files into chunks, hashes them, and keeps a local database of what it believes the server has. The server's job is to keep authoritative metadata and to tell devices what changed.

Uploading an edited file:

```mermaid
sequenceDiagram
    participant Client
    participant API as Metadata API
    participant Blob as Blob store
    participant DB as Metadata DB
    participant Other as Other devices
    Client->>Client: chunk file, hash each chunk
    Client->>API: start upload with list of chunk hashes
    API->>API: check chunk index, which hashes are new
    API-->>Client: presigned URLs for the missing chunks only
    Client->>Blob: PUT missing chunks directly
    Client->>API: commit with base_version 41
    API->>Blob: verify chunks exist and sizes match
    API->>DB: txn - new version 42 if latest is still 41, append journal entry
    API-->>Client: committed version 42
    API->>Other: namespace changed, new seq
    Other->>API: get changes since my cursor
```

## Deep dives

### 1. Chunking, content hashing and dedup

Each chunk is identified by the SHA-256 hash of its bytes. This **content addressing** gives three things at once: integrity checks (re-hash and compare), deduplication (the same bytes always have the same name, so they are stored once), and cheap uploads (the server tells the client which hashes it already has).

**Fixed-size chunks** (every 4 MB) are simple, but inserting one byte at the start of a file shifts every boundary, so every chunk hash changes and the whole file is re-uploaded. **Content-defined chunking (CDC)** places boundaries where a rolling hash of the last few dozen bytes matches a pattern. Boundaries move with the content, so an insertion only changes the chunks around it.

```python
import hashlib
import random

rng = random.Random(7)
GEAR = [rng.getrandbits(32) for _ in range(256)]   # one random value per byte value
MASK = (1 << 12) - 1                                # boundary on average every ~4 KiB here


def fixed_chunks(data: bytes, size: int = 4096) -> list[bytes]:
    return [data[i:i + size] for i in range(0, len(data), size)]


def cdc_chunks(data: bytes, min_size: int = 1024, max_size: int = 16384) -> list[bytes]:
    """Gear-hash content-defined chunking. The shift ages old bytes out of the hash."""
    chunks, start, h = [], 0, 0
    for i, byte in enumerate(data):
        h = ((h << 1) + GEAR[byte]) & 0xFFFFFFFF
        size = i - start + 1
        if (size >= min_size and (h & MASK) == 0) or size >= max_size:
            chunks.append(data[start:i + 1])
            start, h = i + 1, 0
    if start < len(data):
        chunks.append(data[start:])
    return chunks


def hashes(chunks: list[bytes]) -> set[str]:
    return {hashlib.sha256(c).hexdigest() for c in chunks}


if __name__ == "__main__":
    original = random.Random(1).randbytes(200_000)
    edited = b"one inserted line\n" + original            # small insert at the front
    for name, fn in (("fixed", fixed_chunks), ("cdc", cdc_chunks)):
        before, after = hashes(fn(original)), hashes(fn(edited))
        print(f"{name}: {len(after - before)} of {len(after)} chunks must be uploaded")
```

Run it and the fixed chunker re-uploads every chunk, while CDC re-uploads only the first one or two. Production systems use larger chunks (around 4 MB) to keep the number of metadata entries manageable.

**Dedup scope** is a security decision, not just a storage one:

- **Global dedup** (across all users) saves the most space, but leaks information. If uploading a file finishes instantly, the uploader learns someone else already has that exact file, which can confirm the existence of a specific document. Attackers have also abused "I have hash X" claims to get files they never had.
- **Per-user or per-namespace dedup** still catches the common cases (the same file in two folders, re-uploads, unchanged chunks across versions) without the leak.
- If you do dedup globally, never trust the client's hash alone: the client must actually upload the bytes, or prove possession, before it is granted access to an existing chunk.

### 2. Metadata service vs blob store, and presigned uploads

| | Metadata service | Blob store |
|---|---|---|
| Holds | Names, tree, versions, ACLs, journal | Chunk bytes |
| Size | Tens of TB | Hundreds of PB |
| Access pattern | Many small transactional reads and writes | Large sequential reads and writes |
| Consistency | Strong, transactional per namespace | Immutable objects, so consistency is easy |
| Technology | Sharded relational database | Object storage with replication or erasure coding |

Bytes never pass through the API servers. The client uploads chunks straight to the blob store with presigned URLs, which keeps API servers small and cheap, and lets uploads use the blob store's full bandwidth. The commit step is what makes a version exist: the API checks that every referenced chunk is present (and matches its expected size and hash), then writes the version row and journal entry in one transaction. Chunks uploaded without a commit (a cancelled upload) are orphans that garbage collection removes after a grace period.

Large uploads are naturally **resumable**: if the connection drops, the client restarts the upload and the server reports which chunks it already has.

### 3. Sync and conflict handling

**The journal.** Every change to a namespace appends a row with the next `seq`. Each device stores a cursor (the last `seq` it applied) per namespace. To sync, it asks for entries after its cursor, applies them locally, and advances the cursor. To get changes quickly, devices hold a long poll or WebSocket open to the notifier, which only says "namespace 5 has new entries"; the device then fetches them. This keeps the notifier simple and the journal the single source of truth.

**Detecting conflicts.** Every commit carries `base_version`, the version the client started editing from. The commit is a conditional write: create version N+1 only if `latest_version` is still `base_version`. This is **optimistic concurrency control**: no locks, but a stale writer is detected.

**Resolving conflicts.** If the laptop and the phone both edit version 41 offline, the first to commit creates 42. The second gets 409. For arbitrary binary files, the server cannot merge them, so the standard approach is to **keep both**: the second device saves its copy as `plan (conflicted copy from Priya's laptop).pdf` and syncs both. Nothing is lost, and the human decides. Collaborative editors (documents, spreadsheets) avoid this by merging operations in real time, which is a different system.

Other cases to handle:

- **Edit vs delete**: one device deletes a file another edited. Prefer keeping the edited file; losing someone's work is worse than an unwanted file.
- **Rename and move** are metadata-only changes on `parent_id` and `name`; no chunks move.
- **Echo suppression**: when a device downloads a change, its own file watcher sees the write. The local state database records it as already synced so it is not uploaded again.

### 4. Versioning, sharing and encryption

**Versioning** is almost free with content addressing: a version is just an ordered list of chunk hashes, and unchanged chunks are shared between versions. Old versions are kept for the retention period. Deleting a file marks it deleted, so it can be restored. **Garbage collection** removes chunks no live version references, either with reference counts (decremented when versions expire) or with periodic mark-and-sweep. Reference counts drift after bugs and crashes, so systems that use them still run a periodic sweep to verify. Always delete with a delay: a chunk that looks orphaned might be part of an upload about to commit.

**Sharing and permissions.** Permissions attach to namespaces and folders and are inherited by everything inside. Sharing a folder with another user mounts that namespace in their tree; the metadata stays on the owner's shard, so both users see the same files and journal. Every metadata call checks the ACL, and presigned download URLs are issued only after that check, with short expiry (minutes). Share links are random, unguessable tokens with optional expiry and password, and revoking access deletes the ACL row or link.

**Encryption at rest** usually uses **envelope encryption**: each chunk (or file) is encrypted with its own data key, and data keys are themselves encrypted by a master key held in a key management service (KMS) that never leaves it. Rotating the master key means re-encrypting small data keys, not petabytes of data. Note the tension with dedup: if every user encrypts with their own key before upload (client-side, end-to-end encryption), identical files produce different ciphertext and dedup across users stops working, and the server can no longer generate previews or search content.

## Scaling and failure handling

- **Metadata sharding by namespace** keeps a folder's tree, versions and journal on one shard, so commits are single-shard transactions. Very large shared namespaces (a whole company's drive) can become hot and may need to be split by subtree.
- **Blob store** scales on its own; spread chunk keys using the hash prefix so no single key range gets all the writes.
- **Notifier** connections scale like chat gateways. If it goes down, clients fall back to polling the changes endpoint every few minutes; nothing is lost because the journal is authoritative.
- **Hot files** (a widely shared video) are served through a CDN using short-lived signed URLs.
- **Upload storms** after an outage: clients back off with jitter and the server can tell them to retry later.
- **Data integrity**: the server re-hashes chunks on upload and background scrubbers re-verify stored chunks, repairing from replicas when a checksum fails.

## Trade-offs

| Decision | Option A | Option B | Usual choice |
|---|---|---|---|
| Chunking | Fixed size (simple) | Content-defined (survives inserts) | Content-defined, or fixed for simplicity at first |
| Dedup scope | Global (max savings, leaks existence) | Per user or namespace (safe) | Per user or namespace |
| Conflicts | Last writer wins (loses data) | Keep both copies (no loss) | Keep both |
| Upload path | Through API servers (simple control) | Presigned direct to blob store (scales) | Presigned |
| Change notification | Polling (simple) | Long poll or WebSocket plus journal (fast) | Push a hint, pull from the journal |
| Encryption | Server-side envelope (features work) | Client-side end to end (privacy, no dedup or previews) | Server-side; end to end as an opt-in product |

## Common mistakes

- Storing file bytes in the metadata database, or metadata in the blob store.
- Re-uploading whole files on every change instead of only new chunks.
- Last-writer-wins on conflicts, silently overwriting a user's work.
- Deleting chunks as soon as their reference count hits zero, racing with in-flight uploads.
- Trusting a client's claim that it has a chunk hash, without the bytes, for global dedup.
- Long-lived presigned URLs or URLs issued before a permission check.
- Sending full file contents through the notification channel instead of a "something changed" hint.

## Interview angle

Split the problem early: "bytes go to a blob store via presigned URLs; everything else is metadata in a sharded database." Then talk chunking, the commit step, and the journal.

- **How do you avoid re-uploading a 1 GB file after a small edit?** Chunk it with content-defined boundaries, hash the chunks, ask the server which hashes are missing, upload only those.
- **Two devices edit the same file offline. What happens?** The first commit wins as the new version; the second gets a conflict on `base_version` and is saved as a conflicted copy, so nothing is lost.
- **How does a device learn about changes?** A per-namespace journal with monotonic sequence numbers; the device keeps a cursor and gets a push hint when its namespace changes.
- **How do you delete data safely with dedup?** Reference counts or mark-and-sweep over live versions, with a grace period before deleting, and periodic verification.
- **Why is global dedup risky?** It reveals whether someone else holds a file, and naive hash-only claims can grant access to data the client never had.

## Related notes

- [Caching and CDNs](../01-fundamentals/05-caching-and-cdns.md)
- [Databases and indexes](../01-fundamentals/06-databases-and-indexes.md)
- [Replication](../01-fundamentals/07-replication.md)
- [Sharding and consistent hashing](../01-fundamentals/08-sharding-and-consistent-hashing.md)
- [Consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md)
- [Security, authentication and authorization](../01-fundamentals/13-security-authn-and-authz.md)
- [Chat system](03-chat-system.md)
