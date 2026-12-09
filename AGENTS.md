# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md



## Repository-specific

### Purpose

This formula installs Claude Code on RedHat-family Linux and on Windows, and writes its managed-settings files. The `claude-code-tui` state includes `claude-code-tui.package` and `claude-code-tui.config`. `claude-code-tui.clean`, `claude-code-tui.package.clean`, and `claude-code-tui.config.clean` undo them. Each state picks the Linux or Windows implementation (`lin_*.sls` or `win_*.sls`) from `grains.kernel`. The `install_method` key selects `script`, `npm`, or `rpm`. The default is `script`. Windows supports only `script` and `npm`. The `install_script`, `pkg`, `repo`, and `path` keys hold the settings for each method. Each entry under `config` (except `root_dir`) becomes a file below `config:root_dir` (`/etc/claude-code` on Linux, `C:\ProgramData\claude-code` on Windows). CI tests Linux on AlmaLinux 8 and 9, and Windows on `windows-2022` and `windows-2025`.

### Formula-specific files

- `claude-code-tui/files/install_claude_helper.ps1`: the Windows `script` install stages this helper to `C:\Windows\Temp` and runs it. It runs the downloaded installer, then copies the result from the SYSTEM profile to `path:global_share`.
- `claude-code-tui/parameters/`: only `defaults.yaml`, `os_family/RedHat.yaml`, and `os_family/Windows.yaml` exist. The install script, paths, packages, and repo values are in the two `os_family` files.
- `claude-code-tui/_mapdata/`: the template-formula state that dumps `mapdata` to a YAML file for debugging. No other state includes it.
- `tests/pillar/claude-code-tui/main.sls`: the only test pillar. It is a Jinja file that sets `lookup:install_method` to `rpm` on RedHat-family minions and to `npm` on Windows. Both CI jobs use this directory, so CI never renders the `script` method.
