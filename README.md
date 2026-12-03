# runnuo/role-operator

Standalone [Nuo Role Plugin](https://github.com/runnuo/nuo-server) for workspace-free system administration, infrastructure maintenance, and remote operations.

## Capabilities

- **Workspace posture**: Unbound (`workspace_bound = false`) — shares one cross-directory bench regardless of your working directory.
- **Built-in tools**: `execute_command`, `read`, `edit_text`, `write_file`, `find_files`, `search_text`, `read_url`, `search_web`, `spawn_agent`.
- **MCP**: `admit_mcp = ["*"]`.
- **Admission**: Requests unconfined host access (`permissions.confined = false`), so Nuo fails closed until you run `/role approve operator` against the plugin's SHA-256 content digest.

## Install

```bash
./install.sh
```

Installs `role.toml` and `prompt.md` into `${XDG_CONFIG_HOME:-$HOME/.config}/nuo/roles/operator/`.

## Usage

```bash
nuo --role operator
```

Inside Nuo, approve the plugin's digest once:

```text
/role approve operator
/role operator
```
