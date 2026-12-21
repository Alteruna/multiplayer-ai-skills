# Contributing

A Claude Code plugin that teaches AI coding agents how to build multiplayer games with the Alteruna Multiplayer SDK.

```
multiplayer-ai-skills/
  .claude-plugin/marketplace.json      marketplace listing
  alteruna-multiplayer-plugin/
    .claude-plugin/plugin.json, icon.png
    build.py                           copies shared/ into every skill
    shared/
      concepts.md                      engine-independent model (edit here only)
    skills/
      alteruna-unity/                  Unity SDK skill
        SKILL.md
        references/
          concepts.md                  generated copy of shared/concepts.md
          recipes.md, example-arena.md, api.md, versions.md, testing.md, migration.md
```

Planned skills: `alteruna-godot`, and `alteruna-native` (C#/.NET, C++ and C share the same core API).

## Editing

- Engine-independent concepts (model, who writes state, late join, locks, registration, limits, testing
  principles) go in `shared/concepts.md`. Engine-specific API, setup and recipes go in the engine skill.
- After changing anything in `shared/`, run `python build.py`. Each skill must be self-contained when installed, so
  shared files are copied, not linked. `python build.py --check` fails if a copy is out of date (useful in CI).
- Every API name in a skill is checked against the SDK source (and code samples compile). When the public API changes, update that skill's
  `references/api.md` and any recipe that uses the changed member.

## Adding a skill

1. Create `skills/alteruna-<engine>/SKILL.md` with `name` and a `description` that names the engine and its
   project markers (for example `project.godot` or `addons/alteruna`), so it only triggers in matching projects.
2. Start it with: read `references/concepts.md` first.
3. Run `python build.py`.

## Try it locally

```
claude plugin validate ./alteruna-multiplayer-plugin
```

In Claude Code, from any project:

```
/plugin marketplace add <path to this repo>
/plugin install alteruna-multiplayer@alteruna
```

Or copy `skills/alteruna-unity` into `<UnityProject>/.claude/skills/` (run `build.py` first).

## Evaluating

Run the same tasks on a fresh project, once with the plugin and once without. For each run, count compile errors,
wrong API calls, and multiplayer bugs found in a two-client test (including a late join).

Unity tasks:
1. Two-player top-down movement with avatars spawned on join.
2. Shooting with a sound and muzzle flash that everyone sees.
3. Health that other players can reduce, with death and respawn.
4. A pickup that only one player can get.
5. A shared round timer that keeps working when the first player leaves.
6. A door that late-joining players see in the correct state.
7. Port a small Photon PUN 2 script to Alteruna Multiplayer.
8. "How do I register my project?" asked in a project with the Asset Store version.

## Releasing

1. Run `python alteruna-multiplayer-plugin/build.py --check` and `claude plugin validate ./alteruna-multiplayer-plugin`.
2. Bump `version` in `alteruna-multiplayer-plugin/.claude-plugin/plugin.json`. Users get updates when the version
   changes.
3. Push to `main`.

The icon (`.claude-plugin/icon.png`) becomes the plugin directory listing icon only the first time the plugin is
submitted in the developer portal. Changing it later doesn't update the listing.

## Making the repo public

1. Make the GitHub repo public.
2. In `au-trinity-lib`, rename `Alteruna.Doc/Guides/AIGuide.md.draft` to `AIGuide.md` so it is published in the SDK
   docs, and add a link to it from the other guides.
3. Add a short "Building with AI agents" section with the install commands to the Unity package README.
4. Submit the plugin to the plugin directory. The icon is taken from the first submission only.
