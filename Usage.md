# Usage

## Menu

```bash
./kraken.sh
```

1. Pick a session: an existing name continues it, a new one creates it.
2. Pick a module (`1` to `5`). Missing values are asked for.
3. `C` shows the session, the sessions on disk and which tools are found. `Q` quits.

A failure or `Ctrl+C` stops the module and returns to the menu.

## Commands

```bash
./kraken.sh recon  --target example.com --session acme
./kraken.sh scan   --target 10.0.0.5 --session acme
./kraken.sh web    --url https://example.com/app --session acme
./kraken.sh vuln   --target example.com --port 8443 --session acme
./kraken.sh report --session acme
./kraken.sh sessions
./kraken.sh --help
```

- Without `--session`: `$KRAKEN_SESSION`, else `session_<YYYYMMDD>` (one per day).
- A URL without a scheme gets `http://`.
- `report` needs an existing session.

Every module, step and file: [Modules](Modules).

## Exit codes

| Code | Meaning |
|---|---|
| 0 | every step succeeded |
| 1 | a step failed, invalid input, or a required tool is missing |
| 2 | bad usage: unknown command or option, an option without a value |
| other | nmap's own exit code, for `scan` |

## Privileges

Kraken never calls `sudo`. When no raw socket can be opened (not root, no NET_RAW, rootless podman), nmap runs with `--unprivileged`: a TCP connect scan, announced once.
