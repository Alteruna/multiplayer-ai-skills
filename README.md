# Alteruna Multiplayer AI skills

Skills that teach AI coding agents (Claude Code and other tools that support
[Agent Skills](https://agentskills.io)) how to build multiplayer games with the
[Alteruna Multiplayer](https://alteruna.com) SDK.

With a skill installed, the agent knows how ownership, synced fields, RPCs, spawning and late join work in Alteruna
Multiplayer, which component to use for what, and the mistakes that silently break syncing. It also knows the
difference between the git package and the Asset Store version, and how to test with several clients.

| Skill | For |
|---|---|
| `alteruna-unity` | Unity, with the git package (`com.alteruna.multiplayer`) or the Asset Store version |

More engines are planned.

## Install in Claude Code

```
/plugin marketplace add Alteruna/multiplayer-ai-skills
/plugin install alteruna-multiplayer@alteruna
```

Then start Claude Code in your project and ask for a multiplayer feature, for example
*"add health that other players can damage, with respawn"*. The skill loads automatically when it's relevant.

### Install without the plugin system

Copy `alteruna-multiplayer-plugin/skills/alteruna-unity` to one of:
- `<YourUnityProject>/.claude/skills/alteruna-unity/` (this project only)
- `~/.claude/skills/alteruna-unity/` (all projects)

For other tools that support Agent Skills, copy the same folder to the skills folder that tool uses.

## Requirements

- Alteruna Multiplayer SDK 2.2.4 or later. Features from newer SDK versions are marked as such in the skill.
- Unity 2021.3 or later.

## Feedback

Found something the agent got wrong? Open an issue with what you asked, what it wrote, and the SDK version.

## License

The skills in this repository are released under the [MIT License](LICENSE). This covers the skill files and code
samples only. The Alteruna Multiplayer SDK has its own license.
