# Modules

Each module is a command (`kraken <module> [options]`) and a menu entry. A missing value is asked for. Results go to a folder of the current session: see [Sessions & Output](Sessions-and-Output).

## recon (menu 1)

`kraken recon --target <domain|ip>`. Needs dig.

| Step | Tool | File in `recon_<target>/` |
|---|---|---|
| Reachability | ping (1 packet) | none: a silent host is a warning, ICMP is often filtered |
| DNS records A, AAAA, MX, NS, TXT, CNAME | dig | `dns_records.txt` |
| Subdomains | subfinder | `subdomains.txt` (skipped with a warning if subfinder is missing) |
| WHOIS | whois | `whois.txt` (skipped if whois is missing) |
| Reverse DNS of the first A record | dig -x | `reverse_dns.txt` |

A failed step is logged, the others still run, and the command returns 1.

## scan (menu 2)

`kraken scan --target <domain|ip>`. Needs nmap.

| Step | nmap options | File in `scan_<target>/` |
|---|---|---|
| Quick scan | `-Pn -T4 --top-ports 100` | `nmap_quick.txt` |
| Services, only if the quick scan succeeded | `-Pn -sV --open` | `nmap_services.txt` |

Without a raw socket both run with `--unprivileged`. A failure returns nmap's exit code.

## web (menu 3)

`kraken web --url <url>`. Needs curl. The URL must answer, else the module stops.

| Step | File in `web_<host_port_path>/` |
|---|---|
| HTTP headers (`curl -I`) | `headers.txt` |
| Common paths: admin, login, api, .git, .env and more, `KRAKEN_WEB_JOBS` at a time | `directories.txt`: `FOUND` (200), `AUTH` (401), `FORBIDDEN` (403) |
| Technology hints: WordPress, Drupal, Joomla in the page, `Server` and `X-Powered-By` headers | `technologies.txt` |
| robots.txt | `robots.txt` |

## vuln (menu 4)

`kraken vuln --target <host> [--port <n>]`. Needs curl; the TLS check also needs openssl. The port defaults to 443.

| Check | Finding written to `vuln_<target>/findings.txt` |
|---|---|
| TLS certificate on `target:port` | saved as `ssl_cert.txt`; no TLS is a warning |
| `OPTIONS` on `http://target` | `HTTP_METHODS: Allow: ...` |
| X-Frame-Options, Content-Security-Policy, Strict-Transport-Security | `MISSING_HEADER: <name>` for each missing one |
| `Server` header | `INFO_DISCLOSURE: Server: ...` |

A basic assessment: use specialized tools for in-depth testing.

## report (menu 5)

`kraken report --session <name>`. Reads every module folder of the session and writes `REPORT_<YYYYMMDD_HHMMSS>.txt` and `.md`:

- a summary: findings, hosts, open ports, targets;
- one section per module with its key results;
- recommendations drawn from the findings.

## sessions

`kraken sessions` lists the sessions, newest first, with their size and file count.
