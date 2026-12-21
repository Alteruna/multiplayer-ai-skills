# Recipes

Working patterns for common multiplayer tasks. The code uses the real SDK API. Adapt names to the project.

## Contents
1. Player avatar with local-only control
2. Synced value (health) owned by the player
3. One-off event (shoot / sound / effect)
4. Targeted RPC (send to one user)
5. Spawning and despawning networked objects
6. Pickup that only one player can grab (resource lock)
7. Logic that only one client runs (round timer, enemy AI)
8. Room/session events
9. Custom Synchronizable (bytes, echo-safe, force-sync aware)
10. Late-join-safe effects

---

## 1. Player avatar with local-only control

Prefab setup (user does this in the editor):
- Root: `Avatar` component, `TransformSynchronizable` (or `TransformSynchronizable2D`), plus the script below.
- MultiplayerManager → *Spawn Avatar* = **Spawn On Join**, *Avatar Prefab* = this prefab.

```cs
using UnityEngine;
using Alteruna.Multiplayer.Core;
using Alteruna.Multiplayer.Unity;

public class PlayerController : CommunicationBridge
{
    public float Speed = 5f;

    // Called on every client when this avatar gets an owner.
    public override void Possessed(bool isMe, User user)
    {
        // Only the owning client runs Update (input + movement).
        // TransformSynchronizable sends the result to everyone else.
        enabled = isMe;
    }

    private void Update()
    {
        var input = new Vector3(Input.GetAxis("Horizontal"), 0, Input.GetAxis("Vertical"));
        transform.position += input * (Speed * Time.deltaTime);
    }
}
```

`Possessed` is called on every `CommunicationBridge` on the avatar **and its children** (inactive ones included).
Cameras and AudioListeners on non-owned avatars are disabled automatically (Alteruna config
`DisableCamerasOnNonOwnedAvatars`). Disable local-only UI and similar things yourself when `!isMe`.

---

## 2. Synced value owned by the player

```cs
using UnityEngine;
using Alteruna.Multiplayer.Core;
using Alteruna.Multiplayer.Unity;

public class Health : AttributesSync
{
    // Declaration order is the wire index: append new fields at the end.
    [SynchronizableField] public int Current = 100;
    [SynchronizableField] public bool IsDead;

    private bool _isMine;

    public override void Possessed(bool isMe, User user) => _isMine = isMe;

    // Only the owner changes the value. Everyone else receives it.
    // Other players ask the owner to apply damage with an RPC (see recipe 4).
    public void ApplyDamageLocal(int amount)
    {
        if (!_isMine || IsDead) return;
        Current = Mathf.Max(0, Current - amount);
        IsDead = Current == 0; // set related fields in the same frame
    }
}
```

If you need your own `LateUpdate`, `OnEnable` or `OnDestroy`, **override** them and call the base:

```cs
public override void LateUpdate()
{
    base.LateUpdate(); // sends changed [SynchronizableField]s
    // your code
}
```

---

## 3. One-off event (shoot / sound / effect)

```cs
using UnityEngine;
using Alteruna.Multiplayer.Unity;

public class Gun : AttributesSync
{
    public AudioSource Shot;
    public ParticleSystem Muzzle;

    private int _fireId;

    private void Start() => _fireId = GetMethodAttributeId(nameof(FireRpc));

    // Called by local input only.
    public void Fire(Vector3 origin, Vector3 direction)
    {
        // Runs on everyone, including this client.
        BroadcastRemoteMethod(_fireId, origin, direction);
    }

    [SynchronizableMethod]
    private void FireRpc(Vector3 origin, Vector3 direction)
    {
        Shot.Play();
        Muzzle.Play();
        // Visual only. Damage is decided by the shooter (or a lock/elected client), not by every receiver.
    }
}
```

---

## 4. Targeted RPC (send to one user)

Ask the owner of a target avatar to apply damage to itself:

```cs
using Alteruna.Multiplayer.Unity;
using Avatar = Alteruna.Multiplayer.Unity.Avatar;

public class DamageReceiver : AttributesSync
{
    public Health Health;
    public Avatar Avatar;

    // Called by the attacker's client.
    public void RequestDamage(int amount)
    {
        if (!Avatar.IsPossessed) return;

        if (Avatar.IsMe) TakeDamageRpc(amount);                                   // we own it: apply directly
        else InvokeRemoteMethod(nameof(TakeDamageRpc), Avatar.Possessor.Index, amount); // only the owner
    }

    [SynchronizableMethod]
    private void TakeDamageRpc(int amount) => Health.ApplyDamageLocal(amount);
}
```

Audience cheat sheet:
- `BroadcastRemoteMethod(...)` → everyone, including me
- `InvokeRemoteMethod(id, ...)` → everyone except me (default `UserId.All`)
- `InvokeRemoteMethod(id, UserId.AllInclusive, ...)` → everyone, including me
- `InvokeRemoteMethod(id, userIndex, ...)` → one user
- `InvokeRemoteMethod(id, new List<ushort>{a, b}, ...)` → listed users

**Follow-up to recipe 3, local-only projectile from an RPC:** `Instantiate` is fine (no synced state), but keep it in your client's scene for
the Multi-Client Simulation, and let only the shooter's copy report hits:

```cs
[SynchronizableMethod]
private void FireRpc(Vector2 origin, Vector2 dir)
{
    var p = Instantiate(BulletPrefab, origin, Quaternion.identity);
    if (p.scene != gameObject.scene) UnityEngine.SceneManagement.SceneManager.MoveGameObjectToScene(p, gameObject.scene);
    p.layer = gameObject.layer;                // own physics layer in the simulation
    p.GetComponent<Bullet>().Init(dir, canDamage: _isMine); // _isMine set in Possessed
}
```

---

## 5. Spawning and despawning networked objects

Setup: one `Spawner` component in the scene. Add the prefabs to its *Spawnable Objects* list. The list must be the
same on every client.

```cs
using UnityEngine;
using Alteruna.Multiplayer.Unity;

public class Shooter : MonoBehaviour
{
    public Spawner Spawner;

    public void SpawnBullet(Vector3 pos, Quaternion rot)
    {
        // By prefab name (or index). Created on every client with the same UID.
        GameObject bullet = Spawner.Spawn("Bullet", pos, rot);
        // Only the spawning client has this reference. Remote clients get their own copy.
    }

    public void Remove(GameObject spawned)
    {
        Spawner.Despawn(spawned); // never Destroy() a spawned object
    }
}
```

The spawned prefab needs its own sync components (for example `TransformSynchronizable`) if it moves. For
short-lived, predictable objects (a straight bullet), consider sending only a spawn RPC with origin and direction,
and simulating locally on each client. That costs less bandwidth than syncing every bullet.

---

## 6. Pickup that only one player can grab

**Default: an elected client decides.** Works on both builds, needs no registration. Every client that touches the
pickup sends a request to the lowest-index client; it accepts the first one and tells the winner.

```cs
using UnityEngine;
using Alteruna.Multiplayer.Unity;

[RequireComponent(typeof(SingleClientEvent))]
public class Pickup : AttributesSync
{
    [SynchronizableField] public bool Active = true; // written only by the elected client

    private bool _isElected;
    private float _nextRequest;

    private void Awake() =>
        GetComponent<SingleClientEvent>().OnClientChanged.AddListener(elected => _isElected = elected);

    // Call this on the client whose own player touches the pickup.
    public void RequestGrab()
    {
        if (!Active || !Multiplayer.InRoom || Time.time < _nextRequest) return;
        _nextRequest = Time.time + 0.5f; // don't spam; a retry reaches a new elected client if the old one left

        ushort me = Multiplayer.Me.Index;
        if (_isElected) Decide(me);
        else InvokeRemoteMethod(nameof(RequestRpc), Multiplayer.LowestUserIndex, (int)me);
    }

    [SynchronizableMethod]
    private void RequestRpc(int requester)
    {
        if (_isElected) Decide((ushort)requester);
    }

    private void Decide(ushort requester)
    {
        if (!Active) return; // someone was first
        Active = false;      // synced to everyone, including late joiners

        if (requester == Multiplayer.Me.Index) Grant();
        else InvokeRemoteMethod(nameof(GrantRpc), requester);
    }

    [SynchronizableMethod]
    private void GrantRpc() => Grant();

    private void Grant()
    {
        // The winner applies the effect to its own player (the owner writes its own state).
    }
}
```

**Alternative: resource locks** (registered build only). Useful for many independent objects that players pick up
and hold, where no single client should decide everything:

```cs
using UnityEngine;
using Alteruna.Multiplayer.Unity;
using Alteruna.Multiplayer.Unity.EventArgument;

public class Carryable : AttributesSync
{
    [SynchronizableField] public bool Taken;

    private bool _requested;

    private void Start()
    {
        Multiplayer.OnLockAcquired.AddListener(OnLockAcquired);
        Multiplayer.OnLockDenied.AddListener(OnLockDenied);
    }

    public override void OnDestroy()
    {
        if (Multiplayer != null)
        {
            Multiplayer.OnLockAcquired.RemoveListener(OnLockAcquired);
            Multiplayer.OnLockDenied.RemoveListener(OnLockDenied);
        }
        base.OnDestroy();
    }

    // Lock events fire for every lock in the room: filter by this object's UID.
    private void OnLockAcquired(LockAcquiredEvent e)
    {
        if (!_requested || e.UniqueID?.UID != UID) return;
        _requested = false;
        Taken = true;
        // pick it up ... and later: Multiplayer.UnlockResource(this);
    }

    private void OnLockDenied(LockDeniedEvent e)
    {
        if (e.UniqueID?.UID == UID) _requested = false;
    }

    public void TryGrab()
    {
        if (Taken || _requested) return;
        _requested = true;
        Multiplayer.TryLockResource(this); // the host decides through a FIFO queue
    }
}
```

`CommunicationBridgeUID.TakeOwnership(singleAttempt: true)`, `HasOwnership` and `ReleaseOwnership()` wrap the same
locks per object. While a lock request is pending, that object's RPCs are dropped.

---

## 7. Logic that only one client runs

```cs
using UnityEngine;
using Alteruna.Multiplayer.Unity;

[RequireComponent(typeof(SingleClientEvent))]
public class RoundTimer : AttributesSync
{
    [SynchronizableField] public float TimeLeft = 120f;

    private void Awake()
    {
        // Enabled only on the client with the lowest user index. Hands over when that user leaves.
        GetComponent<SingleClientEvent>().OnClientChanged.AddListener(isMine => _isMine = isMine);
    }

    private bool _isMine;

    private void Update()
    {
        if (!_isMine) return;
        TimeLeft = Mathf.Max(0, TimeLeft - Time.deltaTime);
    }
}
```

Don't put `SingleClientEvent` on an avatar. There it follows possession (`isMe`) instead of the lowest user index.

Note: this timer sends a field every frame. For lower bandwidth, sync an end timestamp once and count down locally.

---

## 8. Room/session events

```cs
using UnityEngine;
using Alteruna.Multiplayer.Unity;

// CommunicationBridge gives the right Multiplayer reference (also in the Multi-Client Simulation).
public class SessionHooks : CommunicationBridge
{
    private void Start()
    {
        var mp = Multiplayer;
        mp.OnRoomJoined.AddListener(e => Debug.Log($"Joined as {mp.Me}"));
        mp.OnOtherUserJoined.AddListener(e => Debug.Log("Someone joined"));
        mp.OnOtherUserLeft.AddListener(e => Debug.Log("Someone left"));
        mp.OnRoomLeft.AddListener(e => Debug.Log("Left room"));
    }

    // Same idea as RoomMenu's Start button: online room if connected, else local host.
    public void StartGame()
    {
        if (Multiplayer.IsConnected) Multiplayer.CreateRoom();
        else Multiplayer.Host();
    }
}
```

Other entry points: `JoinRoom(room)`, `JoinMatchmaking()`, `JoinFirstAvailable()`, `JoinWithInviteCode(code)`,
`JoinLan()`, `DirectConnect(ip)`, `LoadScene(name)` (scene change for everyone in the room).

---

## 9. Custom Synchronizable

```cs
using UnityEngine;
using Alteruna.Multiplayer.Core.MethodArguments;
using Alteruna.Multiplayer.Core.PacketProcessing;
using Alteruna.Multiplayer.Unity;

public class AimSync : Synchronizable
{
    public Vector3 Aim;
    public int Ammo;

    private Vector3 _lastAim;
    private int _lastAmmo;

    public override void AssembleData(Writer writer, SerializeInfo info)
    {
        writer.Write(Aim);   // Unity type extensions are in Alteruna.Multiplayer.Unity
        writer.Write(Ammo);
    }

    public override void DisassembleData(Reader reader, UnserializeInfo info)
    {
        Aim = reader.ReadVector3();  // same order as AssembleData
        Ammo = reader.ReadInt();
        _lastAim = Aim;              // prevent echoing the received value back
        _lastAmmo = Ammo;
    }

    private void Update()
    {
        if (Aim != _lastAim || Ammo != _lastAmmo)
        {
            _lastAim = Aim;
            _lastAmmo = Ammo;
            Commit();
        }

        base.SyncUpdate(); // required every frame
    }
}
```

Reader: `ReadBool/Byte/Short/Ushort/Int/Uint/Long/Ulong/Float/Double/String/Guid/ByteArray`, and the Unity
extensions `ReadVector2/3/4`, `ReadVector2Int/3Int`, `ReadQuaternion`, `ReadColor/Color32`, `ReadRect`,
`ReadBounds`, `ReadRay`, `ReadPose`. Writer: `Write(x)` overloads for the same types.

---

## 10. Late-join-safe effects

Problem: a field used to trigger an effect replays for joiners, because force sync sends them the current value.

Fix A: use an RPC for the effect (recipe 3). RPCs are not replayed (unless `ForceSyncMethods = true`).

Fix B: a Synchronizable that leaves itself out of the joiner snapshot:

```cs
public override void AssembleData(Writer writer, SerializeInfo info)
{
    if (info.ForceSync)
    {
        info.Discard = true; // joiner doesn't need old hits
        return;
    }
    writer.Write(HitCount);
}
```

Or send only the part a joiner needs. Write and read the same `info.ForceSync` branches on both sides.
