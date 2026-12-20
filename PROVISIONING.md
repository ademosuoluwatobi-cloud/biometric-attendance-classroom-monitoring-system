# Device provisioning

Build the web filesystem from the four HTML files in [data](data/). Create local files as needed at the paths used in [the firmware](BiometricAttendanceSystem.ino). Use a single .txt extension. Double extensions will not match the SPIFFS lookups.

| File names | Purpose |
|---|---|
| ssid.txt, pass.txt | Local Wi-Fi configuration |
| wwwid.txt, wwwpass.txt | Dashboard login |
| ip.txt, gateway.txt, dhcpcheck.txt | Local network configuration |
| dispname.txt, mdns.txt | Device display and local name |

Do not rely on fallback logins. Keep this prototype on an isolated test network. Use synthetic test identities and avoid committing any device dump. Rotate any real credentials previously included in a public commit. Removing a file from the current tree does not remove Git history.
