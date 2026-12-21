# Migrating from other netcode frameworks

| Concept | Photon PUN 2 | Photon Fusion | Netcode for GameObjects | FishNet | Alteruna Multiplayer |
|---|---|---|---|---|---|
| Start session | `ConnectUsingSettings()` + join | `runner.StartGame(...)` | `StartHost()` | `StartConnection()` | MultiplayerManager connects on start. Then `CreateRoom()`/`JoinRoom()`, or `Host()` for local |
| Networked identity | `PhotonView` | `NetworkObject` | `NetworkObject` | `NetworkObject` | `CommunicationBridgeUID` (via `AttributesSync`/`Synchronizable`) |
| Field replication | `IPunObservable` | `[Networked]` | `NetworkVariable<T>` | `SyncVar<T>` | `[SynchronizableField]` |
| RPC | `[PunRPC]` + `photonView.RPC` | `[Rpc]` | `[ServerRpc]`/`[ClientRpc]` | `[ServerRpc]`/`[ObserversRpc]` | `[SynchronizableMethod]` + `BroadcastRemoteMethod`/`InvokeRemoteMethod` |
| RPC "All" | `RpcTarget.All` | | | | `BroadcastRemoteMethod` or `UserId.AllInclusive` |
| RPC "Others" | `RpcTarget.Others` | | | | `InvokeRemoteMethod` (default `UserId.All`) |
| Is mine | `photonView.IsMine` | `HasStateAuthority` | `IsOwner` | `IsOwner` | `avatar.IsMe` / `Possessed(isMe, user)` |
| Contested access | hand-rolled | hand-rolled | hand-rolled | hand-rolled | `TryLockResource` / `OnLockAcquired` / `UnlockResource` |
| Spawn | `PhotonNetwork.Instantiate` | `Runner.Spawn` | `NetworkObject.Spawn` | `ServerManager.Spawn` | `spawner.Spawn(...)` / `spawner.Despawn(go)` |
| Topology | Master Client | Host/Server/Shared | host or server | server-first | peer-symmetric, `StartRemoteServer()` optional |
| Update rate | per view | tick | tick | per SyncVar | Buckets (LOD tiers) + `Reliability` per component |

## Checklist
1. Replace the connection bootstrap with MultiplayerManager (+ RoomMenu prefab, or `CreateRoom`/`JoinRoom`).
2. `PhotonView`/`NetworkObject` behaviours → `AttributesSync` (or `Synchronizable` for hand-written serialization).
   Player root → `Avatar`.
3. RPC attributes → `[SynchronizableMethod]`. Call sites → `BroadcastRemoteMethod`/`InvokeRemoteMethod`.
   Watch the All/Others difference.
4. Synced vars → `[SynchronizableField]` (plain fields, no `.Value`).
5. `IsMine`/`IsOwner` → `avatar.IsMe` or the `Possessed` override.
6. Anything two peers could race on → wrap it in `TryLockResource`/`UnlockResource`. This is new work, not a swap.
7. Instantiate/Spawn calls → `Spawner.Spawn` with prefabs registered in `SpawnableObjects`.
8. Session callbacks → MultiplayerManager UnityEvents (`OnRoomJoined`, `OnOtherUserJoined`, `OnOtherUserLeft`, `OnRoomLeft`).
9. Remove `if (IsServer)` logic. Use a lowest-index election (`SingleClientEvent`), a lock, or `StartRemoteServer()`
   for real authority.

## Mental-model shifts
- No implicit server. Any peer may sync, call RPCs, or spawn.
- Fields are diffed and sent in `LateUpdate`, once per frame.
- Ownership is only on the Avatar. Synced components have no owner field.
- Field and method declaration order is the wire format. Append; don't insert.
