# TRACE://ME

> **See what your browser reveals.**

A browser-based cybersecurity awareness demo that reveals the information websites can access from your device.

---

### ◈ Features

- **Network Information** — IP address, ISP, and location.
- **Device Detection** — Device, operating system, CPU, and GPU.
- **Browser Details** — Browser information and fingerprint.
- **Camera Demo** — Optional camera interaction with pixelated effects.
- **Terminal Experience** — Retro interface, typing animations, and sound effects.

### ◈ Built With

HTML · CSS · JavaScript · Web Audio API

### ◈ Getting Started

Clone the repository:

```bash
git clone <your-repository-url>
cd <your-project-folder>
```

Run locally:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in your browser.

### ◈ Configuration

Available settings in `index.html`:

| Setting | Purpose |
|---|---|
| `CAMERA_PRANK` | Toggle camera feature |
| `GEO_ENABLED` | Toggle IP lookup |
| `SLOW` | Typing speed |
| `TYPE_SOUND` | Typing sound file |

### ◈ Privacy

Information is displayed in the visitor's browser. The project does not store personal information or upload captured photos. External services are used for IP and location lookups.

### ◈ Disclaimer

TRACE://ME is an educational project designed to promote cybersecurity awareness and online privacy.

---

**TRACE://ME** · Educational Cybersecurity Project
