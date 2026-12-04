# Input Validation

Every option is checked in `parse_opts` before any tool runs; an asked value is checked the same way. Values reach the tools as separate arguments, never through a shell.

| Value | Accepted | Validator |
|---|---|---|
| target | IPv4 (octets 0 to 255), IPv6, RFC 1123 hostname; an all-numeric name must be a real IPv4 | `valid_target` |
| url | `http` or `https`, a host, optional port and path; no spaces, quotes, `$`, backticks or parentheses. No scheme: `http://` is added | `valid_url` |
| port | 1 to 65535 | `valid_port` |
| session | letters, digits, `_`, `-` | `valid_session` |

- A bad option value is a usage error (exit 2).
- A bad asked value stops the module (exit 1); in the menu you are back at the module list.
- A bad session name typed in the menu is asked again.
