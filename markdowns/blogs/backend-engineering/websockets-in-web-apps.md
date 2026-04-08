---
title: "Adding Real-Time Bidirectional Communication with WebSockets"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 9
---

# Adding Real-Time Bidirectional Communication with WebSockets

## Learning Objectives
- Explain why request/response HTTP is a poor fit for continuously updating data, and what WebSockets add
- Implement a WebSocket endpoint alongside a normal REST API in the same web framework
- Manage a set of live connections and broadcast updates to the right subset of them

## Why This Matters
Plain HTTP is a request/response protocol: the client asks, the server answers, the connection's job is done. That model breaks down the moment a server needs to *push* information to a client the instant something changes, without the client repeatedly asking "has anything changed yet?" (polling), which wastes bandwidth and adds latency proportional to the polling interval. WebSockets upgrade a single HTTP connection into a persistent, full-duplex channel — either side can send a message at any time — which is exactly the shape needed for live dashboards, chat, collaborative editing, and location tracking.

## The Concept
A WebSocket connection starts as a normal HTTP request with an `Upgrade: websocket` header; if the server agrees, the connection switches protocols and stays open, and from then on both sides send discrete messages over it rather than exchanging full HTTP requests. Unlike REST endpoints, a WebSocket handler's lifetime spans the whole connection: it typically loops, waiting for incoming messages and/or pushing outgoing ones, until the client disconnects or the server closes the connection.

Because a single WebSocket connection object only represents one client, broadcasting an update to multiple interested clients requires the application to track which live connections care about which topic — commonly a small in-memory registry (a dict of connection lists keyed by topic) for a single-process service, or a pub/sub layer (like Redis pub/sub) to fan out messages across multiple server processes so a client connected to one process still receives updates published from another.

```mermaid
sequenceDiagram
    participant C1 as Customer App
    participant WS as WebSocket Endpoint
    participant Reg as Connection Registry
    participant Drv as Driver Location Update (REST)

    C1->>WS: connect ws://.../track/parcel_789
    WS->>Reg: register(parcel_789, C1)
    Drv->>WS: POST /internal/location {parcel_id, lat, lng}
    WS->>Reg: lookup connections for parcel_789
    Reg-->>WS: [C1]
    WS-->>C1: push {lat, lng, updated_at}
    Note over C1,WS: connection stays open — no repeated polling needed
```

## Code Example
Consider a parcel-delivery tracker where a customer's app opens a WebSocket to receive live location updates for one parcel, while the delivery vehicle's device posts location updates over a regular REST endpoint.

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from pydantic import BaseModel

app = FastAPI()


class ConnectionRegistry:
    """Tracks which live WebSocket connections care about which parcel."""

    def __init__(self):
        self._by_parcel: dict[str, set[WebSocket]] = {}

    def register(self, parcel_id: str, ws: WebSocket) -> None:
        self._by_parcel.setdefault(parcel_id, set()).add(ws)

    def unregister(self, parcel_id: str, ws: WebSocket) -> None:
        conns = self._by_parcel.get(parcel_id)
        if conns:
            conns.discard(ws)
            if not conns:
                del self._by_parcel[parcel_id]

    async def broadcast(self, parcel_id: str, payload: dict) -> None:
        for ws in list(self._by_parcel.get(parcel_id, ())):
            try:
                await ws.send_json(payload)
            except Exception:
                # Connection likely already dead; drop it defensively.
                self.unregister(parcel_id, ws)


registry = ConnectionRegistry()


@app.websocket("/track/{parcel_id}")
async def track_parcel(websocket: WebSocket, parcel_id: str):
    await websocket.accept()
    registry.register(parcel_id, websocket)
    try:
        while True:
            # This endpoint is push-only from the server's side, but we still
            # need to await something to detect disconnects promptly.
            await websocket.receive_text()
    except WebSocketDisconnect:
        pass
    finally:
        registry.unregister(parcel_id, websocket)


class LocationUpdate(BaseModel):
    parcel_id: str
    lat: float
    lng: float


@app.post("/internal/location")
async def report_location(update: LocationUpdate):
    """Called by the delivery vehicle's device over normal REST; fans the
    update out to every customer currently watching this parcel."""
    await registry.broadcast(
        update.parcel_id,
        {"lat": update.lat, "lng": update.lng, "parcel_id": update.parcel_id},
    )
    return {"status": "broadcast", "recipients": len(registry._by_parcel.get(update.parcel_id, ()))}
```

A minimal browser-side client for the tracking endpoint:

```javascript
const socket = new WebSocket(`wss://api.example.com/track/${parcelId}`);
socket.onmessage = (event) => {
  const { lat, lng } = JSON.parse(event.data);
  updateMapMarker(lat, lng);
};
socket.onclose = () => console.log("tracking connection closed");
```

## Common Pitfalls
- Storing live connections only in a single process's memory when the service runs multiple instances behind a load balancer — a client connected to instance A never sees a broadcast triggered on instance B, unless a pub/sub layer bridges the two.
- Not handling `WebSocketDisconnect` (or the equivalent in your framework), leaving dead connections registered and silently accumulating memory.
- Sending unauthenticated WebSocket connections into production — the upgrade handshake still carries headers/cookies, so authenticate it the same way as any other endpoint, not as an afterthought.
- Assuming a WebSocket message always arrives — network drops happen, so clients need reconnect logic and, for anything critical, a way to catch up on missed state (e.g. fetching current status via REST right after reconnecting).
- Treating WebSockets as a default replacement for REST; most CRUD operations are simpler, more cacheable, and more debuggable as plain request/response endpoints.

## Try It Yourself
Extend `ConnectionRegistry` with a `last_seen` heartbeat: have the server send a ping every 30 seconds and drop any connection that hasn't responded within 10 seconds, so dead connections behind a silently-closed network path get cleaned up instead of lingering.

## Further Reading
- MDN Web Docs, "The WebSocket API"
- RFC 6455, "The WebSocket Protocol"
- Starlette/FastAPI documentation, "WebSockets"

## Key Takeaways
- WebSockets upgrade a single HTTP connection into a persistent, full-duplex channel, avoiding the latency and waste of polling.
- Broadcasting requires the application to track which live connections care about which topic; multi-instance deployments need a pub/sub layer to fan out across processes.
- Always handle disconnects explicitly to avoid leaking dead connections from your registry.
- Reach for WebSockets specifically for continuously changing, push-driven data — not as a general-purpose replacement for REST.
