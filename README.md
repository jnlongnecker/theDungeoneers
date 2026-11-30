# The Dungeoneers

A virtual tabletop for running tabletop RPG sessions, built with Godot.

## Tech stack

- **Engine:** Godot 4.7
- **Language:** GDScript (statically typed)
- **Testing:** [gdUnit4](https://github.com/MikeSchulze/gdUnit4) 6.2.0

## Architecture

- **Simulation first:** game state is kept separate from visuals, so a session can run entirely without a UI.
- **Networking:** peer-to-peer, with the session host as the authority.
  - The host owns all entities. Peers send requests to change them.
  - Peer changes apply locally at once, then are sent to everyone else once the host confirms them.
  - The game master can edit everything and grants permissions to players.

## Getting started

1. Install [Godot 4.7](https://godotengine.org/download) (standard build, not .NET).
2. Clone the repository and open `project.godot` in Godot.

## Running tests

Tests live in `test/`, which mirrors the source tree. Run them from the editor's gdUnit4 panel, or headless from the project root:

```sh
<path-to-godot-console-exe> --headless --path . -s -d --remote-debug tcp://127.0.0.1:0 \
  res://addons/gdUnit4/bin/GdUnitCmdTool.gd --ignoreHeadlessMode -a res://test
```

- Exit code `0` means all tests passed, and `100` means there were failures.
- HTML and XML reports are written to `reports/`.

## Branching

| Branch | Purpose |
| --- | --- |
| `master` | Latest released code |
| `release-<version>` | Release in preparation |
| `testing` | Integration and manual testing |
| `feature-<name>-<issue>` | Work for a single issue |

Work flows from feature branches into `testing`, then into a release branch, then into `master` once released.
