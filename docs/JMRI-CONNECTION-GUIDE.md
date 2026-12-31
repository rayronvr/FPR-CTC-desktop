# Connecting JMRI to FPR CTC

This guide is for FPR CTC 1.0.1, the Windows desktop program for the Frostline and Pacific Railroad, running an HO scale layout.

> **Recommended: use the FPR CTC Bridge.** The FPR CTC Bridge is the preferred way to connect FPR CTC to your layout. JMRI is an optional alternative for members who would rather not run another program. This guide covers setting up JMRI as that alternative, so FPR CTC can read and control the layout directly through JMRI.

## How the direct connection works

FPR CTC connects straight to JMRI's web server using JMRI's JSON service over a WebSocket (`ws://host:12080/json/`). The Bridge is not involved in this path. JMRI is the default reader in FPR CTC, so a fresh install already uses it.

When the connection opens, FPR CTC asks JMRI for its list of switches, sensors, blocks and the roster, plus track power, and then follows changes as they happen. Switch commands are sent to JMRI, and the Switch Table changes only when JMRI reports the new position back.

### What works with JMRI alone

- Reading switch positions from JMRI. The Switch Table shows **MAIN LINE**, **THROWN**, **UNKNOWN** or **INCONSISTENT**, and its heading reads **Live from JMRI**.
- Controlling switches: the toggle button in the Switch Table, double-clicking a switch on the canvas, **Throw all to MAIN LINE**, and the **Switch control startup** choice.
- Block occupancy from JMRI blocks or occupancy sensors, shown in the **Blocks** section and as loco markers on the canvas.
- The JMRI roster.
- Live throttle speed and direction badges in the camera window, if JMRI's LocoNet over TCP server is running (see [Optional: LocoNet over TCP](#optional-loconet-over-tcp)).

### What needs the FPR CTC Bridge

- Signals: the **Signals** count and signal aspects come from the Bridge.
- Signal logic (upcoming in 1.1.x).
- The **Track power** indicator.
- The **Active Throttles** view.
- Driving trains from the FPR CTC APP on a phone or tablet. Throttle commands from the app are sent through the Bridge, and without it the app is told "FPR CTC Bridge is not connected."

## Prerequisites

- FPR CTC 1.0.1 on Windows 10 or Windows 11.
- JMRI installed and connected to your command station. For example, a Digitrax DCS52 on LocoNet over USB.
- The JMRI web server running in JMRI.
- No JMRI version is required by the program. One note: the program asks JMRI for its throttle list, and JMRI 5.x answers that throttles cannot be listed, so that particular report stays quiet on JMRI 5.x. This does not affect switch control.

## 1. Set up the switches in JMRI

1. Start JMRI with your usual profile and check that its connection to the command station is up.
2. In JMRI, open the **Turnouts** table. Each switch FPR CTC should control must be listed there, with its system name, such as LT12 for a LocoNet switch.
3. If a switch is missing, add it in JMRI first. FPR CTC never creates switches in JMRI.

## 2. Make sure the JMRI web server is running

1. On the PC running JMRI, open a browser and go to `http://localhost:12080/json/hello`. If you changed the web server port in JMRI, use that port instead. A short JSON reply means the web server is running.
2. If the page does not load, start the web server in JMRI: open Preferences > Start Up and add the action **Start JMRI web server**, or turn the web server on in Preferences > Web Server. Then restart JMRI.
3. To have the web server start every time JMRI starts, keep **Start JMRI web server** in Preferences > Start Up.
4. The web server port is set in JMRI under Preferences > Web Server. JMRI's default is 12080.

## 3. Same PC or another PC on the network

- **JMRI on the same PC as FPR CTC:** use host `localhost` and port 12080. If Windows Firewall asks about FPR CTC, only the same PC is involved.
- **JMRI on another PC on your local network:** use that PC's IP address as the host, with the same port. The firewall on the JMRI PC must allow incoming connections to the JMRI web server port. Both PCs must be on the same network.

## 4. Choose JMRI in FPR CTC

1. Open **Tools > Settings: Reader (JMRI / CTC Reader)...**.
2. Select **JMRI (Default)**. Its description reads "Connect over JMRI JSON WebSocket (host & port)."
3. You can also enter **JMRI Host** and **JMRI Port** here.
4. Click **Apply Reader**.

## 5. Enter the JMRI host and port

1. Open **Tools > JMRI connection...**.
2. **Host**: `localhost` if JMRI runs on the same PC, or the IP address of the JMRI PC.
3. **Web server port**: 12080 unless you changed it in JMRI.
4. **LocoNet switch prefix**: LT by default. This prefix is only used by the demo layout. Your own switches do not get a system ID automatically.
5. **Connect automatically at startup**: leave this checked so FPR CTC connects when it starts.
6. Click **Save and connect**.

These settings are saved on this PC and used again at the next start. **Tools > Connect to JMRI** and **Tools > Disconnect from JMRI** start and stop the connection by hand.

If an entry is not valid, the dialog shows one of these messages:
- "Enter the JMRI host (localhost if JMRI runs on this PC)."
- "The web server port must be a number from 1 to 65535 (JMRI default 12080)."

## 6. Check the connection status

The connection status is at the bottom left of the window. By default it hides the host and port, which is handy for streams and recordings. Double-click it to show the host, port, JMRI version and address, and double-click again to hide them.

| Status shown | Dot | Meaning |
|---|---|---|
| **JMRI: Connected** | Green | Connected to JMRI. |
| **JMRI: Connecting...** | Amber | Opening the connection. |
| **JMRI not running, retrying in Ns** | Red | JMRI did not answer. FPR CTC keeps trying: after 1, 2, 4 and 8 seconds, then every 15 seconds. |
| **JMRI: Disconnected** | Red | Not connected, for example after **Tools > Disconnect from JMRI**. |

With details shown, the same states read "JMRI connected (host:port)", "Connecting to JMRI (host:port)...", "JMRI not running, retrying in Ns" and "Not connected to JMRI".

You can start JMRI after FPR CTC, or restart JMRI during a session. FPR CTC reconnects by itself and reloads the switch list. While JMRI is not connected, the Switch Table heading reads **Offline (simulated)**.

## 7. Match switches to JMRI LT names

The switch number in FPR CTC and the JMRI system ID are separate. A new switch gets the next free number, but its system ID starts blank. You type the JMRI system name yourself:

1. In the Switch Table, click the **SYSTEM** box for the switch.
2. Type the JMRI system name, for example LT12, and press Enter. The entry is saved in capitals.
3. You can also type the system ID into the switch's label on the canvas, or use the **System ID** box in Properties.

While JMRI is connected, a switch with a blank system ID shows **Unassigned**, and its toggle button is disabled. If you give two switches the same system ID, the program warns: "System ID LT12 is also used by switch 5. Two switches on one address throw together."

Switches that JMRI knows but that are not on your layout also appear as extra rows in the Switch Table.

To reload the list from JMRI, use **Refresh from JMRI** in the switches panel, or **Layout > Refresh switches from JMRI**.

## Optional: LocoNet over TCP

When FPR CTC connects to JMRI, it also tries to listen to JMRI's LocoNet over TCP server on the same host, port 1234. This is read-only: the program never sends anything on this connection. It adds live throttle speed and direction badges for locomotives in the camera window. If this server is not running, switch control is not affected. There is no setting for this port in the program.

## Troubleshooting

| What you see | What to check |
|---|---|
| **JMRI not running, retrying in Ns** | JMRI is not open, the web server is not running, or the host or port is wrong. Check `http://localhost:12080/json/hello` on the JMRI PC. For JMRI on another PC, check the IP address and that PC's firewall. |
| "Could not start the JMRI connection: ..." | The connection could not be started. Check the host and port under **Tools > JMRI connection...**. |
| "Not connected to JMRI." when refreshing | Connect to JMRI first. |
| "Not connected to JMRI, switch not changed." | The connection dropped while you toggled a switch. Wait for **JMRI: Connected** and try again. |
| "JMRI has no switch named LT12. Check the switch prefix under Tools > JMRI connection." | The system ID does not match any switch in JMRI's **Turnouts** table. Check the spelling, or add the switch in JMRI. |
| "Switch 4 is Unassigned: type its system ID (e.g. LT200) in the Switch Table or Properties before throwing it from JMRI." | The switch has no system ID yet. |
| "Skipped 1 Unassigned switch (4): type a system ID first." | Same cause, during **Throw all to MAIN LINE** or a multi-switch action. |
| "Skipped 1 switch JMRI does not know (LT12)." | The system ID is not in JMRI's **Turnouts** table. |
| "JMRI did not confirm the change to switch LT12" | JMRI did not report the new position within 4 seconds. Check the command station connection and the switch motor. |
| "JMRI: " followed by a message and a code | JMRI reported an error. The message comes from JMRI. |
| A block shows **Not in JMRI** | The block's JMRI block or sensor name does not match a block or sensor in JMRI. |

## Connection checklist

1. [ ] Decide on the connection. The FPR CTC Bridge is recommended. Use JMRI only if you prefer not to run the Bridge.
2. [ ] Start JMRI with the profile you use for the layout, and make sure JMRI is connected to the command station.
3. [ ] In JMRI, open the **Turnouts** table and check that every switch you want to control is listed, with its LT system name (for example LT12). Add any missing switch in JMRI first.
4. [ ] Make sure the JMRI web server is running. In a browser on the JMRI PC, open `http://localhost:12080/json/hello` (use your own port if you changed it). A short JSON reply means it is running.
5. [ ] Optional: in JMRI, add **Start JMRI web server** under Preferences > Start Up, so the web server starts every time JMRI starts.
6. [ ] If JMRI runs on another PC on the network, write down that PC's IP address, and allow the JMRI web server port through that PC's firewall.
7. [ ] In FPR CTC, open **Tools > Settings: Reader (JMRI / CTC Reader)...**, choose **JMRI (Default)**, and click **Apply Reader**.
8. [ ] Open **Tools > JMRI connection...**. Enter the host (`localhost` if JMRI is on the same PC, or the JMRI PC's IP address) and the **Web server port** (12080 unless you changed it). Leave **Connect automatically at startup** checked, then click **Save and connect**.
9. [ ] Look at the status at the bottom left. It should read **JMRI: Connected** (green dot). Double-click it to see the host, port and JMRI version.
10. [ ] In the Switch Table, type each switch's JMRI system name (for example LT12) into its **SYSTEM** box and press Enter. A switch with no system ID shows **Unassigned**.
11. [ ] Toggle one switch from the Switch Table or by double-clicking it on the canvas. The row should change only after JMRI reports the new position.
12. [ ] Optional: for block occupancy, link each block in the **Blocks** section to its JMRI block or occupancy sensor name.

## Coming in 1.1.x (upcoming)

Signal heads, using JMRI signal head (LH) names, are planned for 1.1.1 and are not part of 1.0.1. Signal logic runs in the FPR CTC Bridge.

---

© 2026 Rayron VR. All rights reserved.
