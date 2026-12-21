# Alteruna Multiplayer concepts (all engines)

These concepts are the same in Unity, Godot, C#/.NET, C++ and C. Only the API names differ. See the engine
skill for those.

## The model: peer-symmetric, no implicit server

- Every client runs the same code. There is no server you can trust by default. Any peer can send state, call
  remote methods, and create networked objects.
- Write gameplay as if any peer could be the one running it. Don't write "if server" logic.
- When exactly one client must decide something (enemy AI, round timer, scoring), **elect** one: the user with
  the **lowest user index** in the room. When that user leaves, the next-lowest takes over, so the logic must
  survive the handover.
- When real authority is needed (anti-cheat, validation), use a remote (headless dedicated) server. That needs a
  registered project.

## Users and rooms

- A **user** is one running program instance in a room. It has an **index** (unique in the room) and a **name**.
- A **room** is a session. State and remote calls only flow between users in the same room.
- Ways in: host a room locally (LAN), join a LAN room, direct-connect to an IP, or create/join an online room
  through Alteruna Multiplayer services (registered projects only).

## Synchronizables: networked identity and state

- A **synchronizable** is an object with a **unique id (GUID)** that is the same on every client. Data sent for that
  id arrives at the same object on the other clients.
- It **serializes** its state into a byte stream and **unserializes** it on the receiving side. Local changes are
  marked with **commit**, and the SDK sends committed state at its update rate.
- **Write and read the same fields in the same order.** The byte stream has no field names. A mismatch corrupts
  everything after it without any error.
- When fields or remote methods are identified by **declaration order**, that order is the wire format. Reordering
  or inserting in the middle breaks compatibility between builds. **Append new ones at the end.**
- When you apply received state, also update your "last sent" copy. Otherwise the next change check sees a
  difference and sends the received value straight back (echo loop).

## Who writes each piece of state

Decide this first, for every piece of state:
- **The owner** (the user who controls a player or object) writes. Everyone else only reads and displays.
- **One elected client** (lowest user index) writes shared world state.
- **Whoever holds a lock** writes a contested object (see *Locks*).

If several clients write the same value, they fight. It flickers and ends up wrong. This is the most common design
bug in peer-to-peer netcode.

## State, events, and object lifetime

| Kind | Example | Send it as |
|---|---|---|
| Continuous state | position, health, door open | synced state (latest value wins) |
| One-off event | shot fired, sound, hit effect | remote method call (RPC) |
| Object lifetime | bullet, pickup, enemy | spawn/despawn through the SDK, so all clients create it with the same id |

- Don't use state to trigger one-off effects (a counter that plays a particle when it changes). Late joiners will
  replay the effect. Use a remote call instead.
- Don't pass object references in remote calls. Pass an id (GUID) or a user index, and look the object up on the
  receiving side.

## Force sync and late join

- When a user joins, the clients already in the room send a **snapshot** of every synchronizable, so the joiner
  starts from the current state instead of defaults.
- Serialize code can tell a snapshot from a normal update (a "force sync" flag). Use it to leave out data the
  joiner doesn't need, or discard the object from the snapshot.
- Remote calls made before the join are **not** replayed by default.
- Always test: change state, then join with a new client.

## Reliability

- **Reliable**: guaranteed and ordered. Use it for events and state changes that must arrive (score, door opened).
- **Unreliable**: may drop. Use it for continuous state that is replaced by the next update anyway (position,
  aim). It's cheaper and has lower latency.

## Contested objects: elected client or locks

Something two users could grab at the same time (a pickup, a lever, a board tile) needs one decision:
- **Elected client (default):** users send a request to the lowest-index user, which accepts the first one and
  tells the winner. Simple, and works without registration.
- **Locks:** request a **lock** on the object's id. The host grants it through a FIFO queue, and everyone else is
  told to wait or is denied. Release it when you're done. Useful for many independent objects that are held for a
  while.
- Declaring ownership without a lock is one-sided. If two users declare at once, nothing resolves it.
- Locks need a registered build or project.

## Update rate (buckets)

- Objects can be put in **buckets** (LOD tiers) with different send rates, for example far-away objects at a low
  rate and nearby objects at a high rate. Same code, only less frequent sends.

## Registration, online play, and limits

- **Unregistered / free over LAN**: local hosting, LAN discovery and direct connect only. **3 users** per LAN room on
  the free plan, more on paid plans.
- **Online** (Alteruna Multiplayer services: online rooms, matchmaking, room list, invite codes, remote servers):
  needs a project registered at https://portal.mp2.alteruna.com. Use the **v2 project id**, a GUID like
  `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX`. A v1 license key does not work. Up to **65533 users per room** online.
- If online features silently fall back to local, or log "unregistered", check the project id before debugging
  code.

## Testing principles

Multiplayer bugs only show up with 2+ clients. Always describe a test, and prefer setups that write logs the agent
can read.
- **Basic**: two clients join the same room. Each controls only its own player. State matches on both.
- **Late join**: change state, then join a third client. State is correct, and old effects don't replay.
- **Leave**: a user leaves. Their objects are cleaned up, and nothing references them.
- **Elected client leaves**: the lowest-index user leaves, and another client takes over its logic.
- **Bad network**: add latency and packet loss. Nothing assumes a message arrives in the same frame.
- Log important events with a fixed prefix (for example `[TEST]`) so you can compare logs between clients.

## Workflow for a feature

1. For each piece of state, decide **who writes it** (owner, elected client, or lock holder).
2. Classify it: continuous state, one-off event, or object lifetime.
3. Use the highest-level built-in tool the engine SDK offers. Write custom serialization only for the rest.
4. Write the code, checking the engine skill's rules.
5. List the setup steps the user must do by hand (editor setup, registration).
6. Describe a two-client test, including a late join.
