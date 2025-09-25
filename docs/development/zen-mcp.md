# Zen MCP Integration

This project vendors the [BeehiveInnovations/zen-mcp-server](https://github.com/BeehiveInnovations/zen-mcp-server) MCP so the `/mcp` command inside Codex CLI can launch Zen.

## One-time setup

1. Create the virtual environment (only needed once):
   ```powershell
   cd zen-mcp-server
   python -m venv .zen_venv
   .\\.zen_venv\\Scripts\\pip.exe install -r requirements.txt
   ```
2. Copy `.env.example` to `.env` and fill in at least one provider key (Gemini, OpenAI, OpenRouter, etc.).
   ```powershell
   Copy-Item .env.example .env
   # edit .env to add real API keys
   ```

## Running the server manually

Use the wrapper that resolves the venv and launches `server.py` over stdio:
```powershell
.\\zen-mcp-server\\zen-mcp-server.cmd
```
The command blocks while the server is running. Stop it with `Ctrl+C`.

## Codex CLI integration

- `.mcp.json` at the repository root registers a `zen` server that points to the wrapper above.
- When you run `/mcp` inside Codex CLI, the CLI spawns `zen-mcp-server.cmd` and communicates over stdio.
- Update `DISABLED_TOOLS` in `.mcp.json` or the API keys inside `zen-mcp-server/.env` to customize behaviour.

## Troubleshooting

- If the CLI reports that the command cannot be executed, ensure `zen-mcp-server/.zen_venv/` exists and `zen-mcp-server.cmd` is executable.
- Missing API keys cause the server to start but most tools will refuse to run; check the terminal logs for the exact provider error.
- Regenerate the venv if dependencies drift:
  ```powershell
  Remove-Item -Recurse -Force zen-mcp-server\\.zen_venv
  python -m venv zen-mcp-server\\.zen_venv
  .\\zen-mcp-server\\.zen_venv\\Scripts\\pip.exe install -r zen-mcp-server\\requirements.txt
  ```
