# Git package vs. Asset Store build

There are two builds of the Unity SDK. People mix them up all the time. Find out which one the user has before
giving setup or online advice.

| | **Git package (registered build)** | **Asset Store (unregistered build)** |
|---|---|---|
| How it's installed | Package Manager → *Add package from git URL* → `https://github.com/Alteruna/multiplayer-sdk-unity-package.git` | Unity Asset Store |
| How to spot it | `Packages/manifest.json` has `com.alteruna.multiplayer` pointing at the GitHub URL | SDK files are imported under `Assets/` (no git entry in `manifest.json`) |
| At runtime | `Alteruna.Multiplayer.Unity.Info.IsRegisteredVersion == true` (SDK newer than 2.2.4) | `Info.IsRegisteredVersion == false` |
| *Window → Alteruna → Register Project* menu | Yes | **No. The menu doesn't exist in this build.** |
| Online rooms, matchmaking, room list, invite codes | Yes, after registering a project | **No. LAN / direct connect only.** |
| `CreateRoom()` | Creates an online room | Falls back to `Host()` (local host) |
| `StartRemoteServer()`, `NewGameClient()`, `NewPlayerClient()` | Yes | No (logs an error or throws "Unsuported version") |
| Player limit | Online: up to 65533 per room. LAN: 3 on the free plan, more on paid plans | **3 users over LAN** |
| Resource locks / `TakeOwnership` / `HasOwnership` | Yes | Not supported (`HasOwnership` never becomes true) |
| Voice chat | Yes | Not included |
| WebGL | Online rooms over secure WebSocket | SDK newer than 2.2.4: the browser joins a LAN host (editor or desktop build using **TCP** transport) with `DirectConnect(ip)`. No LAN discovery or hosting in the browser. The page must be served over `http`, since browsers block `ws://` from `https` pages |

## How to respond

- **"How do I register my project?" or "I can't find the Register menu"**: they almost certainly have the Asset
  Store build. Explain that it is LAN-only and can't be registered. For online play, they remove the Asset Store
  copy and install the git package, then register.
- **Git package, but online doesn't work**: check whether the project is registered. The console logs
  `Alteruna Multiplayer unregistered` when no project id is set. Register with *Window → Alteruna → Register
  Project*, using the v2 project id from https://portal.mp2.alteruna.com (GUID format
  `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX`). A v1 license key does not work. Without a project id, the git package
  also only works locally.
- **Asset Store build**: don't write code that depends on locks, ownership, voice, `StartRemoteServer`, or online
  rooms. Use `Host()` / `JoinLan()` / `DirectConnect(ip)`, `SingleClientEvent` for "one client decides", and test
  on the same network.
- **Not sure which build**: check `Packages/manifest.json` and look for the SDK under `Assets/`, or ask the user.
  Don't guess. Code that has to work with both builds can branch on `Info.IsRegisteredVersion` (SDK newer than 2.2.4).

Installing the git package: *Window → Package Manager → + → Add package from git URL*, then paste the URL above.
Unity 2021.3 or later. Don't install both builds in one project.
