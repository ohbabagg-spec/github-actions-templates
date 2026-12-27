# GitHub Actions Templates

[![CI/CD](https://img.shields.io/badge/GitHub%20Actions-least%20privilege-2088FF?logo=github-actions&logoColor=white)](#templates)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Hardened, copy-paste **GitHub Actions workflow templates** using explicit least-privilege `permissions:`, concurrency cancellation, and pinned major versions. Drop any file straight into your repo's `.github/workflows/` directory.

---

## Templates

| File | What It Automates |
| --- | --- |
| `python-ci.yml` | Python 3.10–3.12 test & syntax matrix with pip caching |
| `node-ci.yml` | Node.js LTS install, lint, test, and build with `npm ci` |
| `docker-build.yml` | Multi-step Docker build verification without pushing secrets |
| `github-pages.yml` | Static HTML/CSS/JS deployment to GitHub Pages |
| `dependabot.yml` | Weekly automated dependency update PRs (copy to `.github/dependabot.yml`) |

## Usage

```bash
mkdir -p .github/workflows
cp python-ci.yml .github/workflows/ci.yml
```

## Security Defaults Included
- Explicit `permissions: contents: read` on CI jobs (never default write-all)
- `concurrency` groups cancelling stale PR runs automatically
- `timeout-minutes` guard against hung runners

## License

Released under the [MIT License](LICENSE).
