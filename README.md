# Mahoyo Patcher

Patcher for Mahou Tsukai no Yoru (Witch on the Holy Night) that changes measurements from US Customary Units to Metric.
In addition it also, optionally, can change the romanization of some names to Hepburn, revert the name order to the native Japanese one, and reintroduce honorifics.

![Day 01 - 23h07m12s Mahoyo Patcher](https://github.com/user-attachments/assets/af5c79f2-6189-4a7a-90b0-4f081d63ff7f)

![Day 02 - 02h07m21s Greenshot](https://github.com/user-attachments/assets/0129b356-4bb4-4222-b157-a889484478cd)

## Usage

You don't need Python or anything else installed to use the patcher. Just use the prebuilt executable:

1. Download the executable for your platform from the [Releases](https://github.com/agar64/Mahoyo_Patcher/releases) page (`Mahoyo_Patcher-windows.exe` or `Mahoyo_Patcher-linux`).
2. Run it. The game folder is auto-detected for the Steam version; otherwise click **Select game folder** and choose the folder containing `data00200.hfa`.
3. Pick the options you want and click **Patch!**.

A backup of the original archive is saved next to it as `data00200.hfa.bak` the first time you patch. To undo the patch, replace `data00200.hfa` with that backup.

Running from source is only needed if you want to modify the patcher; see [Development](#development).

### Options

| Option             | Effect                                                         | Requires         |
| ------------------ | -------------------------------------------------------------- | ---------------- |
| Metric System      | Converts US Customary units to Metric                          | -                |
| Fix Romanization   | Changes the romanization of some names to Hepburn              | -                |
| Fix Name Order     | Reverts names to the native Japanese order (family name first) | Fix Romanization |
| Restore Honorifics | Reintroduces Japanese honorifics                               | Fix Name Order   |

Translation mistakes and americanisms are always fixed, regardless of the options selected.

## Development

The project uses [uv](https://docs.astral.sh/uv/) and requires Python 3.11 or newer.
It depends on [mahoyo_tools](https://github.com/loicfrance/mahoyo_tools), which is included as a git submodule, so clone with submodules:

```sh
git clone --recurse-submodules https://github.com/agar64/Mahoyo_Patcher.git
cd Mahoyo_Patcher
uv sync
```

If you already cloned without `--recurse-submodules`, run `git submodule update --init`.

### Running

```sh
uv run mahoyo-patcher
# or
uv run python -m mahoyo_patcher
```

On Linux, Qt may need some system libraries to be installed (for example `libxcb-cursor0` and `libxkbcommon-x11-0`).

### Tests, linting and type checking

```sh
uv run pytest
uv run ruff check
uv run ruff format --check
uv run ty check
```

Pre-commit hooks are configured and can be enabled with `uv run pre-commit install`.

### Project layout

| Path                         | Contents                                                                       |
| ---------------------------- | ------------------------------------------------------------------------------ |
| `src/mahoyo_patcher/core`    | Patching pipeline and honorifics logic                                         |
| `src/mahoyo_patcher/data`    | JSON replacement tables (unit conversions, romanizations, name order, ...)     |
| `src/mahoyo_patcher/gui`     | PySide6 window and worker thread                                               |
| `src/mahoyo_patcher/models`  | Replacement, script and HFA archive helpers                                    |
| `src/mahoyo_tools`           | Submodule used to extract and inject game scripts                              |
| `tests`                      | Regression tests for script patching                                           |
| `scripts`, `spec`            | Build and maintenance scripts, PyInstaller spec                                |

Most text changes are made by editing the JSON files in `src/mahoyo_patcher/data`; no Python changes are needed for those.

### Building

```sh
# Standalone executable (output in dist/)
scripts/build_executable.sh      # Linux
scripts\build_executable.bat     # Windows

# Python package
scripts/build_package.sh
```

Pushing a `v*.*.*` tag runs the CI/CD workflow, which tests, builds the Linux and Windows executables, and publishes a GitHub release.
