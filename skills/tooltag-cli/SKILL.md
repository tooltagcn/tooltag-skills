---
name: tooltag-cli
description: Use the tooltag CLI to format, minify or validate JSON, diff text files, encode or decode Base64 and URLs, compute MD5/SHA hashes, convert timestamps, and open local data in ToolTag web tools. Use when the user asks for any of these transformations or mentions tooltag.
---

# tooltag CLI

`tooltag` is a local command-line toolkit: JSON formatting / validation, line diffs,
Base64 and URL-percent codecs, MD5 / SHA hashes, Unix ↔ ISO-8601 time conversion, and a
`show` command that hands local data to a ToolTag web tool. `show` carries data in the URL
fragment only — nothing is uploaded.

## Step 0 — make sure it is installed

Before the first `tooltag` call in a session, verify the binary:

```bash
command -v tooltag >/dev/null 2>&1 && tooltag --version
```

If a version prints, continue — the version is informational, the skill does not pin one.
If the command is missing:

1. Check prerequisites: Node.js >= 18 (`node -v`), plus `curl` and `tar`.
2. Run the official installer, telling the user which command you are running:

   macOS / Linux:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/tooltagcn/tooltag-cli/main/install.sh | sh
   ```

   Windows (PowerShell):

   ```powershell
   irm https://raw.githubusercontent.com/tooltagcn/tooltag-cli/main/install.ps1 | iex
   ```

3. Verify with `tooltag --version`.
4. If the installer fails (for example no release asset is published yet), fall back to a
   source install:

   ```bash
   git clone --depth 1 https://github.com/tooltagcn/tooltag-cli.git /tmp/tooltag-cli-src
   cd /tmp/tooltag-cli-src && npm install && make build
   ```

   `make build` type-checks, compiles, and links `~/.local/bin/tooltag`.
5. If `~/.local/bin` is not on `PATH`, suggest `export PATH="$HOME/.local/bin:$PATH"` or
   call the absolute path.

Install without asking, but print the command first. No version is pinned: the installer
resolves the latest release, and `VERSION=x.y.z` is only for a deliberate pin. Do not
upgrade an existing install automatically: if a command or flag is missing, print the
installed version and ask before reinstalling the latest release.

## Command map

| Task | Command |
| --- | --- |
| Format JSON | `tooltag json fmt [input] [--indent 2\|4\|8]` |
| Minify JSON | `tooltag json min [input]` |
| Validate JSON | `tooltag json validate [input]` |
| Line diff | `tooltag diff <fileA> <fileB>` |
| Base64 | `tooltag b64 enc\|dec [input]` |
| URL percent-coding | `tooltag url enc\|dec [input]` |
| Hash | `tooltag hash md5\|sha1\|sha256\|sha512 [input]` |
| Timestamps | `tooltag ts [unix\|ms\|ISO-8601]` |
| Find a web tool | `tooltag tools [keyword] [--json]` |
| Open a web tool | `tooltag show <slug\|url> [input] [options]` |
| Help | `tooltag help [command] [--json] [--lang en]` |

## Input conventions

Local commands accept input in three forms, highest priority first:

1. An existing file path: `tooltag json fmt ./payload.json`
2. A literal value when the path does not exist: `tooltag json fmt '{"a":1}'`
3. stdin, through a pipe or an explicit `-`: `cat payload.json | tooltag json fmt`

`diff` needs two file paths; it does not read stdin.

## Recipes

```bash
# Pretty-print a file (indent 2 / 4 / 8)
tooltag json fmt config.json --indent 4

# Validate JSON; exits 1 on invalid input, prints "valid: object(N keys)"
tooltag json validate config.json

# Diff two versions of a file: "  " same, "- " only in A, "+ " only in B
tooltag diff before.json after.json

# Hash a string or a file
printf 'hello' | tooltag hash sha256
tooltag hash md5 ./artifact.bin

# Convert a timestamp (seconds, milliseconds, or ISO-8601)
tooltag ts 1765500000
tooltag ts 2025-12-12T00:40:00.000Z
```

## Web tools

`tooltag tools` lists web-tool slugs; `tooltag tools <keyword> --json` searches them and
returns structured JSON. `tooltag show <slug> [input] [options]` opens the matching ToolTag
page on the user's machine with the data in the URL fragment.

- Use `show` when the user asks to open, visualize, or view something in the browser, or
  when a browser view is genuinely the best way to check a result.
- Opening a browser is visible to the user: say that you opened it. When you only need the
  link, use `tooltag show <slug> [input] --no-open --print-url`.
- Tools that need two inputs (`diff`, `json-diff`) take two sources; `-` means stdin.
- Binary files (`.xlsx`, `.pdf`, images) are refused: `show` opens the page so the user can
  upload the file manually, and local commands exit with code 2.
- `--browser <name>` or `BROWSER` selects the browser; `--force` skips slug validation.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | success |
| 1 | usage error (unknown command, unknown tool, invalid JSON) |
| 2 | data could not be delivered (unreadable file, staging failure, binary input) |
| 3 | browser failed to open |

## Authoritative help

The CLI help is the source of truth and is machine-readable:

```bash
tooltag help --json --lang en      # every command with args, flags, examples
tooltag help <command> --lang en   # one command page
tooltag help --all                 # all pages, human readable
```

When a flag or subcommand is unclear, run the help command instead of guessing. Feature-detect
from this output rather than comparing version numbers: a flag that is absent means the
installed CLI predates it.

## Avoid

- Do not read or pipe binary files (`.xlsx`, `.pdf`, images); the CLI refuses them.
- Do not put secrets into `show` URLs; the fragment stays local, but the URL can be copied
  or shared by the user.
- Do not install a second copy or pin a version unless the user asks.
