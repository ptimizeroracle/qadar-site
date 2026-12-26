# Qadar Site

Static developer landing page for [**Qadar v0.2**](https://github.com/ptimizeroracle/qadar) — receiver-side Proof-Carrying Agent Actions (`PCAA v0.1`) and Kani-verified Rust policy guard for HTTP and MCP tool servers.

## What's Inside

- **`index.html`** — Zero-build, self-contained landing page (`< 15 KB` gzipped page JS, `0` `innerHTML`, Dark + Porcelain Daylight Light mode, `prefers-reduced-motion` support, WCAG 2.1 AA contrast).
- **Interactive 2.5D Drawbridge Attack Simulator** — Orthographic Three.js PBR isometric diorama demonstrating `Valid Proof (200)`, `Fake Approval (403)`, `Edited After CI (403)`, `Replayed Proof (403)`, and live 1-bit Ed25519 signature tampering.
- **Full-Page Living 3D Background** — Fixed 60fps perspective topographic lattice and Monument Valley monolith silhouettes reacting to `200`/`403` verdict waves.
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
