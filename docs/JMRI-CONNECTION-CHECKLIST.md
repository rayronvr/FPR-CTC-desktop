# FPR CTC: JMRI Connection Checklist

For FPR CTC 1.0.1. The FPR CTC Bridge is the recommended connection. Use this checklist only if you choose JMRI as the alternative.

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

---

© 2026 Rayron VR. All rights reserved.
