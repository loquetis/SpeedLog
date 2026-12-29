# Contributing to SpeedLog

Thanks for helping improve SpeedLog. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Report bugs and suggest features

Open a GitHub issue in this repository:

- **Bugs:** use the bug report form. Include the SpeedLog version, OS/platform, steps to reproduce, expected vs actual behavior, and logs or screenshots when you can.
- **Features:** use the feature request form. Describe the problem and the change you want.

Do not open public issues for security problems. See [SECURITY.md](SECURITY.md).

## Development workflow

1. Fork [loquetis/SpeedLog](https://github.com/loquetis/SpeedLog).
2. Create a branch from `main` for your change.
3. Make the change and run the tests below.
4. Open a pull request against `main` and fill in the pull request template.

## Run from source

SpeedLog is a Windows desktop app written in Python 3. It uses only the standard library at runtime.

```text
python launcher.py
```

Useful flags:

- `--no-window` — serve the UI without opening a window
- `--background` — start in the tray with no window
- `--port N` — listen on port `N` (1024–65535)

Environment variables:

- `SPEEDLOG_PORT` — default `8769`
- `SPEEDLOG_DATA` — data directory (default `%APPDATA%\SpeedLog` on Windows)

The UI is served at `http://127.0.0.1:8769/` unless you override the port.

## Tests

From the repository root:

```text
python tests/test_engine.py
python tests/test_should_exit.py
python tests/uitest.py
```

`tests/test_engine.py` uses a local fake Cloudflare server. `tests/uitest.py` needs Playwright and Chrome/Chromium.

## Build

On Windows, with PyInstaller available:

```text
pyinstaller --noconfirm --clean SpeedLog.spec
```

`build.ps1` also builds `dist\SpeedLog.exe` with PyInstaller.

## Coding style

- Keep the app on the Python standard library. Do not add runtime package dependencies.
- The HTTP server binds to `127.0.0.1` only. Keep the Host check, per-launch POST token, and Content-Security-Policy.
- In the web UI, build DOM with text nodes. Do not use `innerHTML`.
- Match the existing compact Python and JavaScript style in nearby files.
