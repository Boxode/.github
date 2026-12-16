# Contributing to Boxode

Thank you for your interest in contributing to **Boxode**! Every project in our ecosystem is developed in public and welcomes thoughtful contributions—from bug fixes and accessibility refinements to new UI primitives, SVG glyphs, and RFCs.

For an interactive overview, see [boxode.org/contact](https://boxode.org/contact).

## Contribution Workflow

1. **Fork & Clone** the target repository:
   ```bash
   gh repo fork FabianHermar/DuneUI --clone
   ```
2. **Create a Descriptive Branch** using conventional prefixes (`feat/`, `fix/`, `docs/`, `perf/`, `refactor/`):
   ```bash
   git checkout -b feat/accessible-command-dialog
   ```
3. **Install Dependencies & Verify Locally** (all JS/TS Boxode repositories use `pnpm`):
   ```bash
   pnpm install
   pnpm typecheck
   pnpm build
   ```
4. **Open a Pull Request** linking any related issue, including screenshots or recordings for UI changes, and explaining key trade-offs:
   ```bash
   gh pr create --fill
   ```

## Repository Matrix

| Project | Stack | Good First Contributions | Repository |
| :--- | :--- | :--- | :--- |
| **DuneUI** | Astro · Tailwind CSS v4 · TypeScript | Responsive component primitives, accessibility refinements, keyboard navigation | [FabianHermar/DuneUI](https://github.com/FabianHermar/DuneUI) |
| **DuneUI Icons** | 24×24 SVG · 3 Visual Styles | Domain-specific glyphs following the 24×24 optical keyline grid | [FabianHermar/neoicons](https://github.com/FabianHermar/neoicons) |
| **ClearCut Studio** | Next.js · WebAssembly · BYOK AI | WASM memory optimizations, canvas export formats, AI provider adapters | [FabianHermar/clearcut-studio](https://github.com/FabianHermar/clearcut-studio) |
| **Looma One** | Rust · Tauri v2 · React Canvas | Offline document engine tests, keyboard shortcuts, cross-OS polish | [github.com/Boxode](https://github.com/Boxode) |

## Pull Request Quality Bar

- **Minimal, Focused Diffs:** Keep each PR scoped to a single bug fix or feature so maintainers can review and merge quickly.
- **Strict TypeScript & Zero Warnings:** Avoid `any` escape hatches and verify `pnpm typecheck` and `pnpm build` pass cleanly before requesting review.
- **Adaptive Performance & Reduced Motion:** Any new animation or visual effect must respect `prefers-reduced-motion` and avoid unpaused off-screen `requestAnimationFrame` loops.
- **Zero Lock-In & Privacy:** Avoid introducing proprietary runtime wrappers, unnecessary third-party trackers, or cloud dependencies in local-first workflows.
- **Reproducible Bug Reports:** Include OS/browser version, exact steps to reproduce, screenshots, and console errors when filing issues.

## Code of Conduct & Security

- All contributors are expected to follow our Code of Conduct ([English](./CODE_OF_CONDUCT_EN.md) · [Español](./CODE_OF_CONDUCT.md)).
- Do **not** report security vulnerabilities in public issues or pull requests. Follow our [Security Policy](./SECURITY.md) instead.
