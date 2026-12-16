# Boxode `.github`

Organization-wide profile, default community health files, GitHub templates, CI starter workflows, and brand assets for **[Boxode](https://boxode.org)** — an independent open-source software division crafting architectural UI primitives and local-first applications.

## Repository Structure

```text
.github/
├── profile/
│   └── README.md                   # Public organization profile (github.com/Boxode)
├── ISSUE_TEMPLATE/
│   ├── bug_report.yml              # Structured bug report form (org default)
│   ├── feature_request.yml         # Feature request / RFC form (org default)
│   └── config.yml                  # Issue chooser contact links
├── workflow-templates/
│   ├── ci-pnpm.yml                 # Standard Boxode pnpm CI workflow template
│   └── ci-pnpm.properties.json     # GitHub Actions template metadata
├── docs/
│   ├── ENGINEERING_STANDARDS.md    # Shared engineering principles & technical baseline
│   └── BRAND_GUIDELINES.md         # Logos, color tokens, typography & boilerplate
├── images/                         # Official Boxode SVGs & GitHub profile banner
├── CONTRIBUTING.md                 # Org-wide contributor onboarding & PR quality bar
├── PULL_REQUEST_TEMPLATE.md        # Default PR checklist across Boxode repos
├── SECURITY.md                     # Responsible vulnerability disclosure & SLA targets
├── SUPPORT.md                      # Support channels & issue guidelines
├── CODE_OF_CONDUCT_EN.md           # Code of Conduct (English)
├── CODE_OF_CONDUCT.md              # Código de Conducta (Español)
├── FUNDING.md                      # Open-source sustainability policy
├── FUNDING.yml                     # GitHub Sponsors configuration
├── FOUNDERS.md                     # Stewardship & official domains
└── LICENSE                         # MIT License
```

> **Note:** GitHub automatically inherits root community health files (`CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `CODE_OF_CONDUCT.md`, `PULL_REQUEST_TEMPLATE.md`, `FUNDING.yml`), `ISSUE_TEMPLATE/`, and `workflow-templates/` across every public repository in `github.com/Boxode` that does not define its own overrides.
