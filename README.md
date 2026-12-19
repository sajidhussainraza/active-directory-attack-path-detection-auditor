<p align="center">
  <img src="assets/banner.svg" alt="Active Directory Attack Path Detection Auditor banner" width="1280">
</p>

<h1 align="center">Active Directory Attack Path Detection Auditor</h1>

<p align="center"><strong>Audit declared detection coverage for Active Directory attack paths: Kerberoasting, AS-REP roasting, DCSync, ACL abuse, delegation abuse and golden-ticket signals. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Attackers walk the graph. Audit whether you see the path. This tool turns a declared detection program posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: offensive security.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 active_directory_attack_path_detection_auditor.py examples/sample-hardened.json
python3 active_directory_attack_path_detection_auditor.py examples/sample-exposed.json --format json
python3 active_directory_attack_path_detection_auditor.py examples/sample-critical.json --format csv --output report.csv
python3 active_directory_attack_path_detection_auditor.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "detection_programs": [
    {"id": "detection-program-1", "criticality": "critical",
     "kerberoasting_detected": true, "dcsync_alerted": false}
  ]
}
```

Each detection program declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `kerberoasting_detected` | critical | 20 | Kerberoasting not detected |
| `dcsync_alerted` | critical | 18 | DCSync not alerted |
| `acl_changes_monitored` | high | 14 | ACL changes not monitored |
| `delegation_abuse_checked` | high | 12 | Delegation abuse not checked |
| `asrep_roasting_detected` | high | 12 | AS-REP roasting not detected |
| `golden_ticket_signals` | medium | 10 | Golden-ticket signals absent |
| `tiering_enforced` | medium | 8 | Admin tiering not enforced |
| `attack_paths_reviewed` | low | 6 | Attack paths not reviewed |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
