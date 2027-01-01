---
name: litmiq-mcp-scan
description: Run a Litmiq static security scan on an MCP server or AI agent repository and check its MCP-Score grade (A+ to F). Use before adding an MCP server, reviewing an MCP PR, or hardening agent tools.
---

# Litmiq MCP Security Scan

Run a deterministic static security review against [MCP-Score v1.0](https://litmiq.com/methodology/) (https://github.com/litmiq/mcp-score).

## Option 1: Query a public GitHub repository (zero install)

```bash
curl -s "https://litmiq.com/api/v1/grade?repo=OWNER/REPO"
```

If the Litmiq MCP server (`https://litmiq.com/api/mcp`) is connected, call `get_scorecard` or `scan_repo` directly.

## Option 2: Scan the local repository

If `litmiq` is installed (or running from a clone of `github.com/litmiq/mcp-security-scanner`):

```bash
litmiq scan . --format json --threshold 78
```

Or run directly with Python:

```bash
python3 litmiq_scan.py . --threshold 78
```

## Interpreting Results

- Grades run from **A+** (95 to 100) down to **F** (0 to 49) under MCP-Score v1.0.
- Focus first on `critical` (20 pts) and `high` (10 pts) findings in execution, access, prompt injection, and secret handling.
- Every grade is a static review signal for human review, not a certification or audit.
- To enforce grades and tool-call policies at runtime, wrap the MCP client with Litmiq Guard (`https://github.com/litmiq/guard`).
