# Sessions & Output

A session is one folder of results. Every module run writes into the current session.

## Where

| Situation | Base folder |
|---|---|
| `KRAKEN_BASE_DIR` is set | `$KRAKEN_BASE_DIR` |
| In a RedZone box | `$REDZONE_DATA/kraken_output` (on the host: `~/.local/share/redzone/kraken/kraken_output/`) |
| Otherwise | `./kraken_output`, relative to where you run Kraken |

## Which session

1. `--session <name>` on the command.
2. In the menu, the session picked at start.
3. `$KRAKEN_SESSION`.
4. `session_<YYYYMMDD>`: one session per day.

A name is letters, digits, `_` and `-` only, so it can never leave the base folder.

## Layout

```
<base>/<session>/
  kraken.log                  every log line, timestamped, no colors
  recon_<target>/             dns_records.txt subdomains.txt whois.txt reverse_dns.txt
  scan_<target>/              nmap_quick.txt nmap_services.txt
  web_<host_port_path>/       headers.txt directories.txt technologies.txt robots.txt
  vuln_<target>/              findings.txt ssl_cert.txt
  REPORT_<stamp>.txt / .md
```

- Running a module again on the same target overwrites its folder.
- `kraken.log` keeps the whole history of the session: an audit trail of what ran and when.
- `https://example.com:8443/app` gives the folder `web_example.com_8443_app`.
