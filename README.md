# WorldLathe releases

Windows installers for **WorldLathe**, the worldbuilding and story-planning app (formerly Loreloom).
Website: [worldlathe.com](https://worldlathe.com)

- **Latest installer:** [WorldLathe-Setup-Latest.exe](https://github.com/worldlathe/worldlathe-releases/releases/latest/download/WorldLathe-Setup-Latest.exe)
- **All releases:** [Releases](https://github.com/worldlathe/worldlathe-releases/releases)
- **Report a problem:** [Issues](https://github.com/worldlathe/worldlathe-releases/issues)

This repository holds releases only, not source code. Installed copies of WorldLathe check it for updates.

## If Windows warns you or blocks the installer

Up to now, WorldLathe has been signed with its own certificate, not one Windows already recognises.
Windows may react in one of two ways.

**SmartScreen** shows a blue "Windows protected your PC" box, with the publisher listed as
"Unknown publisher". Choose **More info**, then **Run anyway**.

**Smart App Control** blocks the installer outright, with no Run anyway option. It is switched on
for many new Windows 11 PCs. Until WorldLathe moves to a certificate Microsoft recognises, which is
planned before 1.0, the only way to install is to turn Smart App Control off: Windows Security →
App & browser control → Smart App Control settings. Read Microsoft's note on that page before you
decide.

## Check a download

Each release includes `SHA256SUMS.txt`. To check an installer you downloaded, run this in PowerShell
and compare the result with the line for that file:

```powershell
Get-FileHash .\WorldLathe-Setup-Latest.exe -Algorithm SHA256
```

Use the name of the file you downloaded, for example `WorldLathe.Setup.<version>.exe`.

The in-app updater does this check, and checks the signature, before it runs a new installer.
