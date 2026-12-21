---
name: alteruna-unity
description: Build multiplayer features in Unity with the Alteruna Multiplayer SDK (package com.alteruna.multiplayer, or the Asset Store version under Assets/). Use whenever the user wants to add, fix, or design networked gameplay in a Unity project that uses Alteruna Multiplayer, or mentions MultiplayerManager, Synchronizable, AttributesSync, SynchronizableField, SynchronizableMethod, BroadcastRemoteMethod, InvokeRemoteMethod, Avatar possession, Spawner, TryLockResource, RoomMenu, or Alteruna rooms. Also use when migrating from Photon PUN, Fusion, Netcode for GameObjects, or FishNet to Alteruna Multiplayer.
---

# Alteruna Multiplayer for Unity

**Read [references/concepts.md](references/concepts.md) first.** It covers the model shared by every engine: no
implicit server, who writes each piece of state, state vs. events vs. object lifetime, late join, reliability,
locks, limits, and testing principles. This file covers only the Unity SDK.

References (read when needed):
- [recipes.md](references/recipes.md): code patterns (avatar, synced value, RPCs, spawning, pickup, elected client, custom Synchronizable)
- [example-arena.md](references/example-arena.md): a complete small game showing how the pieces fit together
- [api.md](references/api.md): quick API reference
- [versions.md](references/versions.md): git package vs. Asset Store build, registration, WebGL
- [testing.md](references/testing.md): Multi-Client Simulation, build + editor, headless clients
- [migration.md](references/migration.md): from Photon / Fusion / Netcode / FishNet

Full docs: https://docs.v2.alteruna.com. In SDK versions newer than 2.2.4, both DLLs ship with XML docs (`Plugins/*.xml`).

## Before writing code

1. **Which build?** `Packages/manifest.json` has `com.alteruna.multiplayer` with a GitHub URL → git package
   (registered build, online features after registering). SDK under `Assets/` → Asset Store build (**LAN only,
   3 users, no locks, no voice, cannot be registered**). Details and how to answer "how do I register?":
   [versions.md](references/versions.md).
2. The scene needs exactly one **MultiplayerManager** (Hierarchy right-click → *Alteruna → Multiplayer Manager*).
   The older `Multiplayer` component is obsolete.
3. Joining rooms: add the **RoomMenu** prefab (*Alteruna Multiplayer SDK → Prefabs → RoomMenu*). It needs
   TextMeshPro and an EventSystem. Don't hand-roll a lobby unless asked.
4. Read the existing scripts. Match how the project already syncs things.

You can't click in the editor. List the editor setup for the user at the end (see *Before you finish*).

## Script lifecycle

- **`Awake`** runs before any networking: the object isn't registered, `Multiplayer` may be null (spawned prefabs),
  and syncs or RPCs sent here are dropped. Only local setup: `GetComponent`, defaults, local listeners.
- **`Start`** usually runs after networking started for the object. Earliest safe place for RPCs, `Multiplayer.Me`
  and `Multiplayer` events. Still check `Multiplayer.InRoom` before sending.
- **"Is this mine?" goes in the `Possessed(bool isMe, User user)` override**, not in `Start`. Possession can arrive
  later, and it runs again if ownership changes. It's called on every `CommunicationBridge` on the avatar and its
  children (inactive ones too).

**Unity messages the base classes declare.** If your class declares the same method without `override`/`new` +
calling `base`, Unity calls only yours and the base silently stops working:

| Message | Declared in | What it does | In your subclass |
|---|---|---|---|
| `OnEnable` | `CommunicationBridge` (not virtual) | sets `Multiplayer` | `public new void OnEnable() { base.OnEnable(); ... }` |
| `OnEnable` | `CommunicationBridgeUID` and subclasses (virtual) | registers the object for syncing | `public override void OnEnable() { base.OnEnable(); ... }` |
| `OnDestroy` | `CommunicationBridgeUID` (virtual) | deregisters | `public override void OnDestroy() { base.OnDestroy(); ... }` |
| `LateUpdate` | `AttributesSync` (virtual) | sends changed `[SynchronizableField]`s | `public override void LateUpdate() { base.LateUpdate(); ... }` |
| `Reset` | `CommunicationBridge`, `CommunicationBridgeUID` (virtual) | editor setup, UID | `public override void Reset() { base.Reset(); ... }` |
| `OnValidate` | `CommunicationBridgeUID` (not virtual) | validates the UID in the editor | `public new void OnValidate() { base.OnValidate(); ... }` |

`Awake`, `Start`, `Update`, `FixedUpdate` and `OnDisable` are free to declare in your own scripts.
`Synchronizable` declares no `Update`: you must call `base.SyncUpdate()` from yours.

**Disabled components** (`enabled = false`): still receive synced fields and RPCs, and can still call RPCs. But a
disabled `AttributesSync` does **not** send changed fields (its `LateUpdate` doesn't run), and a disabled
`Synchronizable` doesn't send (its `Update` doesn't call `SyncUpdate`).

## Getting the MultiplayerManager

Inherit from **`CommunicationBridge`** (or `AttributesSync` / `Synchronizable`) whenever a script needs it. You get
the `Multiplayer` field (correct per client, also in the Multi-Client Simulation) and the `Possessed`/`Unpossessed`
overrides. **Avoid `MultiplayerManager.Instance`** (it throws during the Multi-Client Simulation) and
`FindObjectOfType<MultiplayerManager>()` (can return another client's manager).

## Avatar types

- **Add as a component:** `AlterunaComponents.Avatar` (shown as *Avatar* in Add Component). It's a sealed subclass.
- **Use in code:** `Alteruna.Multiplayer.Unity.Avatar`. `GetComponent<Alteruna.Multiplayer.Unity.Avatar>()` finds the
  component. Alias it, since it clashes with `UnityEngine.Avatar`: `using Avatar = Alteruna.Multiplayer.Unity.Avatar;`
- Don't `[RequireComponent(typeof(Avatar))]`: it would add the base class, not the menu component.
- On an avatar, the built-in `TransformSynchronizable`/`2D` set `enabled = isMe`, so **only the owner sends** the
  transform. Move the transform only on the owner. For respawns or other jumps, call `Teleport(pos)` on the
  transform synchronizable: it sets the position and sends it right away instead of at the next update.

## Choosing what to use

- Transform → `TransformSynchronizable` / `TransformSynchronizable2D` (`InterpolationTransformSynchronizable` for
  smoother remote motion). Physics → `RigidbodySynchronizable` / `Rigidbody2DSynchronizable`. Animator →
  `AnimationSynchronizable`. Active state → `EnableSynchronizable`. Don't write your own.
- A few gameplay values → `AttributesSync` + `[SynchronizableField]`.
- One-off event → `AttributesSync` + `[SynchronizableMethod]` + `BroadcastRemoteMethod`/`InvokeRemoteMethod`.
  For predictable objects like bullets: send one RPC with origin and direction, and simulate locally on every
  client; let only the shooter's copy report hits.
- Custom bytes, bandwidth control, or control over late-join data → `Synchronizable`.
- Players → avatar prefab, spawned by MultiplayerManager (*Spawn Avatar → Spawn On Join*).
- Runtime networked objects that need their own synced state → `Spawner.Spawn`/`Despawn`.
- Logic one client runs (timer, AI, scoring, **a single contested pickup**) → `SingleClientEvent` (lowest user
  index). Works on both builds without registration. Clients send requests to
  `Multiplayer.LowestUserIndex`; the elected client decides.
- Many independent contested objects (items to carry, levers) on the registered build →
  `Multiplayer.TryLockResource`.
- Voice → `VoiceSynchronizable` (registered build). Text chat → TextChat prefab.

## Rules that are easy to get wrong

**Identity**
1. **Never `Instantiate` a networked prefab** (one with synchronizables). It gets no shared UID. Use `Spawner.Spawn`,
   and `Despawn` (not `Destroy`). Purely local objects (visual-only bullets) can use `Instantiate`.
2. Every client must have the same `Spawner.SpawnableObjects` list in the same order.
3. RPCs and syncs are **silently dropped** before registration (from `Awake`) or while a lock request is pending.

**Ownership**
4. Ownership lives on the **Avatar**. Check `avatar.IsMe`, or override `Possessed`.
5. Put local-only control (input, movement, camera) in a **separate component** and set `enabled = isMe` in its
   `Possessed`. Don't disable a component that must send synced fields. The Multi-Client Simulation also uses
   this pattern to route input to one client.
6. Only the owner / elected client / lock holder writes a synced value. Remote clients read and display.
7. `Avatar.Possessed(user)` is one-sided. For contested claims, use the elected client or locks.
8. There is no server. Don't write `if (isServer)`.

**Fields and RPCs**
9. `[SynchronizableField]`/`[SynchronizableMethod]` are identified by **declaration order** (max 255 of each per
   class). Append new ones at the end.
10. `BroadcastRemoteMethod` → everyone **including** the sender. `InvokeRemoteMethod` default `UserId.All` →
    everyone **except** the sender. `UserId.AllInclusive` includes you. Or pass a user index / `List<ushort>`.
11. RPC arguments: any struct (`int`, `float`, `bool`, `Vector2/3`, `Quaternion`, `Color`, your own struct of
    these) and arrays of structs are sent as raw bytes. `string` and `[Serializable]` classes work but go through
    BinaryFormatter (bigger, slower). Never pass `GameObject`/component references: pass `GetUID()` or a user
    index, and look it up (`Multiplayer.GetGameObjectById`, `Multiplayer.GetAvatar(index)`).
12. Changed fields are sent once per frame in `LateUpdate`. Set related fields in the same frame.
13. Late joiners get current field values, so change-detection code runs for them. Use RPCs for one-off effects,
    or a `Synchronizable` that sets `info.Discard = true` when `info.ForceSync`.
14. Cache `GetMethodAttributeId(nameof(X))` in `Start` for RPCs called often.

**Custom Synchronizable**
15. `AssembleData`/`DisassembleData`: same fields, same order, same `info.ForceSync` branches.
16. In `DisassembleData`, also update your "last sent" copy, or you echo the value back.
17. Call `base.SyncUpdate()` every frame in `Update`.
18. `Synchronizable.Reliability` defaults to `Unreliable`; `AttributesSync` defaults to `Reliable`. Use `Reliable`
    for state that must arrive (health, score).

**C#**
19. Usings: `Alteruna.Multiplayer.Unity` (components, `MultiplayerManager`, `Spawner`, Reader/Writer Unity
    extensions), `Alteruna.Multiplayer.Core` (`User`, `UserId`, `Reliability`),
    `Alteruna.Multiplayer.Core.PacketProcessing` (`Reader`, `Writer`),
    `Alteruna.Multiplayer.Core.MethodArguments` (`SerializeInfo`, `UnserializeInfo`).
20. No per-player `static` state and no static singletons for scene objects (`Instance`, static player lists). All
    simulated clients share statics.

## Multi-Client Simulation limits

*Window → Alteruna → Multi-Client Simulation* runs several clients in one editor. Code must account for this:
- **Statics are shared** between all clients (rule 20).
- **Each client is a separate scene.** `Instantiate` puts objects in the *active* scene, which may belong to
  another client. Instantiate local objects as a child of something in your own scene, or call
  `SceneManager.MoveGameObjectToScene(obj, gameObject.scene)`. Find cameras and objects through your own scene,
  not `Camera.main`.
- **Physics:** each dev client gets its own layer that only collides with itself. The scene's root objects and
  spawned avatars (with their children) are put on it. Objects you create from code that use physics need
  `obj.layer = gameObject.layer`, or they collide with other clients' objects. Your own layer-based logic
  (layer masks, `CompareTag` on layers) may behave differently in the simulation.
- **Input is shared by default.** All clients read the same keyboard and mouse. In *Window → Alteruna →
  Multi-Client Render*, click a client to give only it input. That works by disabling the components your game
  disables on remote avatars (rule 5), so input checks hidden behind a bool instead of `enabled` are not routed.
- For input-heavy games, also test with a **build next to the editor** ([testing.md](references/testing.md)).

## Before you finish

Give the user:
1. **Editor setup**, step by step, with the exact names:
   - MultiplayerManager: *Spawn Avatar* = **Spawn On Join**, *Avatar Prefab* = your prefab.
   - Avatar prefab components (*Avatar*, *TransformSynchronizable2D*/3D, your scripts) and inspector fields.
   - Scene objects (Spawner and its *Spawnable Objects* list, RoomMenu prefab, EventSystem).
   - The scene added to *File → Build Profiles / Build Settings*.
2. **Input:** check *Project Settings → Player → Active Input Handling*. The SDK installs the Input System package
   but doesn't switch it. Old Input Manager code (`Input.GetKey`) throws if only the new Input System is enabled.
   Write code for the active setting, or support both with `#if ENABLE_LEGACY_INPUT_MANAGER` /
   `#if ENABLE_INPUT_SYSTEM`.
3. **A two-client test**, including a late join ([testing.md](references/testing.md)).
4. *Run In Background* is set by the SDK automatically. No setup needed.

**Check that it compiles** if you can run shell commands:
- Editor closed: `<Unity.exe> -batchmode -quit -nographics -projectPath <project> -logFile compile.log`, then
  search `compile.log` for `error CS`. (Unity can't open a project that's already open in the editor.)
- Editor open: errors are in `Editor.log` (Windows `%LOCALAPPDATA%\Unity\Editor\Editor.log`, macOS
  `~/Library/Logs/Unity/Editor.log`, Linux `~/.config/unity3d/Editor.log`). It updates after the editor recompiles,
  which happens when it gets focus.
