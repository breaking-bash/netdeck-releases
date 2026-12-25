# NetDeck

See and change your PC's network settings in one place, on Windows 10 and 11.

![NetDeck Dashboard](dashboard.png)

*The picture shows made-up devices and figures.*

- Dashboard with live latency and DNS lookup graphs
- DNS presets and automatic or static IP, with the old settings restored if the internet stops working
- Saved profiles, Diagnose, LAN scan, internet speed test, ping, traceroute and port test
- Windows OpenSSH server controls
- Dark, light and system themes

## Download

Get the latest version from [Releases](https://github.com/breaking-bash/netdeck-releases/releases/latest):

- **NetDeck-Setup** installs for your user and adds a Start menu entry.
- **NetDeck-Portable** runs without installing and keeps its data beside the exe.

The files are not code signed, so Windows may show "Windows protected your PC". Choose **More info**, then **Run anyway**. To check a download, compare it with `SHA256SUMS.txt`:

```
Get-FileHash .\NetDeck-Setup-1.0.0.exe -Algorithm SHA256
```

Changing settings needs administrator approval. Only scan networks you own or are allowed to check.

[Privacy policy](PRIVACY.md)
