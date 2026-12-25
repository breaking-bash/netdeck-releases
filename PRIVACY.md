# NetDeck Privacy Policy

Last updated: 25 December 2026
Publisher: nsivasamy

NetDeck is a Windows app for viewing and changing this PC's network settings. It has no accounts, no advertising and no usage tracking, and the publisher does not receive your data.

## What stays on your computer

The app keeps these in a settings file on your computer:

- your saved network profiles and the last change, so it can be undone
- names you give to devices, and the hardware (MAC) addresses of devices found by a scan
- the result counts of the last scan
- the amount of data this PC sent and received today
- your last five speed test results
- your theme choice

The file is not encrypted. Profiles you export are ordinary files that you choose where to save.

## What is sent, and where

Using the network is what the app does. It contacts the following.

- **While the window is on screen.** Every five seconds it pings your router and 1.1.1.1 (Cloudflare), and asks your configured DNS server for the address of www.microsoft.com. It stops when the window is minimised or closed to the tray.
- **DNS and IP screen.** It asks your router, Cloudflare (1.1.1.1), Google (8.8.8.8) and Quad9 (9.9.9.9) for the address of www.microsoft.com, to show how fast each answers.
- **Applying settings.** Before and after a change it looks up www.microsoft.com and connects to it, so it can put the old settings back if the internet stops working.
- **Diagnose.** It looks up the name you type, using your DNS server and Cloudflare's, and checks that your router and 1.1.1.1 can be reached.
- **LAN scan (when you press Scan).** It contacts devices on your local network: it pings them, checks whether ports 22 and 80 are open, asks for their names, and reads the title of their web page. The results stay on your computer.
- **Speed test (when you press Start test).** It downloads and uploads test data with Cloudflare's speed test servers at speed.cloudflare.com. Cloudflare sees your public IP address. The test data contains nothing from your computer. See <https://www.cloudflare.com/privacypolicy/>.
- **Tools.** Ping, Traceroute and Port test contact the address you type.
- **SSH server.** If you choose to install it, Windows downloads it from Windows Update.
- **Links.** The router page and device web pages open in your web browser.

Those services see your IP address, as with any connection.

## Administrator approval

Changing network or SSH server settings asks for Windows administrator approval each time.

## Keeping and deleting your data

Data stays until you delete it. You can delete profiles in the app and clear a device name by saving an empty one. Uninstalling the Microsoft Store version removes its settings file.

## Changes

Changes to this policy are published on this page with a new date.

## Contact

spikynavin@gmail.com
