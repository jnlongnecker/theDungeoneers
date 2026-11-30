- Godot Version: 4.7
- Language: GDScript
    - Static typing required
- Architecture Rules:
    - Game state separate from visuals
        - Game should be entirely simulateable without a UI
    - Autoloads:
        - TBD
    - Signal up, call down
    - Composition over inheritance unless specified otherwise
- Networking model:
    - Session host is authoritative
    - Networking is peer-to-peer
    - Use custom RPC's over `MultiplayerSynchronizer`
    - Host owns all entities
        - Peers make requests to alter entities
        - Game master has edit all permissions and can add player permissions
        - Peer changes are local and instant, once confirmed on the host they are disseminated
- Folder layout:
    - Name in snake_case
    - Folders group features
        - No folder should only have one file
- Branch strategy:
    - `master`: Most updated codebase
    - `release-[version number]`: Release branch
    - `testing`: Test branch
    - `feature-[feature name and number]`: Feature branch
    - Feature branches get merged to the testing branch. Once approved, is then merged to release branch. Release branch is merged into master once released
    - All Claude changes *must* be committed to a feature branch
- Issue workflow (e.g. "implement #3"):
    1. Read the issue with `gh issue view <number>`; ask about anything ambiguous before building
    2. Branch off `testing` as `feature-<short-name>-<issue number>` (e.g. `feature-token-movement-3`)
        - Then move the issue to "In Progress" on the project board (see Project board)
    3. Build and add tests per the testing requirements; run the full suite headless before committing
    4. Commit messages reference the issue with `Refs #<number>`
    5. Push and open a PR into `testing` with `gh pr create --base testing`, including a summary and the testing done
    6. Use `Refs #<number>`, not `Closes #<number>`: auto-close only fires on the default branch (`master`), so issues are closed manually once the work reaches `master`
    7. Never merge PRs; merging is done by the user
- Verification workflow (after a feature PR is merged into `testing`):
    1. The user tests the feature and writes feedback in a comment on the issue, then prompts for adjustments
    2. Read the feedback with `gh issue view <number> --comments`; ask about anything ambiguous before changing code
    3. Move the issue back to "In Progress" on the project board, then make adjustments on the *same* feature branch (sync it with `testing` first if `testing` has moved), following the issue workflow's build/test/commit steps
    4. Open a new PR from the feature branch into `testing`, listing which feedback items each change addresses
    5. Repeat until the user explicitly says the feature is approved
    6. On approval, open a PR from the feature branch into the upcoming `release-[version number]` branch for the user to review
        - If no release branch exists or it's unclear which is upcoming, ask; never create a release branch without asking
    7. Do not reuse a feature branch for a different issue
- Project board ("MVP", project #12 owned by `jnlongnecker`):
    - Columns: Backlog → Refined → In Progress → Needs Testing → Done → Released
    - Claude moves issues to "In Progress" by hand. `item-add` returns the existing card if the issue is already on the board, so always run both commands:
        - `item=$(gh project item-add 12 --owner jnlongnecker --url https://github.com/jnlongnecker/theDungeoneers/issues/<number> --format json --jq .id)`
        - `gh project item-edit --project-id PVT_kwHOA0mnNM4BtzdJ --id "$item" --field-id PVTSSF_lAHOA0mnNM4BtzdJzhr7DYw --single-select-option-id 47fc9ee4`
    - `.github/workflows/project_status.yml` handles the later columns when PRs are merged, using the `Refs #<number>` lines: into `testing` → Needs Testing, into `release-*` → Done, into `master` → Released
        - The workflow only moves issues forward, never back
        - Don't move issues to those columns by hand
- Testing:
    - gdUnit4
    - Unit testing requirements:
        - Test positive (valid, typical input)
        - Test negative (invalid or edge case input)
        - Test restricted user (test proper access maintained, if applicable)
    - Location: `res://test/`, mirroring the source tree (e.g. `tokens/token_state.gd` → `test/tokens/token_state_test.gd`)
    - Run headless (all tests, or pass a subfolder/file to `-a`):
        - `E:/Godot/Engine/4.7/godot_console.exe --headless --path . -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd --ignoreHeadlessMode -a res://test`
        - Exit codes: 0 = all passed, 100 = failures
        - "No test cases found" also exits 0, so always confirm the executed test count, not just the exit code
        - The "Unable to connect to host '127.0.0.1:0'" errors are expected noise (port 0 deliberately stops the interactive debugger from hanging on parse errors)
        - Reports are written to `reports/` (gitignored)
- What not to do:
    - No scene creation
    - No new autoloads
    - No script creation without asking
- Godot executable:
    - Always invoke as `E:/Godot/Engine/4.7/godot_console.exe` (exact form, forward slashes, unquoted; not on PATH)
    - Use the console build for all command-line runs so output is readable; `godot.exe` in the same folder is the editor