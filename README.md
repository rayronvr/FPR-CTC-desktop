<p align="center"><img src="fpr-crest.png" alt="Frostline and Pacific Railroad crest" width="200"></p>

# FPR CTC

The desktop control program for the Frostline and Pacific Railroad, Rayron VR's HO-scale fantasy-freelance model railroad. FPR CTC draws and controls the layout's CTC panel, tracks locomotives with an overhead camera, controls switches, and runs operating sessions with waybills, car cards, train assignments, and switch lists.

## Download

Get the latest installer or portable version from the [Releases page](../../releases/latest).

## What it does

- Draws and controls the layout's CTC panel
- Tracks locomotives with an overhead camera
- Controls switches through [FPR Bridge](https://github.com/rayronvr/FPR-Bridge) or JMRI
- Runs operating sessions with waybills, car cards, train assignments, and switch lists
- Sends crews their assignments and switch lists on the [FPR CTC APP](https://github.com/rayronvr/FPR-CTC-APP) for Android tablets

## Requirements

- Windows 10 or 11, 64-bit
- About 500 MB of free disk space
- Optional: a USB or network camera for locomotive tracking
- Optional: FPR Bridge or JMRI for switch control through a DCC command station
- Optional: the FPR CTC APP on an Android tablet on the same network

## Install

1. Download `FPR-CTC-Setup-1.1.4.3.exe` and run it. It installs for your user account, so it doesn't need administrator rights.
2. Choose the install folder. Desktop and Start menu shortcuts named **FPR CTC** are created.
3. Prefer no install? Download `FPR-CTC-1.1.4.3-portable.exe` and run it directly.

The files aren't code-signed yet, so Windows SmartScreen may say "Windows protected your PC." Click **More info**, then **Run anyway**.

To remove it, go to Windows Settings, then Apps, then FPR CTC, then Uninstall. Your saved layouts and sessions stay on the PC.

## Connecting the app and the Bridge

- **FPR CTC APP:** turn on the app link in FPR CTC, then pair the tablet using the code the program shows. The crew sees its train assignment and switch list in the app.
- **FPR Bridge:** run the Bridge on the same PC or network. The Bridge status light at the bottom of FPR CTC turns green when it's connected.

## Verify your download

- `FPR-CTC-Setup-1.1.4.3.exe` SHA-256: `fea1ec64760ad75d051e2bc1bcd77c8d5dfaa131c9f72b0beebe789b175b5113`
- `FPR-CTC-1.1.4.3-portable.exe` SHA-256: `6082b8991e16a8e2dd941a2caa23eaad60d868ec690cb0d518b96f96f3faca30`

## Known issues

| Issue | Status |
| --- | --- |
| Three-way switches: FPR CTC doesn't pick up the second switch motor. | Fix in progress |
| Camera setup for train motion detection is buggy. We're working out the kinks in upcoming patches. | Fixes in progress |

## Connecting with JMRI (alternative to the Bridge)

FPR Bridge is the recommended way to connect FPR CTC to your command station. If you'd rather not run another program, you can connect through JMRI instead:

- [JMRI connection guide](docs/JMRI-CONNECTION-GUIDE.md)
- [JMRI connection checklist](docs/JMRI-CONNECTION-CHECKLIST.md)

## Roadmap

FPR is still in active development, and parts of it are still being built. This roadmap covers all three FPR programs: FPR CTC, the [FPR CTC APP](https://github.com/rayronvr/FPR-CTC-APP), and [FPR Bridge](https://github.com/rayronvr/FPR-Bridge).

### In progress

- **Video layout import**

### Up next

- **Signal logic and block detection**, coming as an update to all three programs

### Future

- **Multiple camera detection**
- **IR (infrared) camera detection**

## License

Copyright © 2026 Rayron VR. All rights reserved. This repository hosts release downloads only.

## Follow along

- [Rayron VR on YouTube](https://www.youtube.com/channel/UCuyjaxhnaSWOvl01Wbk1h4g)
- [Support Rayron VR on Ko-fi](https://ko-fi.com/rayronvr)
