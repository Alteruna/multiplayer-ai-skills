# Complete example: 2D arena

A small game that shows how the pieces fit together. It compiles against SDK 2.2.4 (Unity 6). It has not been
playtested, so treat it as a pattern, not a drop-in.

**Game:** WASD movement, left click shoots toward the mouse, 3 HP, respawn after 3 s at a random spot, a kill
scoreboard, and a health pickup in the middle every 10 s that only one player can take. Late joiners see the
current state.

## Design

| State / event | Who writes it | How it's sent |
|---|---|---|
| Player position | owner | `TransformSynchronizable2D` on the avatar (owner-only send). `Teleport` on spawn/respawn |
| Shot | shooter | `BroadcastRemoteMethod(FireRpc)`. Every client simulates a local projectile; only the shooter's copy reports hits |
| Damage | victim's owner | shooter → `InvokeRemoteMethod(TakeDamageRpc, victimIndex)` |
| HP, dead, kills | that player's owner | `[SynchronizableField]` on `PlayerHealth` (late joiners get them) |
| Kill credit | killer's owner | victim → `InvokeRemoteMethod(AddKillRpc, killerIndex)` |
| Pickup active | elected client (lowest index, `SingleClientEvent`) | `[SynchronizableField] Active` |
| Pickup claim | elected client decides | request RPC to `LowestUserIndex`, grant RPC to the winner |

Not shown: `ArenaInput` (a static wrapper reading WASD/mouse for both input systems) and `Scoreboard` (a
`CommunicationBridge` that draws `Kills`/`Hp` from `Multiplayer.GetAvatars()` in `OnGUI`).

## Editor setup

1. Camera: Orthographic, Size 5, Position (0, 0, -10).
2. *Alteruna → Multiplayer Manager* in the Hierarchy, and the **RoomMenu** prefab.
3. Projectile prefab: SpriteRenderer (Square sprite), Scale (0.25, 0.25, 1), `Projectile`. No collider, no Alteruna
   components.
4. Player prefab: SpriteRenderer (Square), **Avatar**, **TransformSynchronizable2D**, `PlayerController` (adds
   `PlayerHealth`). Set *Body* = its SpriteRenderer and *Projectile Prefab*.
5. MultiplayerManager: *Spawn Avatar* = **Spawn On Join**, *Avatar Prefab* = Player.
6. HealthPickup at (0, 0, 0): `HealthPickup` (adds `SingleClientEvent`), with a child `Visual` (green Square,
   Scale 0.6). Set *Visual* = the child.
7. Empty object with `Scoreboard`. Save the scene and add it to the build list.

## PlayerController.cs

Movement and shooting. `enabled = isMe` on remote copies; they still receive `FireRpc`.

```cs
using Alteruna.Multiplayer.Core;
using Alteruna.Multiplayer.Unity;
using UnityEngine;
using UnityEngine.SceneManagement;
using Avatar = Alteruna.Multiplayer.Unity.Avatar;

/// <summary>
/// Player avatar: WASD movement and shooting toward the mouse.
///
/// Who writes what:
/// - Position: the owner moves the transform, TransformSynchronizable2D sends it to everyone.
/// - Shots: the owner broadcasts a FireRpc (one-off event). Every client simulates the projectile locally,
///   but only the shooter's copy is allowed to deal damage (shooter-authoritative hits).
/// </summary>
[RequireComponent(typeof(PlayerHealth))]
public class PlayerController : AttributesSync
{
	[Header("Movement")]
	public float Speed = 6f;

	[Tooltip("Half width / half height of the arena, centered on (0,0). Players are kept inside it and respawn inside it.")]
	public Vector2 ArenaHalfSize = new Vector2(8f, 4.5f);

	[Header("Shooting")]
	public Projectile ProjectilePrefab;
	public float FireCooldown = 0.25f;
	public float ProjectileSpeed = 14f;

	[Header("Visuals")]
	public SpriteRenderer Body;
	public Color[] PlayerColors =
	{
		new Color(0.20f, 0.60f, 1.00f),
		new Color(1.00f, 0.35f, 0.35f),
		new Color(0.35f, 0.90f, 0.40f),
		new Color(1.00f, 0.80f, 0.20f),
		new Color(0.80f, 0.45f, 1.00f),
		new Color(1.00f, 0.55f, 0.15f),
	};

	public Avatar OwnerAvatar { get; private set; }
	public PlayerHealth Health { get; private set; }
	public Color PlayerColor { get; private set; } = Color.white;

	private bool _isMine;
	private float _nextFireTime;
	private Camera _camera;
	private int _fireRpcId = -1;

	private void Awake()
	{
		OwnerAvatar = GetComponent<Avatar>();
		Health = GetComponent<PlayerHealth>();
		if (Body == null) Body = GetComponent<SpriteRenderer>();
	}

	private void Start()
	{
		_fireRpcId = GetMethodAttributeId(nameof(FireRpc));
	}

	// Called on every client when this avatar gets its owner (also for late joiners).
	public override void Possessed(bool isMe, User user)
	{
		base.Possessed(isMe, user);
		_isMine = isMe;
		// Remote copies don't run Update. They still receive FireRpc while disabled.
		// The Multi-Client Simulation also uses this to route input to one client.
		enabled = isMe;

		if (PlayerColors != null && PlayerColors.Length > 0)
			PlayerColor = PlayerColors[user.Index % PlayerColors.Length];

		if (isMe)
		{
			// Start somewhere random and send it right away.
			TeleportTo(RandomSpawnPoint());
			Debug.Log($"[ARENA] I am {user.Name} (index {user.Index})");
		}
	}

	public override void Unpossessed()
	{
		base.Unpossessed();
		_isMine = false;
	}

	private void Update()
	{
		if (!_isMine || Multiplayer == null || !Multiplayer.InRoom) return;
		if (Health.IsDead) return;

		// Movement
		Vector2 move = ArenaInput.Move();
		Vector3 pos = transform.position + (Vector3)(move * (Speed * Time.deltaTime));
		Vector2 half = HalfExtents;
		pos.x = Mathf.Clamp(pos.x, -ArenaHalfSize.x + half.x, ArenaHalfSize.x - half.x);
		pos.y = Mathf.Clamp(pos.y, -ArenaHalfSize.y + half.y, ArenaHalfSize.y - half.y);
		transform.position = pos;

		// Shooting
		if (ArenaInput.FireHeld() && Time.time >= _nextFireTime && ProjectilePrefab != null)
		{
			Camera cam = GetSceneCamera();
			if (cam == null) return;

			Vector3 mouse = ArenaInput.MouseScreenPosition();
			mouse.z = Mathf.Abs(cam.transform.position.z - transform.position.z);
			Vector2 target = cam.ScreenToWorldPoint(mouse);
			Vector2 dir = target - (Vector2)transform.position;
			if (dir.sqrMagnitude < 0.0001f) return;

			_nextFireTime = Time.time + FireCooldown;
			dir.Normalize();
			Vector2 origin = (Vector2)transform.position + dir * (Mathf.Max(half.x, half.y) + 0.15f);

			// Runs on every client, including this one.
			BroadcastRemoteMethod(_fireRpcId, origin, dir);
		}
	}

	[SynchronizableMethod]
	private void FireRpc(Vector2 origin, Vector2 direction)
	{
		if (ProjectilePrefab == null) return;

		Projectile p = Instantiate(ProjectilePrefab, origin, Quaternion.identity);
		// Keep the projectile in this client's scene and layer (matters for the Multi-Client Simulation).
		if (p.gameObject.scene != gameObject.scene)
			SceneManager.MoveGameObjectToScene(p.gameObject, gameObject.scene);
		p.gameObject.layer = gameObject.layer;

		// Only the shooter's own copy may deal damage.
		p.Init(this, direction * ProjectileSpeed, canDamage: _isMine);
	}

	/// <summary>Owner only: move the player and send the new position right away.</summary>
	public void TeleportTo(Vector3 position)
	{
		if (TryGetComponent(out TransformSynchronizable2D sync)) sync.Teleport((Vector2)position);
		else transform.position = position;
	}

	/// <summary>Random point inside the arena, away from the edges.</summary>
	public Vector3 RandomSpawnPoint()
	{
		Vector2 half = HalfExtents;
		float x = Random.Range(-ArenaHalfSize.x + half.x + 0.5f, ArenaHalfSize.x - half.x - 0.5f);
		float y = Random.Range(-ArenaHalfSize.y + half.y + 0.5f, ArenaHalfSize.y - half.y - 0.5f);
		return new Vector3(x, y, transform.position.z);
	}

	/// <summary>Half size of the player square in world units (from the transform scale; a 1x1 sprite is assumed).</summary>
	public Vector2 HalfExtents => new Vector2(Mathf.Abs(transform.lossyScale.x), Mathf.Abs(transform.lossyScale.y)) * 0.5f;

	/// <summary>The User index of the owner, or -1 if not possessed.</summary>
	public int OwnerIndex => OwnerAvatar != null && OwnerAvatar.IsPossessed ? OwnerAvatar.Possessor.Index : -1;

	private Camera GetSceneCamera()
	{
		if (_camera != null && _camera.isActiveAndEnabled) return _camera;

		// Prefer a camera in this avatar's own scene, so each simulated client uses its own camera.
		foreach (GameObject root in gameObject.scene.GetRootGameObjects())
		{
			Camera c = root.GetComponentInChildren<Camera>();
			if (c != null && c.isActiveAndEnabled)
			{
				_camera = c;
				return c;
			}
		}

		_camera = Camera.main;
		return _camera;
	}
}
```

## PlayerHealth.cs

Owner-written HP, death, respawn and kills. Other clients ask the owner through targeted RPCs.

```cs
using System.Collections;
using Alteruna.Multiplayer.Core;
using Alteruna.Multiplayer.Unity;
using UnityEngine;
using Avatar = Alteruna.Multiplayer.Unity.Avatar;

/// <summary>
/// HP, death, respawn and kill count for one player.
///
/// Who writes what:
/// - Hp, IsDead and Kills are written ONLY by the owner of this avatar and synced to everyone
///   (late joiners get the current values through force sync).
/// - Other clients ask the owner to change them with targeted RPCs:
///   TakeDamageRpc (sent by the shooter) and AddKillRpc (sent by the victim to the killer).
/// </summary>
public class PlayerHealth : AttributesSync
{
	// Declaration order is the wire format. Append new synced fields/methods at the end.
	[SynchronizableField] public int Hp = 3;
	[SynchronizableField] public bool IsDead;
	[SynchronizableField] public int Kills;

	public int MaxHp = 3;
	public float RespawnDelay = 3f;

	/// <summary>Local only: Time.time when the local player respawns (for the UI).</summary>
	public float RespawnAt { get; private set; }

	private Avatar _avatar;
	private PlayerController _controller;

	private bool IsMine => _avatar != null && _avatar.IsMe;

	private void Awake()
	{
		_avatar = GetComponent<Avatar>();
		_controller = GetComponent<PlayerController>();
	}

	public override void Possessed(bool isMe, User user)
	{
		base.Possessed(isMe, user);
		if (isMe)
		{
			// The owner starts with full HP. Remote copies keep whatever value is synced to them.
			Hp = MaxHp;
			IsDead = false;
		}
	}

	// ---------- Called by other clients ----------

	/// <summary>Called on the shooter's client when its projectile hits this player.</summary>
	public void RequestDamage(ushort attackerIndex)
	{
		if (_avatar == null || !_avatar.IsPossessed || IsDead) return;

		if (IsMine) ApplyDamage(attackerIndex);
		else InvokeRemoteMethod(nameof(TakeDamageRpc), _avatar.Possessor.Index, (int)attackerIndex);
	}

	/// <summary>Called on the victim's client to give this player a kill.</summary>
	public void RequestAddKill()
	{
		if (_avatar == null || !_avatar.IsPossessed) return;

		if (IsMine) Kills++;
		else InvokeRemoteMethod(nameof(AddKillRpc), _avatar.Possessor.Index);
	}

	/// <summary>Owner only: restore HP (used by the health pickup).</summary>
	public bool Heal(int amount)
	{
		if (!IsMine || IsDead || Hp >= MaxHp) return false;
		Hp = Mathf.Min(MaxHp, Hp + amount);
		Debug.Log($"[ARENA] Healed to {Hp} HP");
		return true;
	}

	// ---------- RPCs (run on the owner) ----------

	[SynchronizableMethod]
	private void TakeDamageRpc(int attackerIndex) => ApplyDamage((ushort)attackerIndex);

	[SynchronizableMethod]
	private void AddKillRpc()
	{
		if (!IsMine) return;
		Kills++;
		Debug.Log($"[ARENA] Got a kill, total {Kills}");
	}

	// ---------- Owner logic ----------

	private void ApplyDamage(ushort attackerIndex)
	{
		if (!IsMine || IsDead) return;

		Hp = Mathf.Max(0, Hp - 1);
		Debug.Log($"[ARENA] Hit by user {attackerIndex}, HP {Hp}");

		if (Hp > 0) return;

		IsDead = true; // set in the same frame as Hp = 0

		// Credit the killer.
		Avatar killer = Multiplayer.GetAvatar(attackerIndex);
		if (killer != null && killer.TryGetComponent(out PlayerHealth killerHealth))
			killerHealth.RequestAddKill();

		Debug.Log($"[ARENA] Killed by user {attackerIndex}");
		StartCoroutine(RespawnRoutine());
	}

	private IEnumerator RespawnRoutine()
	{
		RespawnAt = Time.time + RespawnDelay;

		// Move right away while hidden, so the new position has reached everyone before we reappear.
		if (_controller != null) _controller.TeleportTo(_controller.RandomSpawnPoint());

		yield return new WaitForSeconds(RespawnDelay);

		Hp = MaxHp;
		IsDead = false;
		Debug.Log("[ARENA] Respawned");
	}

	// ---------- Visuals (every client) ----------

	private void Update()
	{
		if (_controller == null || _controller.Body == null) return;

		SpriteRenderer body = _controller.Body;
		body.enabled = !IsDead;

		// Fade a bit as HP drops.
		Color c = _controller.PlayerColor;
		c.a = Mathf.Lerp(0.35f, 1f, MaxHp > 0 ? (float)Hp / MaxHp : 1f);
		body.color = c;
	}
}
```

## Projectile.cs

Local, non-networked. Finds hits through this client's own avatars, so it needs no physics.

```cs
using UnityEngine;
using Avatar = Alteruna.Multiplayer.Unity.Avatar;

/// <summary>
/// Local, non-networked projectile. Every client creates its own copy from PlayerController.FireRpc.
/// Only the shooter's copy (canDamage = true) reports hits. The other copies are visual only.
///
/// Hits are found by checking the avatars of this client's own MultiplayerManager instead of using physics,
/// so it needs no colliders and works with the Multi-Client Simulation.
/// </summary>
public class Projectile : MonoBehaviour
{
	public float Radius = 0.12f;
	public float Lifetime = 2f;

	private PlayerController _shooter;
	private Vector2 _velocity;
	private bool _canDamage;
	private float _dieAt;

	public void Init(PlayerController shooter, Vector2 velocity, bool canDamage)
	{
		_shooter = shooter;
		_velocity = velocity;
		_canDamage = canDamage;
		_dieAt = Time.time + Lifetime;
	}

	private void Update()
	{
		// Shooter left the room (avatar despawned) or projectile expired.
		if (_shooter == null || _shooter.Multiplayer == null || Time.time >= _dieAt)
		{
			Destroy(gameObject);
			return;
		}

		transform.position += (Vector3)(_velocity * Time.deltaTime);
		Vector2 pos = transform.position;

		// Left the arena.
		Vector2 arena = _shooter.ArenaHalfSize;
		if (Mathf.Abs(pos.x) > arena.x || Mathf.Abs(pos.y) > arena.y)
		{
			Destroy(gameObject);
			return;
		}

		var avatars = _shooter.Multiplayer.GetAvatars();
		if (avatars == null) return;

		foreach (Avatar avatar in avatars)
		{
			if (avatar == null || avatar.gameObject == _shooter.gameObject || !avatar.IsPossessed) continue;
			if (!avatar.TryGetComponent(out PlayerController target)) continue;
			if (target.Health.IsDead) continue;

			Vector2 d = pos - (Vector2)avatar.transform.position;
			Vector2 half = target.HalfExtents;
			if (Mathf.Abs(d.x) > half.x + Radius || Mathf.Abs(d.y) > half.y + Radius) continue;

			if (_canDamage && _shooter.OwnerIndex >= 0)
				target.Health.RequestDamage((ushort)_shooter.OwnerIndex);

			Destroy(gameObject);
			return;
		}
	}
}
```

## HealthPickup.cs

Scene object. The elected client runs the timer and decides who gets it.

```cs
using Alteruna.Multiplayer.Unity;
using UnityEngine;
using Avatar = Alteruna.Multiplayer.Unity.Avatar;

/// <summary>
/// Health pickup in the middle of the arena. Place it in the scene (not spawned).
///
/// Who writes what:
/// - One elected client (lowest user index, via SingleClientEvent) owns the pickup: it runs the 10 s timer,
///   writes the synced <see cref="Active"/> flag, and decides who gets the pickup.
/// - A client whose player touches the pickup sends a request to the elected client. The first request that
///   arrives while the pickup is active wins, so only one player can take it. Later requests are ignored.
/// - The winner is told with a targeted RPC and heals its own player (the owner writes its own HP).
/// Late joiners get <see cref="Active"/> through force sync. If the elected client leaves, the next-lowest
/// index takes over.
/// </summary>
[RequireComponent(typeof(SingleClientEvent))]
public class HealthPickup : AttributesSync
{
	// Declaration order is the wire format. Append new synced fields/methods at the end.
	[SynchronizableField] public bool Active;

	[Tooltip("Seconds between the pickup being taken (or the game starting) and a new one appearing.")]
	public float Interval = 10f;
	public int HealAmount = 1;
	public float PickupRadius = 0.8f;
	[Tooltip("If true, players at full HP walk over the pickup without taking it.")]
	public bool OnlyWhenDamaged = true;
	[Tooltip("Child object that is shown while the pickup is active. Must be a CHILD, not this object.")]
	public GameObject Visual;

	private bool _isElected;
	private float _timer;
	private float _nextRequestTime;

	private void Awake()
	{
		GetComponent<SingleClientEvent>().OnClientChanged.AddListener(isElected =>
		{
			_isElected = isElected;
			_timer = 0f;
			if (isElected) Debug.Log("[ARENA] This client now runs the health pickup");
		});
	}

	private void Update()
	{
		if (Visual != null && Visual != gameObject && Visual.activeSelf != Active)
			Visual.SetActive(Active);

		if (Multiplayer == null || !Multiplayer.InRoom) return;

		// Elected client: spawn timer.
		if (_isElected && !Active)
		{
			_timer += Time.deltaTime;
			if (_timer >= Interval)
			{
				_timer = 0f;
				Active = true;
				Debug.Log("[ARENA] Health pickup appeared");
			}
		}

		// Every client: does MY player touch it?
		if (Active && Time.time >= _nextRequestTime) TryRequestPickup();
	}

	private void TryRequestPickup()
	{
		Avatar me = Multiplayer.GetAvatar();
		if (me == null || !me.TryGetComponent(out PlayerController player)) return;

		PlayerHealth health = player.Health;
		if (health.IsDead) return;
		if (OnlyWhenDamaged && health.Hp >= health.MaxHp) return;

		Vector2 d = me.transform.position - transform.position;
		Vector2 half = player.HalfExtents;
		if (Mathf.Abs(d.x) > half.x + PickupRadius || Mathf.Abs(d.y) > half.y + PickupRadius) return;

		// Don't spam requests. If the elected client left, the retry goes to the new one.
		_nextRequestTime = Time.time + 0.5f;

		ushort myIndex = Multiplayer.Me.Index;
		if (_isElected) HandleRequest(myIndex);
		else InvokeRemoteMethod(nameof(RequestPickupRpc), Multiplayer.LowestUserIndex, (int)myIndex);
	}

	// ---------- Elected client ----------

	[SynchronizableMethod]
	private void RequestPickupRpc(int requesterIndex)
	{
		if (!_isElected) return;
		HandleRequest((ushort)requesterIndex);
	}

	private void HandleRequest(ushort requesterIndex)
	{
		if (!Active) return; // someone was first

		Active = false;
		_timer = 0f;
		Debug.Log($"[ARENA] Health pickup taken by user {requesterIndex}");

		if (requesterIndex == Multiplayer.Me.Index) GrantLocal();
		else InvokeRemoteMethod(nameof(GrantPickupRpc), requesterIndex);
	}

	// ---------- Winner ----------

	[SynchronizableMethod]
	private void GrantPickupRpc() => GrantLocal();

	private void GrantLocal()
	{
		Avatar me = Multiplayer.GetAvatar();
		if (me != null && me.TryGetComponent(out PlayerHealth health))
			health.Heal(HealAmount);
	}
}
```
