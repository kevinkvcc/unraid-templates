<p align="center">
  <img src="icons/piawg.png" alt="PiAWG Icon" width="112" height="112" />
</p>

<h1 align="center">Unraid Community Applications Templates (<code>kevinkvcc</code>)</h1>

<p align="center">
  Official Unraid Docker templates maintained by <a href="https://github.com/kevinkvcc">kevinkvcc</a>.
</p>

---

## Templates

- **PiAWG** (`templates/piawg.xml`): Zero-config AmneziaWG VPN server in Docker with DPI obfuscation, a PiVPN-style CLI (`piawg`), QR codes, and UniFi Travel Router compatibility.
  - Project: https://github.com/kevinkvcc/piawg
  - Image: `ghcr.io/kevinkvcc/piawg:latest`
  - Network Modes: **Bridge** (recommended), **Host**, or **Custom** (`ipvlan` / `macvlan`)

## License

[MIT License](LICENSE)
