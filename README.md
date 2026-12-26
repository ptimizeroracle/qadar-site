# Qadar Site

Static developer landing page for [**Qadar v0.2**](https://github.com/ptimizeroracle/qadar) — receiver-side Proof-Carrying Agent Actions (`PCAA v0.1`) and Kani-verified Rust policy guard for HTTP and MCP tool servers.

## What's Inside

- **`index.html`** — Zero-build, zero-CDN static landing page (`0` external JS dependencies, `0` `innerHTML`, Dark + Porcelain Daylight Light mode, viewport-culled animations, `prefers-reduced-motion` support, WCAG 2.1 AA contrast).
- **Interactive Photorealistic CGI Drawbridge Simulator (`cgi-plate-*.jpg`)** — 6 sub-pixel-locked isometric CGI plates (`Dark` + lazy-loaded `Porcelain Daylight` states) paired with a live 60 fps canvas FX layer: kinetic Agent catch/inspect/forward & tamper hand-off, laser verification curtain, sliding titanium Vault Open → Enter → Close door mechanism, and 1-bit Ed25519 signature tampering.
- **Clean Telemetry Streamlines Background** — Subtle 30 fps 1× DPR directional flow streamlines and comets reacting to `200`/`403` verdict waves.
- **Progressive Disclosure Drawers** — Full Kani CBMC harness table (`1,619` checks, KaPilot vacuity gate), WebAuthn L3 §7.2 hardening, Criterion benchmarks, and comparison matrix kept cleanly collapsible.

## Local Preview

```bash
python3 -m http.server 8788 --bind 127.0.0.1
```

Open `http://127.0.0.1:8788/`.

## Deployment

Deploy directly to **GitHub Pages** (workflow included in `.github/workflows/pages.yml`) or **Cloudflare Pages** (root directory `/`, no build command required).

## License

Apache-2.0 — see [LICENSE](LICENSE).
