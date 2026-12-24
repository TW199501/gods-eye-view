# SSH Host for gods-eye-view

## Prepare the connection

Verify the host key fingerprint at the machine's console before trusting it in
`known_hosts`. Set up passwordless key authentication and install Git, Node.js
(`node`), `npm`, `gh`, `codegraph` and `opencode` on the host.

On the Mac, copy `ssh-state.example.json` to
`${XDG_CONFIG_HOME:-$HOME/.config}/orca-vm/gods-eye-view/ssh-state.json`.
Set `host` to `<host>`, `username` to `<username>` and `projectRoot` to
`<projectRoot>`, the absolute path for the host checkout. Keep this file private.

For each field, a nonempty environment override wins and skips the file lookup.
Otherwise the script reads the state file selected by `ORCA_SSH_STATE_FILE`
(or the default path above), then falls back to the script default.
Only a missing host, username or project root after merging stops the script
for missing settings. Invalid JSON affects only fields read from the file.
An unreadable required value stops creation. Optional values can fall back to
defaults or remain unset. Overrides still work. Fix JSON errors on stderr
even when creation succeeds.

### Compare the request with the checkout

| Requested values | Actual checkout |
| --- | --- |
| Recover `repoUrl` and `repoRef` from the original environment, selected file and script defaults in that order. The create JSON omits both. | On the host inspect `git remote get-url origin`, `git branch --show-current` and `git rev-parse HEAD`. Check the original stderr for the sync outcome. |

To verify arguments, replay the same inputs with a stub `ssh` first on `PATH`
that only logs arguments and never connects. Read `repo_url=` and `repo_ref=`
from its log. This replay establishes the request only.

For example, the state file specifies this fork and `dev`. The clean checkout
has this fork as `origin` and is on `dev`. Override `ORCA_SSH_REPO_URL` with a
different URL and `ORCA_SSH_REPO_REF` with a different branch. The request uses
both overrides. The script uses the URL only for the first clone. Here the
branch mismatch appears on stderr and creation succeeds without changing
`origin`, the branch or `HEAD`.

## Create a workspace

On the Mac, switch **Run on** back to **Local Mac** if another machine was
selected. Then choose **Per-workspace environment → SSH Host**.
The worktree lives at `<projectRoot>/.orca/worktrees/gods-eye-view/<name>`
on the host. The Mac briefly shows `.orca-preparing/` and adds no local worktree.
If the host is also a paired Orca server, two sidebar entries refer to the
same directory.

If setup did not run automatically, run this once inside the host worktree.
Puppeteer downloads its browser into the user's cache according to package settings.

<!-- install -->

```bash
npm ci
```

## Check stderr even after success

- Uncommitted changes or a branch other than `repoRef` skip synchronization.
- An existing checkout fetches from its own `origin` without checking its URL.
  If fast-forward fails after fetch, the old `HEAD` stays in place. The message
  always says `local commits`. Check Git's error for the actual cause.
- An ahead-only branch reports success but its `HEAD` still differs from
  `origin/<repoRef>`.
- Missing tools from the list above produce warnings, except missing Git,
  which stops creation.

The menu reads `orca.yaml` only from the main checkout on the Mac.
Keep that checkout on `dev` so the recipe remains available.
