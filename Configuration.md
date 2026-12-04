# Configuration

No config file: environment variables, set inline or exported.

| Variable | Default | Effect |
|---|---|---|
| `KRAKEN_BASE_DIR` | `$REDZONE_DATA/kraken_output` in a box, else `./kraken_output` | root folder of the sessions |
| `KRAKEN_SESSION` | `session_<YYYYMMDD>` | session used when `--session` is not given |
| `KRAKEN_WEB_JOBS` | `8` | paths probed at once by `web`; lower it to stay gentle on a target |
| `NO_COLOR` | unset | any value turns colors off |

```bash
KRAKEN_BASE_DIR=/data/engagements KRAKEN_SESSION=acme ./kraken.sh recon --target example.com
KRAKEN_WEB_JOBS=2 ./kraken.sh web --url https://example.com
```

Colors are also off when stderr is not a terminal.

## Menu panel (`C`)

Shows the current session and its folder, the sessions on disk, and which of nmap, dig, whois, subfinder, ping, openssl and curl are found on `PATH`.
