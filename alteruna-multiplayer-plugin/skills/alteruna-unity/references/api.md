# API quick reference

This file lists the most-used members only. For everything else, see https://docs.v2.alteruna.com.
Namespace is `Alteruna.Multiplayer.Unity` unless noted.

## MultiplayerManager
Access it with the inherited `Multiplayer` field of any `CommunicationBridge`. Avoid `MultiplayerManager.Instance`: it throws during the Multi-Client Simulation.

State
- `bool InRoom`, `IsConnected`, `IsConnecting`, `IsAuthenticated`, `IsHost()`
- `User Me`, `Room CurrentRoom`, `List<Room> AvailableRooms`, `ushort MaxPlayers`
- `ushort LowestUserIndex`: the lowest user index in the room. Use it to elect one client.
- `float Latency`
- `bool ConnectOnStart` (default true)

Connect and rooms
- `Connect()`, `Disconnect()`, `Host()` (local host), `JoinLan()`, `DirectConnect(ip[, port])`
- `CreateRoom()`, `CreateRoom(string displayName, bool inviteOnly = false, ushort pin = 0, bool onDemand = true, bool joinRoom = true, ushort maxUsers = 0)`, `CreatePrivateRoom(...)`
- `JoinRoom(Room[, pin])`, `JoinMatchmaking([pin])`, `JoinFirstAvailable()`, `JoinOnDemandRoom([roomId])`
- `GetInviteCode(roomId[, pin])`, `JoinWithInviteCode(code)`
- `LockRoom()`, `UnlockRoom()`, `SetRoomName(name)`, `RefreshRoomList()`, `SetUsername(name)`
- `LoadScene(string sceneName | int sceneId, bool spawnAvatarOnLoad = false)`: changes the scene for the room
- `StartRemoteServer(string preferredRegion = "any", RoomArgs args = null)`: headless dedicated instance

Users and avatars
- `GetUser()`, `GetUser(ushort index | string name)`, `GetUsers()`
- `GetAvatar()` (local), `GetAvatar(ushort index | string name)`, `GetAvatars()`
- `SpawnAvatar([pos, rot])` (when *Spawn Avatar* = Spawn Manually)

Lookup by UID
- `GetGameObjectById(Guid)`, `GetComponentById(Guid)`, `GetObjectById<T>(Guid)`, `TryGetSynchronizable(Guid, out ...)`

Locks
- `TryLockResource(obj | Guid)`: one attempt. `WaitLockResource(obj | Guid)`: queue until free. `UnlockResource(obj | Guid)`
- Events: `OnLockAcquired`, `OnLockDenied`, `OnLockUnlocked`, `OnLockRequested` (`e.UniqueID.UID` = resource)

Events (UnityEvent<TEvent>, `AddListener(e => ...)`)
- `OnConnected`, `OnDisconnected`, `OnNetworkError`
- `OnRoomCreated`, `OnRoomJoined`, `OnRoomLeft`, `OnRoomListUpdated`, `OnJoinRejected`
- `OnOtherUserJoined`, `OnOtherUserLeft`
- `OnForceSync`, `OnForceSynced` (existing clients), `OnForceSyncReply` (joining client)
- `OnRpcReceived`, `OnRpcSent`, `OnPacketSent`, `OnPacketReceived`

Low-level
- `Sync(CommunicationBridgeUID, [List<ushort> users,] Reliability = Unreliable)`
- `RegisterRemoteProcedure(name, callback)`, `InvokeRemoteProcedure(...)`, `ReplyRemoteProcedure(...)`: string-named RPCs without a component

## CommunicationBridge (MonoBehaviour)
- `MultiplayerManager Multiplayer`: set in `OnEnable`, so it may be null in `Awake` on spawned objects
- `virtual void Possessed(bool isMe, User user)`, `virtual void Unpossessed()`: called on the avatar and its children
- `public void OnEnable()`: not virtual. If you need your own, write `public new void OnEnable() { base.OnEnable(); ... }`
- `protected bool SetMultiplayerComponent(bool force = false)`

## CommunicationBridgeUID : CommunicationBridge
- `Guid UID`, `GetUID()`
- `virtual void OnEnable()` (registers), `virtual void OnDestroy()` (deregisters): override, call base
- `TakeOwnership(bool singleAttempt = false)`, `ReleaseOwnership()`, `bool HasOwnership`

## AttributesSync : CommunicationBridgeUID
- `[SynchronizableField]` on fields, `[SynchronizableMethod]` on methods (both identified by declaration order)
- `BroadcastRemoteMethod(int id = 0 | string name, params object[] args)`: everyone, including the sender
- `InvokeRemoteMethod(int id | string name, UserId | ushort user | List<ushort> users, params object[] args)`: default `UserId.All` = everyone except the sender
- `GetMethodAttributeId(string name)`, `GetMethodAttributeName(int id)`
- `Commit()`, `ForceSync()`, `UncommittedFields()`
- `virtual void LateUpdate()`: sends changed fields. Override and call base.
- Settings: `Reliability Reliability = Reliable`, `LocalBehavior LocalMethodBehavior = Invoke` (`Disabled` = don't run locally, `Reply` = run locally when it comes back from the server), `bool ForceSyncFields = true`, `bool ForceSyncMethods = false`

## Synchronizable : CommunicationBridgeUID
- `abstract void AssembleData(Writer writer, SerializeInfo info)`
- `abstract void DisassembleData(Reader reader, UnserializeInfo info)`
- `Commit()`, `SyncUpdate()` (call every frame), `bool CommitPending`
- `Reliability Reliability = Unreliable`, `List<BucketBehavior> BucketBehaviors`
- `SerializeInfo.ForceSync`, `SerializeInfo.Discard`, `UnserializeInfo.ForceSync` (namespace `Alteruna.Multiplayer.Core.MethodArguments`)
- Also has `[SynchronizableField]`/`[SynchronizableMethod]`, `BroadcastRemoteMethod`, `InvokeRemoteMethod(id | name, args)`

## Avatar : CommunicationBridge
Add the component `AlterunaComponents.Avatar` (menu *Avatar*); use `Alteruna.Multiplayer.Unity.Avatar` in code.
Alias it: `using Avatar = Alteruna.Multiplayer.Unity.Avatar;`
- `bool IsMe` (= `IsOwner` = `IsPossessor`), `bool IsPossessed`, `User Possessor` (= `Owner`)
- `Possess()`, `Unpossess()`, `Possessed(User)`: one-sided, not arbitrated
- `UnityEvent<User> OnPossessed`, `OnUnpossessed`

## Spawner : Synchronizable
- `List<GameObject> SpawnableObjects`: must match on all clients
- `GameObject Spawn(int index | string name[, Vector3 pos[, Quaternion|Vector3 rot[, Vector3 scale]]])`
- `Spawn(index | name, Transform | CommunicationBridgeUID parent, pos, rotEuler, scale)`
- `Despawn(GameObject)`
- `SpawnedObjects`

## SingleClientEvent : CommunicationBridge
- `bool IsControlled`, `UnityEvent<bool> OnClientChanged`: true on the lowest-index client (on an avatar it follows possession instead)

## User (`Alteruna.Multiplayer.Core`)
- `ushort Index`, `string Name`. Converts implicitly to `ushort`.

## Info
- `Info.IsRegisteredVersion`: true for the git package (registered build), false for the Asset Store build. SDK newer than 2.2.4 only

## Enums
- `Alteruna.Multiplayer.Core`: `UserId.All` (everyone except the sender), `UserId.AllInclusive` (everyone); `Reliability.Reliable`, `Reliability.Unreliable`
- `Alteruna.Multiplayer.Unity`: `AvatarBehavior.Disabled | SpawnOnJoin | SpawnManually`

## Reader / Writer (`Alteruna.Multiplayer.Core.PacketProcessing`)
- Writer: `Write(x)` for bool, byte, short, ushort, int, uint, long, ulong, float, double, string, Guid, byte[]. `WriteBits(value, n)` for bit-packing. (`Write(double)` is public in SDK versions newer than 2.2.4. On 2.2.4, cast to float or use `WriteGeneric`.)
- Reader: `ReadBool()`, `ReadByte()`, `ReadShort()`, `ReadUshort()`, `ReadInt()`, `ReadUint()`, `ReadLong()`, `ReadUlong()`, `ReadFloat()`, `ReadDouble()`, `ReadString()`, `ReadGuid()`, `ReadByteArray()`, `ReadBits(n)`
- Unity extensions (namespace `Alteruna.Multiplayer.Unity`): Vector2/3/4, Vector2Int/3Int, Quaternion, Color, Color32, Rect, RectInt, Bounds, BoundsInt, Ray, Ray2D, Plane, Pose. `writer.Write(v)` / `reader.ReadVector3()` etc.

## TransformSynchronizable / TransformSynchronizable2D : Synchronizable
- On an avatar: `enabled = isMe`, so only the owner sends.
- `Teleport(Vector3 | Vector2 pos)`: set the position and send it right away (spawns, respawns).

## Built-in components
`TransformSynchronizable`, `TransformSynchronizable2D`, `InterpolationTransformSynchronizable`,
`RigidbodySynchronizable`, `Rigidbody2DSynchronizable`, `AnimationSynchronizable`, `EnableSynchronizable`,
`InputSynchronizable`, `VoiceSynchronizable`, `TextChatSynchronizable`, `SyncedEventVoid`/`Bool`/`Byte`/`Short`/`Int`/`Float`/`String`/`Guid`,
`SpawnPointer`, `UniqueAvatarColor`, `UniqueAvatarChild`, `Spawner`, `SingleClientEvent`.

Prefabs: `RoomMenu`, `RoomBrowser`, `MatchmakingMenu`, `TextChat`.
