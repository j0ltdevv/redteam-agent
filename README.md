# redteam-agent

Mission-driven offensive security agent. It orchestrates open-source tools (recon, scanning, enumeration, exploitation) inside a containerized session with a human in the loop.

> Warning: Strictly for **authorized** environments (labs, contracted pentests). The operator is responsible for staying within the authorized scope.

## Principles

- **Mission to execution**: a natural-language task becomes an action plan (recon, scan, enum, exploit, pivot, report).
- **Sandboxed execution**: steps run inside a restricted cage (`nftables`, `proxychains`, confined file writes).
- **Human-in-the-loop**: passive by default; any offensive action requires explicit operator confirmation (`oui`).
- **Traceability**: every command is logged, ending with an engagement report.
- **Configurable anonymity**: chained proxy setup documented in `references/README-anonymat.md` and `README-nftables.md`.

## Structure

- `.opencode/commands/`: operational commands (`recon`, `scan`, `enumerate`, `exploit`, `pivot`, `osint`, `report`)
- `.opencode/playbooks/`: target-specific playbooks (`webapp`, `api`, `network`, `cloud`, `ad`)
- `.opencode/prompts/agents/`: specialized agent roles (`recon`, `fuzzer`, `exploit-developer`, `report-writer`)
- `.opencode/references/`: operational doctrine (anonymity, secrets, cage)
- `.opencode/plugins/`: engagement hooks
- `references/offensive-tactics/`: tactics taxonomy (reference only, non-executable)

## Getting Started

1. Configure the agent provider (`opencode`) and sandboxed runtime.
2. Run pre-flight checks: `scripts/opsec-check.sh` (fail-closed egress OPSEC) and `scripts/check_benchmark.sh <engagement_dir>` (finding integrity and surface coverage).
3. Start an engagement in the cage session using `engage` (or `autoengage`) with target and scope.

## Known Limitations

- Secrets are not automatically encrypted by the agent; local hygiene is enforced via permissions (`600`), argv refusal, and pre-write guards (see `.opencode/references/SECRETS.md`).
- Available tools depend on what is installed inside the cage; missing tools produce a named refusal rather than silent failure.
- Anonymity guarantees only hold under the documented `proxychains`/`nftables` setup.

## License

Internal / personal research project for security professionals.
