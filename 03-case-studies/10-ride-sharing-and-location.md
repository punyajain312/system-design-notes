# Ride sharing and location

> A ride-sharing service (Uber, Lyft, Ola style) ingests a constant stream of driver locations, indexes them so it can answer "which available drivers are near this pickup?" in milliseconds, matches riders to drivers without assigning one driver twice, and tracks each trip through a strict state machine. Location data is high volume but short-lived, so it lives in memory, partitioned by geography.

## Requirements

### Functional

- Drivers go online and send their location every few seconds.
- Riders see nearby cars, get a fare and ETA estimate, and request a ride.
- The system matches the request to a suitable driver, who can accept or decline.
- Both sides see each other's live location during pickup and the trip.
- Trip lifecycle: requested, matched, driver arriving, in progress, completed, cancelled.
- Dynamic (surge) pricing when demand exceeds supply in an area.
- Payment at the end of the trip (handled by a payment system).

### Non-functional

- **Fast matching**: a driver offer within a few seconds of the request.
- **Fresh locations**: positions no older than ~5 seconds for matching.
- **Correctness of assignment**: a driver is never on two trips; a trip never has two drivers.
- **High write throughput** for location updates, and graceful handling of very dense areas (airports, stadiums).
- **Available per city**: a problem in one city should not take down others.

## Capacity estimate

All numbers are estimates.

| Quantity | Arithmetic | Result |
|---|---|---|
| Drivers online at peak, globally | assumption | 1 million |
| Location update interval | every 4 s | |
| Location updates per second | 1M / 4 | 250,000/s |
| Bytes per update | driver ID, lat, lng, heading, speed, timestamp, status | ~100 B |
| Ingest bandwidth | 250k x 100 B | ~25 MB/s |
| Latest-location index in memory | 1M x ~100 B | ~100 MB |
| Trips per day | assumption | 20 million |
| Ride requests per second (avg) | 20M / 86,400 | ~230/s, peaks ~1,000-2,000/s |
| Location points per trip | 20 min trip, 1 point per 4 s | ~300 |
| Trip trail storage per day | 20M x 300 x ~50 B | ~300 GB |

The latest-location index is tiny; the challenge is the update rate, the skew (one airport can hold thousands of drivers), and keeping query latency low while the index changes 250,000 times a second.

## API

```text
Driver app, over a persistent connection (WebSocket or gRPC stream):
  -> {"type": "location", "lat": 12.9716, "lng": 77.5946, "heading": 90, "speed_mps": 8.2,
      "ts": "2026-12-16T10:15:04Z", "status": "available"}
  <- {"type": "offer", "offer_id": "of_31", "trip_id": "t_9", "pickup": {...}, "expires_in_s": 15}
  -> {"type": "offer_response", "offer_id": "of_31", "accept": true}

Rider app:
  POST /v1/rides/estimate      {"pickup": {...}, "dropoff": {...}, "product": "standard"}
       200 {"quote_id": "q_77", "fare_minor": 34500, "currency": "INR", "surge": 1.3,
            "pickup_eta_s": 240, "expires_at": "..."}
  POST /v1/rides               Idempotency-Key, {"quote_id": "q_77"}  -> 201 {"trip_id": "t_9", "status": "matching"}
  GET  /v1/rides/{trip_id}     plus a WebSocket for live updates
  POST /v1/rides/{trip_id}/cancel
```

The **quote** locks the price for a few minutes, so a rider who agreed to 1.3x surge is not charged 1.8x because the multiplier changed while they were deciding.

## Data model

| Store | Contents | Notes |
|---|---|---|
| Geo index (in memory) | cell ID -> set of available driver IDs; driver ID -> (lat, lng, ts, cell, status) | Partitioned by region; rebuilt from the stream on restart |
| `drivers` (database) | `driver_id`, vehicle, rating, `status`, `current_trip_id`, `version` | Status changes are conditional updates |
| `trips` (database) | `trip_id`, `rider_id`, `driver_id`, `status`, pickup, dropoff, `quote_id`, fare, timestamps, `version` | Source of truth for the lifecycle |
| `trip_trail` (wide-column or time-series store) | `trip_id`, `ts`, lat, lng | Fare calculation, safety, disputes |
| `quotes` (key-value with TTL) | `quote_id`, price, surge, expiry | Short-lived |
| `surge` (in memory, per cell) | cell ID, multiplier, computed_at | Recomputed every minute or two |

## High-level design

```mermaid
flowchart LR
    DA["Driver apps"] -->|"location every 4 s"| LG["Location gateways"]
    LG --> ST["Location stream, partitioned by region"]
    ST --> LS["Location service: in-memory geo index per region"]
    ST --> TT["Trip tracker"]
    TT --> TRAIL[("Trip trail store")]
    TT -->|"live position"| RA["Rider apps"]
    RA --> RS["Ride service"]
    RS --> PR["Pricing and surge"]
    RS --> MS["Matching service"]
    MS --> LS
    MS --> ETA["ETA and routing service"]
    MS --> DISP["Dispatch: offers to drivers"]
    DISP --> LG
    RS --> TDB[("Trips and drivers DB")]
    ST --> PR
    RS -->|"trip completed"| PAY["Payment system"]
```

- **Location path**: gateways accept driver streams and publish to a log partitioned by region. The location service consumes it and keeps only the latest position per driver in an in-memory geo index. Nothing is written to a database per update.
- **Request path**: the ride service creates the trip, the matching service queries nearby drivers and their ETAs, dispatch sends an offer, and the trip moves through its state machine in the database.
- **Pricing** consumes the same stream (supply) and ride requests (demand) to compute surge per area.

## Deep dives

### 1. Location ingestion

- **Keep only the latest position for matching.** 250,000 database writes per second to store positions that are stale in 4 seconds is wasted work. The location service holds them in memory; if a node restarts, it rebuilds from the last few seconds of the stream, because positions older than that are useless anyway.
- **Drop stale and out-of-order updates.** Mobile networks deliver late. Each update has a device timestamp; ignore any update older than the one already stored for that driver.
- **Adaptive frequency.** Idle drivers far from demand can report every 10-15 s; drivers on a trip or near a pickup report every 2-4 s. This cuts load where precision matters least.
- **Persist trails only for trips**, batched, to a store built for append-heavy time-ordered writes. These trails feed fare calculation (distance travelled), safety features and disputes.
- **Partition the stream by region**, so each region's location service instances only consume their own area's updates.

### 2. Geospatial indexing

The question "which drivers are within 2 km of this point?" cannot be answered efficiently by a normal index on latitude and longitude, because a range on one dimension still scans a long strip of the other. Geospatial indexes map 2D space into cells so nearby points share a key.

**Geohash** encodes a location as a string by repeatedly halving longitude and latitude ranges and interleaving the bits, then writing them in base 32. Points that share a prefix are in the same cell, and longer strings mean smaller cells (approximately: 5 characters ≈ 4.9 km x 4.9 km, 6 ≈ 1.2 km x 0.6 km, 7 ≈ 150 m x 150 m). The catch is the **edge problem**: two points a few metres apart on opposite sides of a cell boundary can have completely different prefixes. The fix is to always search the target cell plus its 8 neighbours.

**Quadtree**: a tree where each node covers a rectangle and splits into four children when it holds more than N points. Dense downtown areas end up with small cells, empty countryside with large ones, so every leaf holds a similar number of drivers. The cost is maintenance: with points moving every few seconds, nodes split and merge constantly, which is easier in memory than in a database.

**Hexagonal grids (H3-style)**: the world is tiled with hexagons at several resolutions. A hexagon's six neighbours are all the same distance from its centre, unlike a square's (edge neighbours are closer than corner neighbours), which makes "rings" of cells around a point a good approximation of a circle. That uniformity makes hexagons especially good for aggregating supply, demand and surge per area.

| Index | Strengths | Weaknesses | Typical use |
|---|---|---|---|
| Geohash | Simple strings, works in any key-value store, prefix = containment | Edge problem, cells distort near poles, fixed cell size | Nearby search in Redis-style stores |
| Quadtree | Adapts to density | Rebalancing as points move; in-memory structure | Dense, uneven point sets |
| Hexagonal grid | Uniform neighbour distances, clean rings, hierarchical | Hexagons do not nest perfectly across resolutions | Surge, demand forecasting, matching areas |

A runnable geohash index: encode positions, put drivers in cells, search the cell and its neighbours, then filter by true distance.

```python
import math
from collections import defaultdict

BASE32 = "0123456789bcdefghjkmnpqrstuvwxyz"


def geohash(lat: float, lng: float, precision: int = 6) -> str:
    lat_lo, lat_hi, lng_lo, lng_hi = -90.0, 90.0, -180.0, 180.0
    out, bits, nbits, use_lng = [], 0, 0, True
    while len(out) < precision:
        if use_lng:
            mid = (lng_lo + lng_hi) / 2
            bit = lng >= mid
            lng_lo, lng_hi = (mid, lng_hi) if bit else (lng_lo, mid)
        else:
            mid = (lat_lo + lat_hi) / 2
            bit = lat >= mid
            lat_lo, lat_hi = (mid, lat_hi) if bit else (lat_lo, mid)
        bits, nbits, use_lng = bits * 2 + bit, nbits + 1, not use_lng
        if nbits == 5:
            out.append(BASE32[bits])
            bits, nbits = 0, 0
    return "".join(out)


def cell_size_deg(precision: int) -> tuple[float, float]:
    lng_bits = math.ceil(5 * precision / 2)
    lat_bits = 5 * precision - lng_bits
    return 180 / 2 ** lat_bits, 360 / 2 ** lng_bits      # (height, width)


def haversine_km(a: tuple[float, float], b: tuple[float, float]) -> float:
    lat1, lng1, lat2, lng2 = map(math.radians, (*a, *b))
    h = math.sin((lat2 - lat1) / 2) ** 2 + math.cos(lat1) * math.cos(lat2) * math.sin((lng2 - lng1) / 2) ** 2
    return 2 * 6371 * math.asin(math.sqrt(h))


class DriverIndex:
    def __init__(self, precision: int = 6) -> None:
        self.p = precision
        self.cells: dict[str, set[str]] = defaultdict(set)
        self.pos: dict[str, tuple[float, float, str]] = {}

    def update(self, driver_id: str, lat: float, lng: float) -> None:
        cell = geohash(lat, lng, self.p)
        old = self.pos.get(driver_id)
        if old and old[2] != cell:
            self.cells[old[2]].discard(driver_id)
        self.cells[cell].add(driver_id)
        self.pos[driver_id] = (lat, lng, cell)

    def nearby(self, lat: float, lng: float, radius_km: float) -> list[tuple[float, str]]:
        dlat, dlng = cell_size_deg(self.p)
        cells = {geohash(lat + i * dlat, lng + j * dlng, self.p)
                 for i in (-1, 0, 1) for j in (-1, 0, 1)}    # own cell plus 8 neighbours
        found = []
        for cell in cells:
            for d in self.cells.get(cell, ()):
                dist = haversine_km((lat, lng), self.pos[d][:2])
                if dist <= radius_km:
                    found.append((round(dist, 2), d))
        return sorted(found)


if __name__ == "__main__":
    print(geohash(57.64911, 10.40744, 11))                   # u4pruydqqvj
    idx = DriverIndex(precision=5)                            # ~4.9 km cells, radius 1.5 km is safe
    idx.update("d1", 12.9716, 77.5946)
    idx.update("d2", 12.9750, 77.6000)
    idx.update("d3", 13.0500, 77.7000)                        # far away
    print(idx.nearby(12.9720, 77.5950, radius_km=1.5))      # d1 and d2 only
```

The search radius must not exceed the smaller dimension of a cell (precision 6 cells are only ~0.6 km tall), or the 3 x 3 block will miss drivers; for larger radii, use a coarser precision or a larger ring of cells. In production, the same idea runs in Redis (its GEO commands use geohash-encoded sorted sets) or in a custom in-memory service per region.

### 3. Driver matching and ETA

1. **Candidates**: query the geo index around the pickup for available drivers, widening the ring if too few are found.
2. **ETA**: straight-line distance is misleading (a river, a one-way street, a highway exit). Ask the routing service for driving-time ETAs from each candidate to the pickup in one batched one-to-many call.
3. **Rank** by ETA, with adjustments such as driver rating, vehicle type, and whether a driver is about to finish a nearby trip.
4. **Offer** to the best driver with a short timeout (10-15 s). On decline or timeout, offer to the next. Offering to several drivers at once is faster but needs an atomic "first accept wins" and annoys the drivers who lose.

**Never assign a driver twice.** Two matchers handling nearby requests may pick the same driver. Reserve the driver atomically before sending the offer:

```text
UPDATE drivers SET status = 'reserved', current_trip_id = :trip, version = version + 1
WHERE driver_id = :driver AND status = 'available'
```

Zero rows updated means someone else got the driver; move to the next candidate. The reservation expires if the driver does not respond. A Redis `SET driver_lock:{id} {trip} NX EX 20` gives the same effect with lower latency.

**Batch matching.** Greedy matching (each request takes its nearest driver) is locally optimal but globally wasteful. Collecting requests for 1-2 seconds and solving the assignment for all of them together (a bipartite matching that minimises total ETA) gives better results in busy areas, at the cost of that short wait.

**ETA (briefly).** The routing service holds the road network as a graph whose edge weights are travel times. Plain Dijkstra over a city-scale graph is too slow per request, so routing engines precompute shortcuts (contraction hierarchies or similar), update edge weights from live traffic (aggregated speeds from driver GPS traces), and correct the result with a model trained on historical trips.

### 4. Trip state machine, surge pricing and hot regions

```mermaid
stateDiagram-v2
    state "Requested" as Requested
    state "Matching" as Matching
    state "Driver assigned" as Assigned
    state "Driver arrived" as Arrived
    state "In progress" as InProgress
    state "Completed" as Completed
    state "Cancelled" as Cancelled
    state "No drivers found" as NoDrivers
    [*] --> Requested
    Requested --> Matching : quote valid
    Matching --> Assigned : driver accepts
    Matching --> NoDrivers : search exhausted
    Matching --> Cancelled : rider cancels
    Assigned --> Matching : driver cancels
    Assigned --> Arrived : driver at pickup
    Assigned --> Cancelled : rider cancels, fee may apply
    Arrived --> InProgress : trip started
    Arrived --> Cancelled : rider no-show
    InProgress --> Completed : dropoff
    Completed --> [*]
    Cancelled --> [*]
    NoDrivers --> [*]
```

Each transition is a conditional update on `trips` (`WHERE status = :expected AND version = :v`), written together with an outbox event, exactly as in the payment system. That prevents races such as a rider cancelling at the same moment the driver starts the trip: one update wins, the other sees zero rows and re-reads. Driver status changes alongside (reserved, on trip, available again after completion).

**Surge pricing (high level).** Every minute or two, for each hexagon (or a cluster of them), compare demand (ride requests and app opens) with supply (available drivers plus those finishing trips nearby). When demand outstrips supply, a multiplier above 1.0 is applied. In practice:

- The multiplier is capped and smoothed over time and across neighbouring cells, so prices do not jump wildly between blocks or minutes.
- The quote locks the price for the rider; surge applies to new quotes only.
- Surge maps are shown to drivers so supply moves toward demand, which is the point of surge as much as the price.
- Regulations in some markets cap surge, especially during emergencies, so the cap is configurable per region.

**Hot regions.** Airports, stadiums after a match, and festival grounds concentrate thousands of drivers and requests in a few cells.

- **Partition by geography, not by driver ID.** Matching needs all nearby drivers in one place; hashing drivers across shards would turn every nearby query into a scatter-gather. Assign regions (cities or groups of coarse cells) to location service shards.
- **Split hot regions** into finer cells assigned to separate nodes, and add read replicas of the index for nearby queries.
- **Airports usually use queues**: drivers in a designated waiting area are served first-in, first-out rather than by distance, which is both fairer and cheaper to compute.
- **Shed load gracefully**: under extreme load, reduce update frequency for idle drivers and serve the "cars near you" map from a slightly stale snapshot.

## Scaling and failure handling

- **Location service node failure**: another node takes over the region and rebuilds the index from the last few seconds of the stream. Matching in that region pauses for seconds, not minutes.
- **Gateway failure**: driver apps reconnect to another gateway; a few updates are lost and superseded by the next ones.
- **Database**: trips and driver status live in a strongly consistent database, sharded by city or region, since trips rarely cross regions.
- **Cell boundaries between shards**: a pickup near a shard boundary must query the neighbouring shard too; the matching service knows the shard map.
- **Offline phones**: drivers that stop reporting for ~30 s are removed from the available set, so riders are not matched to ghosts.
- **Regional isolation**: each city or region runs as an independent cell of services where possible, so an incident is contained.

## Trade-offs

| Decision | Option A | Option B | Usual choice |
|---|---|---|---|
| Latest locations | Database (durable, slow) | In memory, rebuilt from stream (fast) | In memory |
| Spatial index | Geohash (simple, fixed cells) | Quadtree or hexagons (adaptive or uniform) | Geohash or hexagons for search, hexagons for surge |
| Matching | Greedy, per request (instant) | Batched assignment (better globally, short wait) | Batched in dense areas |
| Offers | One driver at a time (no conflict) | Several at once (faster, needs atomic accept) | One at a time with short timeouts |
| Sharding | By driver ID (even load) | By geography (local queries) | By geography, split hot cells |
| Pricing | Fixed | Surge per area, capped and smoothed | Surge with quote locking |

## Common mistakes

- Writing every location update to the main database.
- Searching only the pickup's own geohash cell and missing drivers just across the boundary.
- Using straight-line distance as the ETA.
- Assigning drivers without an atomic reservation, so two riders get the same car.
- Sharding the location index by driver ID, making every nearby query hit every shard.
- Recomputing the price at request time instead of honouring the quote the rider accepted.
- Ignoring hot spots such as airports until they overload a single node.

## Interview angle

Split the system into the location path (high write rate, in memory, by geography) and the trip path (low rate, strongly consistent, state machine). Then go deep on the geo index and atomic assignment.

- **How do you find nearby drivers quickly?** Map positions to cells (geohash, quadtree or hexagons), keep cell-to-driver sets in memory per region, query the pickup cell and its neighbours, then filter by real distance and rank by ETA.
- **How do you avoid assigning a driver to two riders?** A conditional update or lock that moves the driver from available to reserved before the offer, with expiry if they do not respond.
- **Why not store locations in the database?** 250,000 writes a second for data that is useless after a few seconds; memory plus a replayable stream is cheaper and fast enough to rebuild.
- **How does surge work?** Demand and supply counted per hexagon every minute or two, a capped and smoothed multiplier, and a quote that locks the price for the rider.
- **What about an airport with 2,000 waiting drivers?** A FIFO queue for the airport zone, finer cells on dedicated nodes, and reduced update rates for idle drivers.

## Related notes

- [Back-of-the-envelope estimation](../01-fundamentals/02-back-of-the-envelope-estimation.md)
- [Sharding and consistent hashing](../01-fundamentals/08-sharding-and-consistent-hashing.md)
- [Consistency, CAP and consensus](../01-fundamentals/09-consistency-cap-and-consensus.md)
- [Queues, streams and async processing](../01-fundamentals/10-queues-streams-and-async-processing.md)
- [Data structures for scale](../01-fundamentals/14-data-structures-for-scale.md)
- [Payment system](06-payment-system.md)
- [Chat system](03-chat-system.md)
