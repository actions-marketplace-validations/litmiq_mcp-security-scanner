# Getting Started with Litmiq MCP Security Scanner

Litmiq is a security grading and monitoring platform for Model Context Protocol (MCP) servers and AI agents. It scans repositories for static security review signals, publishes A+ to F scorecards and an open specification, enforces runtime tool-call policy with Guard, and monitors teams' MCP inventories continuously.

## Quick Start (GitHub Action)

Add Litmiq as a CI gate in `.github/workflows/mcp-security.yml`:

```yaml
name: MCP Security Scan
on: [push, pull_request]
jobs:
  litmiq:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: litmiq/mcp-security-scanner@v1
        with:
          path: "."
          threshold: "78"
          fail-on-critical: "true"
```

## Quick Start (CLI)

```bash
# Scan a local directory
python3 litmiq_scan.py . --threshold 78

# Scan a public GitHub repository via the Grades API
curl -s "https://litmiq.com/api/v1/grade?repo=modelcontextprotocol/servers"
```

## Coding Agents (Cursor, Claude Code, Codex)

- Drop [agents/AGENTS.md](../agents/AGENTS.md) into your repository root.
- Copy [agents/cursor-litmiq-mcp-security.mdc](../agents/cursor-litmiq-mcp-security.mdc) into `.cursor/rules/`.
- Install the Claude Code skill from [skills/litmiq-mcp-scan/SKILL.md](../skills/litmiq-mcp-scan/SKILL.md).

## Open Standard and Datasets

- **Specification:** [MCP-Score v1.0](https://github.com/litmiq/mcp-score) and https://litmiq.com/methodology/
- **Hugging Face Dataset:** https://huggingface.co/datasets/litmiq/mcp-security-index
- **Kaggle Dataset:** https://www.kaggle.com/datasets/litmiq/litmiq-mcp-and-ai-agent-security-index
