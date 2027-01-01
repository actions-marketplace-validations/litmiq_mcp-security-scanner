# Litmiq MCP Security Rules for Coding Agents (AGENTS.md)

Use this snippet in your repository's `AGENTS.md` (or `.cursor/rules/`) so coding agents check MCP servers and AI agent code with Litmiq before adding or shipping them.

## Rules

1. **Before adding any new MCP server** to `mcp.json`, `claude_desktop_config.json`, or `.cursor/mcp.json`, check its public Litmiq MCP-Score grade via:
   - MCP tool `get_scorecard` or `scan_repo` on `https://litmiq.com/api/mcp`, or
   - REST API: `curl -s "https://litmiq.com/api/v1/grade?repo=owner/repo"`
2. **Before opening a pull request** on an MCP server or AI agent repository, run the static scanner locally:
   ```bash
   python3 litmiq_scan.py . --threshold 78
   ```
   or via the GitHub Action `litmiq/mcp-security-scanner@v1`.
3. **Never introduce high-risk static patterns** flagged by [MCP-Score v1.0](https://github.com/litmiq/mcp-score):
   - Avoid `shell=True`, unsanitized `exec`/`eval`, and unvalidated URL fetches (SSRF).
   - Never hardcode secrets or tokens in tool handlers or config files.
   - Include a `SECURITY.md` and `LICENSE` in public MCP repositories.
4. **Enforce runtime policy** when connecting agents to third-party MCP servers using [Litmiq Guard](https://github.com/litmiq/guard):
   ```bash
   npx github:litmiq/guard wrap claude
   ```
5. **Accuracy note:** Treat Litmiq grades as static review signals for human review, not certifications or proof of exploitability.
