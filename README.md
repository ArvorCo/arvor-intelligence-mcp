# Arvor Intelligence — MCP Server, Plugins & Agent Skills

<p align="center">
  <img src="assets/icon.png" alt="Arvor Intelligence" width="96" height="96" />
</p>

**Territorial & Location Intelligence for all 5,570 municipalities, census tracts, and 8-digit CEPs in Brazil.**
Income estimates, IBGE Census 2022, education, demographics, safety, real estate prices (m²), CNPJ business fabric, FIIs, agriculture, climate, and the **Arvor Territorial Index (0–1000)** — every number backed by source, reference date, method (`measured` vs `estimated`), and caveats.

- **Remote MCP Endpoint (Streamable HTTP):** `https://ai.arvor.co/mcp`
- **Official MCP Registry ID:** `co.arvor/intelligence`
- **OpenAPI 3.1 Spec:** `https://ai.arvor.co/openapi.json`
- **LLMs Discovery (`llms.txt`):** `https://ai.arvor.co/llms.txt`
- **Website & Developer Console:** `https://intelligence.arvor.co/developers`
- **Free to start:** **6 tools work with zero API key** (`get_started`, `get_pricing`, `start_signup`, `check_signup`, `list_playbooks`, `suggest_locations`), and new accounts start with **100 welcome credits that never expire**.

---

## Quick Install

### Cursor (One-Click)
[Install Arvor Intelligence in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=arvor-intelligence&config=eyJ1cmwiOiJodHRwczovL2FpLmFydm9yLmNvL21jcCJ9)

Or add to `.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "arvor-intelligence": {
      "url": "https://ai.arvor.co/mcp"
    }
  }
}
```

### VS Code / GitHub Copilot (One-Click)
[Install Arvor Intelligence in VS Code](vscode:mcp/install?%7B%22name%22%3A%22arvor-intelligence%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//ai.arvor.co/mcp%22%7D)

Or search **`co.arvor/intelligence`** directly in the VS Code MCP Gallery.

### Anthropic Claude Code (Plugin Marketplace)
```bash
/plugin marketplace add ArvorCo/arvor-intelligence-mcp
/plugin install arvor-intelligence@arvor
```

### Anthropic Claude Desktop / Claude.ai (Custom Connector)
1. Open **Settings → Connectors → Add custom connector**.
2. Name: `Arvor Intelligence`
3. Remote MCP server URL: `https://ai.arvor.co/mcp`

### OpenAI ChatGPT (Custom MCP Connector / Apps)
1. Open **Settings → Apps & Connectors → Add custom MCP server**.
2. URL: `https://ai.arvor.co/mcp`
3. No key is required to scan tools and run discovery; agents can guide users through `start_signup` or use a Bearer API key from `https://intelligence.arvor.co/console/api-keys`.

### OpenAI Codex CLI
Add to `~/.codex/config.toml`:
```toml
[mcp_servers.arvor_intelligence]
url = "https://ai.arvor.co/mcp"
```

### Google Gemini CLI (Extension)
```bash
gemini extensions install https://github.com/ArvorCo/arvor-intelligence-mcp
```

### OpenClaw / ClawHub (Agent Skills)
```bash
clawhub install arvor-intelligence
clawhub install arvor-intelligence-conta
```

---

## Authentication & Pay-Per-Use Credits

- **Zero-friction agent onboarding:** Call `start_signup` (no key needed) → show the user the verification link (`https://intelligence.arvor.co/console/conectar/...`) → poll `check_signup` → receive a scoped Bearer API key once approved.
- **100 free welcome credits** on every new account; purchased credits **never expire**.
- **In-agent top-up:** When credits run low (`402 INSUFFICIENT_CREDITS`), call `create_credit_checkout` to generate an official Stripe checkout link for the user.

---

## Methodological & LGPD Commitments

- **Territory, never individuals:** Indicators describe census tracts, CEPs, neighborhoods, or municipalities — never personal profiles.
- **Not a credit bureau:** The Arvor Index provides territorial context and never replaces regulated credit bureaus (Serasa/SPC).
- **Measured vs. Estimated:** Always preserve `method`, `source`, `reference_date`, `caveats`, and `null` (never coerce missing or suppressed data to zero).

---

## License

The plugin manifests and Agent Skills in this repository are licensed under the [MIT License](LICENSE). Use of the hosted Arvor Intelligence API & MCP service is governed by the [Terms of Use](https://intelligence.arvor.co/termos) and [Privacy Policy](https://intelligence.arvor.co/privacidade).
