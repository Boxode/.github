# Boxode Engineering Standards

Every project stewarded by **Boxode** stands independently with its own identity, while sharing one cohesive engineering bar. These principles guide architecture reviews, pull requests, and releases across [DuneUI](https://duneui.dev), [DuneUI Icons](https://duneui.dev/icons), [ClearCut Studio](https://ccut.app), and [Looma One](https://getlooma.one).

## Core Principles

| Standard | Implementation | User & Developer Benefit |
| :--- | :--- | :--- |
| **Zero Lock-In** | Semantic HTML, native Tailwind CSS v4 tokens, standalone SVGs, open file formats | Own every line you adopt; never fight proprietary runtime wrappers |
| **Local-First Privacy** | WebAssembly pipelines, on-device ONNX inference, BYOK local storage, native Rust cores | User files and credentials stay on the user's hardware (0 KB cloud egress by default) |
| **Adaptive Performance** | Hardware quality tiers (Low / Medium / High), off-screen animation pause, `prefers-reduced-motion` | Smooth 60fps on workstations without stalling low-resource laptops |
| **Security Hygiene** | Strict TypeScript, hardened HTTP headers (HSTS, CSP, `X-Frame-Options`), `pnpm audit --prod` | Zero known production CVEs and defense-in-depth defaults |

## Technical Baseline

- **Package Management:** JavaScript/TypeScript repositories standardize on `pnpm` with `--frozen-lockfile` in CI.
- **Type Safety:** Strict TypeScript (`strict: true`) with zero warnings and no unjustified `any` escape hatches.
- **Accessibility:** Semantic landmarks, keyboard-first navigation, visible focus states, and WCAG AA contrast targets across interactive UI.
- **Supply Chain:** Minimal production dependency surface, regular pruning of unused packages, and private vulnerability handling via [SECURITY.md](../SECURITY.md).
