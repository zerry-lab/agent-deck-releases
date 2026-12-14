# Agent Deck

[Download the latest release](https://github.com/zerry-lab/agent-deck-releases/releases/latest) for macOS on Apple Silicon or Windows x64. This public repository distributes release packages. The source repository is private.

The macOS dashboard manages Claude Code and Codex logins, switches between saved accounts and displays usage and credit balances. The Windows helper keeps one Codex login in sync for the native CLI and desktop app.

Both require a self-hosted `ad-server` URL and profile token. Use the same profile on trusted machines to share a vault. A profile token grants access to that entire vault. Keep it out of chats, issue reports and version control.

## Windows x64

1. Download the ZIP ending in `_windows_x64.zip` and extract it into a permanent folder. Task Scheduler runs `ad-codex.exe` from there.
2. Put the enabled Agent Deck connection file for your profile at `%USERPROFILE%\.agent-deck\remote.json`. Close the Codex CLI and desktop app before initial setup.
3. In the extracted folder, run the following in PowerShell. Replace `work` with your Codex alias.

```powershell
.\setup.ps1 -Alias work
```

If you previously copied this same login to Windows, back up your local authentication file privately and use `.\setup.ps1 -Alias work -AdoptExisting` instead. This removes the refresh token from the Windows copy. The helper checks for a newer session once a minute. It leaves token rotation to the existing Mac or server.

This requires file-based storage and a shared Codex home. WSL uses a separate home by default. To stop syncing, run `.\setup.ps1 -Uninstall`. This removes the scheduled task and leaves your Codex files in place.

## macOS

Apple Silicon, macOS Sonoma or later.

```bash
brew tap zerry-lab/tap
brew install --cask agent-deck
```

If macOS Gatekeeper blocks the first launch (the app is ad-hoc signed, not Developer ID notarized), drop the quarantine attribute:

```bash
xattr -dr com.apple.quarantine "/Applications/Agent Deck.app"
```

or reinstall bypassing quarantine:

```bash
HOMEBREW_CASK_OPTS=--no-quarantine brew reinstall --cask agent-deck
```

Open **Settings → Remote server**, enter the server URL and profile token, then select **Test** and **Connect Remote Server**. For Codex, open the capture dialog and wait until it prompts you to run `codex login`. If protection fails, close the dialog and retry.

The server stores captured logins. The Mac stores connection settings in `~/.agent-deck/remote.json`. Switching changes the Claude Code Keychain item or the Codex file under `CODEX_HOME` (by default `~/.codex/auth.json`). Restart an existing Codex session when switching accounts.

## macOS CLI

Select **Settings → CLI → Install CLI to PATH** to use the bundled `ad` command.

```bash
ad list
ad current
ad capture work --provider codex --login
ad switch work --provider codex
ad usage work --provider codex
ad health
```

## Uninstall on macOS

`brew uninstall --cask agent-deck` removes the app and CLI link. The local configuration in `~/.agent-deck/` is preserved. Add `--zap` only if you also intend to remove the local data. Neither command deletes the remote vault.

## Issues / requests

File issues at https://github.com/zerry-lab/agent-deck/issues (issues are mirrored from the private source repo).
