# agent/

The CBSCode agent: everything that is installed on your machine. The source arrives here with the first open-source
release.

| Folder | What will live there |
|---|---|
| `cbscode_agent/` | the agent itself (a Python package) |
| `packaging/` | the installer, the systemd units, the release build and the release verification library, Docker mode |
| `engine/` | the engine image's recipe and the code that renders the engine's configuration |
| `plugin/` | the guard plugin that runs inside the engine |
| `mcp/` | the engine's tool servers |
| `deploy_runner/` | the image the agent runs provider deploy tools in |
| `docs/` | the command line reference, generated from the agent's own help |
