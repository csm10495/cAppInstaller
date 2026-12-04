# cAppInstaller
A simple GUI to install some apps (and configurations) on a new system.

Can build gui.py as a Pyinstaller exe with:
```
pyinstaller cappinstaller/__main__.py --onefile --uac-admin --noconsole -n gui
```

Builds run via GitHub Actions. Each push to `master` bumps the patch version (based on the latest release) and publishes `gui.exe` as a new GitHub release.
