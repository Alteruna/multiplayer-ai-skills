# Testing multiplayer

You can't play the game yourself, so set up tests that the user can run, or that write logs you can read.
Start with option 1. Use options 2–3 for anything the simulation can't cover.

## 1. Multi-Client Simulation (in the editor)

*Window → Alteruna → Multi-Client Simulation*

- Each dev client is a copy of the open scene with its own `MultiplayerManager`. The main scene hosts a room over
  LAN, and the dev clients join it automatically.
- Each client is drawn with the active camera in its scene. Once an avatar spawns, the camera on that avatar is used.
  *Window → Alteruna → Multi-Client Render* shows the clients.
- Max users = the LAN limit, main scene included: **3** on the free plan and on the Asset Store build, more on paid
  plans.

- **Input:** by default every client reads the same keyboard and mouse, so all local avatars move together. In
  *Multi-Client Render*, click a client to give only it input (click it again to give input to all). This works by
  disabling the components the game disables on remote avatars, so put input in a component that sets
  `enabled = isMe` in `Possessed`.

The code must be compatible (see *Multi-Client Simulation limits* in SKILL.md): `Multiplayer` from
`CommunicationBridge` instead of `MultiplayerManager.Instance` (which throws here), no per-player statics, no
`FindObjectOfType`, local objects moved to your own scene and layer.

Good for: quick checks of joining, syncing, spawning, possession and late join. Less good for: playing input-heavy
games with several players, performance, and real network conditions. Use option 2 for those.

## 2. Separate client with a window

1. *File → Build Profiles / Build Settings → Build* a standalone player (Windows/Mac/Linux). Use windowed mode so
   both fit on screen. *Run In Background* is not needed: the SDK turns it on at runtime.
2. Run the build and the editor (or two builds) side by side.
3. Join the same room:
   - With the RoomMenu prefab: *Start* on one client, *Join* on the other.
   - Asset Store build or LAN: `Host()` on one, `JoinLan()` or `DirectConnect("127.0.0.1")` on the other.
   - Registered build online: `CreateRoom()` on one, then join from the room list, or with
     `GetInviteCode(...)` / `JoinWithInviteCode(code)`.
4. Player logs: Windows `%USERPROFILE%\AppData\LocalLow\<Company>\<Product>\Player.log`, or pass
   `-logFile <path>`.

## 3. Separate headless client

Same as option 2, but without a window, so you or the user can run several clients from a terminal and read the logs.

```
MyGame.exe -batchmode -nographics -logFile client1.log -alterunaJoin host
MyGame.exe -batchmode -nographics -logFile client2.log -alterunaJoin join
MyGame.exe -batchmode -nographics -logFile client3.log -alterunaJoin ip:192.168.1.20
```

(macOS: `MyGame.app/Contents/MacOS/MyGame ...`. Linux: `./MyGame.x86_64 ...`. Unity's *Dedicated Server* build
target also works and builds a smaller headless player.)

Add this bootstrap to the scene. Without `-alterunaJoin`, it does nothing, so normal builds aren't affected. It's a
template: adjust it to the project's own lobby flow.

```cs
using System;
using System.Collections;
using UnityEngine;
using Alteruna.Multiplayer.Unity;

/// Joins a room automatically from command-line arguments, for automated multi-client testing.
///   -alterunaJoin host        host a room (online room if connected to Alteruna Multiplayer services, otherwise LAN)
///   -alterunaJoin join        join the first available room (online if connected, otherwise LAN)
///   -alterunaJoin ip:<addr>   direct connect to an address, for example ip:127.0.0.1
///   -alterunaJoin code:<code> join with an invite code (registered build)
public class TestClientBootstrap : CommunicationBridge
{
    private const float ConnectWait = 5f;

    private IEnumerator Start()
    {
        string mode = GetArg("-alterunaJoin");
        if (mode == null) yield break;

        Multiplayer.OnRoomJoined.AddListener(_ => Debug.Log($"[TEST] joined room as {Multiplayer.Me}"));
        Multiplayer.OnOtherUserJoined.AddListener(_ => Debug.Log($"[TEST] users in room: {Multiplayer.GetUsers().Count}"));
        Multiplayer.OnOtherUserLeft.AddListener(_ => Debug.Log($"[TEST] users in room: {Multiplayer.GetUsers().Count}"));

        // Wait for the manager to start, then briefly for an online connection (registered + registered project only).
        while (Multiplayer.State == MultiplayerState.Uninitialized) yield return null;
        float until = Time.realtimeSinceStartup + ConnectWait;
        while (!Multiplayer.IsConnected && Time.realtimeSinceStartup < until)
            yield return null;

        bool online = Multiplayer.IsConnected;
        Debug.Log($"[TEST] mode={mode} online={online}");

        if (mode == "host")
        {
            if (online) Multiplayer.CreateRoom("test");
            else Multiplayer.Host();
        }
        else if (mode == "join")
        {
            if (online) Multiplayer.JoinFirstAvailable(false);
            else Multiplayer.JoinLan();
        }
        else if (mode.StartsWith("ip:")) Multiplayer.DirectConnect(mode.Substring(3));
        else if (mode.StartsWith("code:")) Multiplayer.JoinWithInviteCode(mode.Substring(5));
        else Debug.LogError($"[TEST] unknown -alterunaJoin mode '{mode}'");
    }

    private static string GetArg(string name)
    {
        string[] args = Environment.GetCommandLineArgs();
        int i = Array.IndexOf(args, name);
        return i >= 0 && i + 1 < args.Length ? args[i + 1] : null;
    }
}
```

Tips:
- Log important game events with a fixed prefix (for example `[TEST]`), so the logs are easy to search and compare.
- Start the host first and wait a moment before starting the joiners.
- For a late-join test, start the third client a few seconds after the others.
- Headless players don't run input. Drive test behaviour from the script (for example, move or fire on a timer when
  a `-alterunaBot` argument is set), or test input-driven features with option 1 or 2.
- The Asset Store build allows 3 users over LAN, so use at most 3 clients there.

## What to check

Use the checks in *Testing principles* in [concepts.md](concepts.md). In Unity also check:
- Each client controls only its own avatar, and the camera follows the right one.
- One-off effects play once per event on each client (not twice on the sender, not missing on the sender).
- *Window → Alteruna → Network Simulation* with latency and packet loss.
