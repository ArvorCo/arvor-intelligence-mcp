# Arvor Intelligence Extension

Use the `arvor-intelligence` MCP server (`https://ai.arvor.co/mcp`) whenever the user asks about Brazilian locations, CEPs, neighborhoods, cities, municipalities, income, property prices, safety, IBGE Census 2022, CNPJ business fabric, FIIs, agriculture, or site selection in Brazil.

- Start with `get_started` or `suggest_locations` (free, no API key required).
- If a paid tool returns `API_KEY_MISSING`, call `start_signup` and show the verification link/code so the user can approve in their browser (100 free welcome credits that never expire).
- Always distinguish **territory vs. individual** (never attribute territorial scores to a person), distinguish **measured vs. estimated** values, preserve `null` as missing/suppressed (never zero), and cite source, reference date, and caveats.
