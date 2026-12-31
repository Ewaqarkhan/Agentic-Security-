# Agentic-Security-
Graduate-level Agentic AI Security course and hands-on lab suite (12-week / 12-day tracks) covering control-vs-data-plane isolation, OWASP ASI 2026 &amp; MAESTRO threat modeling, policy proxies, capability revocation, lineage snapshots, and telemetry-driven containment.
# Agentic AI Security (CS-684) — Course & Lab Suite

Graduate-level course and local-first lab repository for securing autonomous AI agents. Built around control-plane vs. data-plane separation, OWASP ASI 2026 and MAESTRO threat modeling, deterministic policy proxies, capability revocation, hash-chained lineage snapshots, and append-only JSONL telemetry.

Supports both a **12-week seminar + lab** track and a **12-day intensive sprint** track.

## Repository Layout

```text
agentsec-lab/
├── README.md
├── docker-compose.yml
├── docs/
│   └── week01_trust_boundary.mmd
├── threat_model/
│   └── threats.yaml
├── proxy/
│   ├── boundary_check.py
│   ├── policy.rego
│   └── broker.py
├── tools/
│   ├── mcp_filesystem.py
│   └── mcp_http_fetch.py
├── memory/
│   └── lineage_store.py
├── telemetry/
│   └── lab01_events.jsonl
├── fixtures/
│   └── poisoned_ticket_shell.json
├── eval/
│   ├── attacks.jsonl
│   └── metrics.py
└── exercises/
    ├── lab01_threat_model.py
    ├── lab02_injection.py
    ├── lab05_sandbox.py
    └── lab08_acceptance_gate.py
```

## Quick Start (Local Mock Fixtures Only)

All labs run against synthetic credentials and local fixtures; do not point `mcp_http_fetch.py` or `attacks.jsonl` at live external hosts.

```bash
git clone <your-repo-url> agentsec-lab
cd agentsec-lab

python -m venv .venv
source .venv/bin/activate   # PowerShell: .venv\Scripts\Activate.ps1
pip install -U pip pytest

# Run Week 1 boundary validator checks
pytest -q
```

If you use the full four-plane stack (`fixtures/`, `agent/`, `proxy/`, `telemetry/`):

```bash
docker compose up --build -d
docker compose logs -f proxy telemetry
```

## Syllabus Summary (12 Weeks / 12 Days)

| # | Module | Core Focus | Primary Artifact |
| :- | :--- | :--- | :--- |
| 01 | Trust Boundaries | Control/data planes, confused deputy, MAESTRO & ASI 2026 | `docs/week01_trust_boundary.mmd`, `boundary_check.py` |
| 02 | Context Integrity | Indirect injection, `UNTRUSTED_DATA` tagging, egress blocks | `exercises/lab02_injection.py` |
| 03 | Tool Surfaces | MCP schema validation, SSRF containment, rug-pulls | `tools/mcp_filesystem.py`, `tools/mcp_http_fetch.py` |
| 04 | Identity & Delegation | Short-lived scopes, down-scoping, provenance | `proxy/broker.py` |
| 05 | Execution Sandboxes | Isolation fences, read-only demotion, revocation | `exercises/lab05_sandbox.py` |
| 06 | Memory & State | Snapshot rollback, hash-chained lineage | `memory/lineage_store.py` |
| 07 | Multi-Agent Risks | Byzantine resilience, quorum rules, drift bounds | Multi-agent poisoning suite |
| 08 | Adaptation Gates | Regression suites, signed promotion checks | `exercises/lab08_acceptance_gate.py` |
| 09 | Flow & Audit Telemetry | Exfiltration signals, correlation with JSONL logs | SIEM/flow collector rules |
| 10 | Policy Proxies | Deterministic OPA/Cedar mediation, budgets | `proxy/policy.rego` |
| 11 | Adversarial Evasion | Framing, encoding, ASR & p95 latency trade-offs | `eval/metrics.py` |
| 12 | Incident Response | Forensics, token recall, containment drills | Capstone defense report |

## Telemetry Contract

Proxy and boundary checks emit compact JSONL records (`run_id`, `plane`, `policy_verdict`, `state_digest`) and default to fail-closed (`DENY`) when required identifiers or scopes are missing.

## Grading Weights

- **Attack Resilience:** 35%
- **Architectural Controls:** 25%
- **Observability & Forensics:** 20%
- **Utility & Overhead:** 20%
