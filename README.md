# Horizon Offline Patch

Unofficial Linux patcher for account-free offline play with the official Horizon launcher. It exposes the launcher's existing developer offline mode without modifying the official binary.

> This project is not affiliated with Horizon, Mojang Studios, or Microsoft. You must own Minecraft: Java Edition. Online-mode servers still require a Microsoft account that owns the game.

## Requirements

- Linux x86-64.
- Bash 4 or newer, Python 3.10 or newer.
- The official Horizon launcher. The script downloads it if none is found.
- Minecraft: Java Edition 26.3 installed and played once from PrismLauncher, the official launcher, or another supported launcher.
- A graphical session for the game and the optional test launch.

A Microsoft account is not required for offline single-player, LAN, or offline-mode servers.

## Install

```bash
git clone https://github.com/moka3874/Horizon-Offline-Patcher.git
cd Horizon-Offline-Patcher
chmod +x horizon-official-offline-patch.sh
./horizon-official-offline-patch.sh
```

The first run opens an interactive version menu. Select a build; the script installs and prepares it if needed, creates the offline alias, and can test-launch it with your installed mods.

Launch the game later from the **Horizon (offline, vanilla)** menu entry, or with:

```bash
horizon-offline
```

## Usage

```bash
# Interactive menu
./horizon-official-offline-patch.sh

# Non-interactive: install the newest build and patch it
./horizon-official-offline-patch.sh --install-tag latest

# Use an installed build without the menu
./horizon-official-offline-patch.sh --version nightly-YYYY-MM-DD-xxxxxxx --no-menu

# Prepare Minecraft resources from the official launcher
./horizon-official-offline-patch.sh --prepare --minecraft ~/.minecraft

# Test one build with the current mods
./horizon-official-offline-patch.sh --test-version nightly-YYYY-MM-DD-xxxxxxx

# Set the offline player name
horizon-offline-name YourName

# Remove Horizon launchers and data
./horizon-official-offline-patch.sh --uninstall
```

In the menu:

| Key | Action |
| --- | --- |
| Up / Down | Move the selection. |
| Enter | Use the selected version. |
| `t` | Test versions with the installed mods. |
| `r` | Refresh versions, mods, and updates. |
| `q` | Quit. |

Compatibility labels:

- `OK (tested)`: a real test launch loaded all installed mods.
- `OK (declared)`: all installed mods declare this exact build.
- `UNTESTED`: no known incompatibility, but no test launch yet.
- `FAIL`: a test launch or a native mod's exact-build pin has refused the build.

Advanced options: `--launcher`, `--data`, `--install-dir`, `--no-desktop-entry`, `--verify`, `--no-verify`, `--switch`, `--name`. Run `./horizon-official-offline-patch.sh --help` for details.

## Minecraft files

The script does not download Minecraft. It calls the official launcher's `prepare` step, which reads your local Minecraft 26.3 installation and verifies it against `research-lock.json`.

By default, it uses:

```text
~/.local/share/PrismLauncher
```

If your Minecraft is elsewhere:

```bash
./horizon-official-offline-patch.sh --minecraft ~/.minecraft
```

Prepared resources are written to:

```text
~/.local/share/horizon-launcher/versions/<tag>/.local/horizon-client/26.3/
```

If the local installation is not found, install and play Minecraft 26.3 once from a supported launcher, or use the official Horizon launcher's `prepare --download` with a Microsoft account that owns the game.

## How it works

The patcher creates a local version named `developer-offline` from an installed official build. The alias uses hardlinks when possible, so the game files are not duplicated.

A small wrapper removes the launcher's `--developer-single-player` restriction and injects the offline player name. This enables single-player, LAN, and offline-mode servers.

The script also sets the launcher instance and selected version to the offline entry, and installs an instance-level game wrapper so native builds (`native-*`) are covered as well.

The full Horizon revision is read from official metadata, release notes, or the launcher's SDK cache. It is never invented, because native mods compare it against their exact-build pin.

The official launcher binary is never edited.

## Troubleshooting

**The launcher shows "Sign in to play"**

Close the launcher completely, run the patcher again, then restart the launcher.

**"Offline developer session: single-player only"**

Close the game and launcher, then relaunch through **Horizon (offline, vanilla)** or `horizon-offline`. If the instance uses a `native-*` build, repair the wrapper without replacing the build:

```bash
./horizon-official-offline-patch.sh --no-menu
```

The startup line `Offline developer session: single-player only; no account features.` can still appear as information. What matters is whether joining a LAN or offline server is refused.

**Prepare failed**

Pass the correct Minecraft folder with `--minecraft`, or install and play Minecraft 26.3 once.

**No installed version**

Install one through the menu or with:

```bash
./horizon-official-offline-patch.sh --install-tag latest
```

**A mod is refused**

The mod was built for another Horizon revision or mod API. Rebuild native mods, update the mod, or choose a build that passes the menu's `t` test.

Logs:

```text
~/.local/share/horizon-launcher/game/logs/latest.log
~/.local/share/horizon-launcher/offline-probe.log
```

## Uninstall

```bash
./horizon-official-offline-patch.sh --uninstall
```

> Warning: this removes Horizon launcher data, installed builds, prepared resources, worlds, saves, options, mods, settings, helper commands, menu entries, caches, and stored Horizon credentials.

Back up worlds and mods first.

## Limitations

- Linux x86-64 only.
- Online-mode servers still require a Microsoft account that owns Minecraft.
- The project does not distribute Minecraft files, Horizon binaries, mods, or account data.
- A test launch checks that mods load; it is not a full gameplay test.
- Native mods require the exact Horizon build. WASM and content mods may need a rebuild or update after a game update.
- Launcher updates can change behavior; re-run the patcher if offline play stops working.

## License

No license file is included yet. Add a `LICENSE` file before publishing or redistributing the project.
