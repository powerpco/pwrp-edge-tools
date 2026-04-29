# pwrp-edge-tools

Public diagnostic binaries for PowerP edge gateways (used when WireGuard / private artifact storage are unreachable).

These are read-only protocol diagnostic clients (no credentials embedded). Sensitive endpoints and secrets stay in `.env` files on the gateway and are never embedded in binaries.

## Releases

- **iec104-v2.0.0** — IEC 60870-5-104 diagnostic client (`pwrp-edge-iec104`, x86-64 Linux). Modes: `--check-config`, `--test-connect`, `--dry-run`.
