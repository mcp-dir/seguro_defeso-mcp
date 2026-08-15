# Seguro Defeso

### Seguro Defeso for Claude, ChatGPT and AI agents

Checks receipt of the closed-season fishing insurance by a beneficiary from the CPF and NIS. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `Seguro Defeso`, URL `https://api.mcp.ai/p_seguro_defeso`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=seguro_defeso&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9zZWd1cm9fZGVmZXNvIn0=)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=seguro_defeso&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_seguro_defeso%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_seguro_defeso
```

---

## 1 tool

| Tool | Description |
|---|---|
| `seguro_defeso_consultar` | Verifica o recebimento do Seguro Defeso por um beneficiário a partir do CPF e do NIS. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_seguro_defeso` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
