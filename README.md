# julienning

julienning lets a team share a pool of Claude subscriptions from the shell.
Each shared account has a team-wide nickname: `julienning next` switches to
the best free one, `julienning accounts` shows everyone's usage and who is on
what, and the session picker carries a conversation from one account to
another. Usage and "in use" claims go to a small Cloudflare Worker your team
runs.

**Privacy.** julienning never reads, copies or sends Claude credentials; it
switches accounts only through `CLAUDE_CONFIG_DIR`. Only accounts you share
with the team report anything, and only to your team's Worker: the email and
its nickname, weekly usage, rate-limit refusals, whether you have
it open, your dev name and a random machine id. Personal accounts and session
lists stay on your machine. Details: [Policy note](docs/REFERENCE.md#policy-note).

## Install

On macOS or Linux (zsh or bash), with Claude Code already installed:

```sh
curl -fsSL https://raw.githubusercontent.com/muratgozel/julienning/main/scripts/install.sh \
  | bash
```

Copy both lines: without `| bash`, curl only prints the script. If the
installer says `~/.local/bin` is not on your PATH, run the line it prints and
open a new terminal.

## Set up

Get the Worker URL and the team token from your team lead (that's you? Start
[here](#for-the-team-lead)), then pick what fits the machine:

- **The machine you are on:** `julienning setup` asks for everything: your dev
  name (what teammates see), the Worker URL and token, which Claude accounts
  here to share and under which nickname, and whether to run claude in tmux.
- **A server or VM you reach over ssh:** run
  `julienning host add <name> [user@host]` on a machine that is already set
  up. It installs julienning there and passes on your team settings, so skip
  the installer and the token. See [Other machines](#other-machines).
- **A script:**
  `julienning setup --remote-url <url> --token <token> --share <email>`.

Setup adds a status line and hooks to each shared account's `settings.json`
and one line to your shell rc file, so open a new terminal afterwards. It is
safe to re-run.

To sign in to more accounts on a machine:

```sh
julienning new-config        # a new account; shared when its first session starts (--no-share: personal)
julienning login <nickname>  # an account the team already shares, or one that got signed out
```

## Daily use

```sh
julienning accounts          # every shared account: usage and who is on it
julienning next              # switch to the best free account, then pick a session
julienning use [nickname]    # switch to that account (none: stay), then pick a session
claude                       # runs on the selected account, in any terminal
claude-<nickname>            # claude on that account; the selection stays
julienning use <email>       # a personal (not shared) account; the selection stays
julienning pin <target>      # plain claude in this directory and below opens that account
julienning sync              # the same Claude Code settings and CLAUDE.md on every shared account
```

```
$ julienning accounts
#  NICK   ACCOUNT              WEEK              STATE                     UPDATED
1  alpha  claude1@example.com  11% → Fri 00:28   free                      2m ago
2  beta   claude2@example.com  40% → Fri 00:28   in use by ali, can (12m)  12m ago
3  gamma  claude5@example.com  100% → Fri 10:00  exhausted                 5m ago
```

WEEK is the weekly limit's used % and reset time in your local zone. `next`
only picks accounts logged in on this machine; if STATE ends in
`signed out here`, run `julienning login <nickname>`.

In a terminal, `next` and `use` then list recent sessions of the current
project from all your shared accounts (`--all` for every project). Picking one
from another account moves it to the account you switched to, after asking;
project memory is merged, never overwritten. A session open in another
terminal can't be picked.

## How it stays current

- The status line reports usage as you work. For accounts nobody is using
  through julienning, `accounts`, `next` and `use` ask Claude Code itself
  (`claude -p "/usage"`, Claude Code 2.1.301 or newer; no quota used).
- Session hooks claim an account while you have a session open on it and
  release it when the last one closes.
- julienning updates itself once a day; `julienning update` updates now, and
  `"auto_update": false` in `~/.julienning/config.json` turns it off.

## Other machines

Add a machine once with `julienning host add` (it needs key-based ssh), then
use it from here:

```sh
julienning host add box          # box: a name from ~/.ssh/config, or add user@host after it
julienning use --host box        # pick a session and run claude on box, in this terminal
julienning transfer --to box     # move a conversation into box's checkout of this repo and resume it
```

Most commands take `--host <name>`. See
[the reference](docs/REFERENCE.md#other-machines).

## Undo

- `julienning use --clear`: back to plain `claude` on your default config.
- `julienning forget <target>`: unregister one config dir and undo its
  settings.json changes; it offers to delete the dir.
- `julienning uninstall`: undo setup on this machine and offer to move every
  session into `~/.claude`, where plain `claude` finds them. `--purge` also
  removes julienning itself.

None of these unshares an account for the team; `julienning unshare` does.

## For the team lead

1. Deploy the Worker and generate the team token with
   [docs/CLOUDFLARE.md](docs/CLOUDFLARE.md); the free tier is enough to start.
2. Send teammates the Worker URL, and the token through a password manager.
3. Manage the shared accounts:

   ```sh
   julienning share <email> [--nick <nickname>]   # share an account (nickname default: the part before @)
   julienning nick <nickname> <new>               # rename it for the whole team
   julienning unshare <nickname>                  # remove it for everyone, with its usage and claims
   ```

After you rotate the token, everyone re-runs `julienning setup`, which asks for
the new one.

## More

- [docs/REFERENCE.md](docs/REFERENCE.md): every command, flag and output, and
  what setup changes.
- [Troubleshooting](docs/REFERENCE.md#troubleshooting): start with
  `~/.julienning/errors.log`.
- [docs/SPEC.md](docs/SPEC.md): the design and the CLI–Worker contract.
- Development: `make build`, `make test`, `make e2e`; see
  [Development](docs/REFERENCE.md#development).

MIT licensed; see [LICENSE](LICENSE).
