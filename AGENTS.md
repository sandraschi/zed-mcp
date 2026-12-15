# AGENTS.md

## zed-mcp — Zed Editor Bridge

A FastMCP server for managing Zed editor settings, themes, extensions, recent projects, and external agents.

### Quick Start
```bash
uv run python -m zed_mcp
```

### Tools
- `zed_get_settings`, `zed_set_setting` — settings management
- `zed_get_theme`, `zed_set_theme`, `zed_list_themes` — theme control
- `zed_list_extensions`, `zed_install_extension`, `zed_uninstall_extension` — extensions
- `zed_open_file`, `zed_get_recent_projects` — project navigation
- `zed_version`, `zed_list_agents`, `zed_help` — info & diagnostics

### Configuration
- Config dir: `%APPDATA%\Zed` (override: `ZED_CONFIG_DIR`)
- CLI required for install/open operations


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
