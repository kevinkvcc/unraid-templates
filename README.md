<p align="center">
  <img src="icons/piawg.png" alt="PiAWG Icon" width="112" height="112" />
</p>

<h1 align="center">Unraid Community Applications Templates (<code>kevinkvcc</code>)</h1>

<p align="center">
  Official Unraid Docker templates maintained by <a href="https://github.com/kevinkvcc">kevinkvcc</a>.
</p>

---

## Templates

- **PiAWG** (`templates/piawg.xml`): Universal AmneziaWG Docker (`amneziawg-go` + `amneziawg-tools`) with PiVPN-style CLI (`piawg`), UniFi Travel Router compatibility, and built-in TCP MSS Clamping.
  - Project: https://github.com/kevinkvcc/piawg
  - Image: `ghcr.io/kevinkvcc/piawg:latest`
  - Network Modes: **Bridge** (recommended), **Host**, or **Custom** (`ipvlan` / `macvlan`, e.g. `br0` / `br1`)

## License

[MIT License](LICENSE)
