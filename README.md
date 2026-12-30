# shop-advisory-demo

This repository contains a deliberately outdated npm dependency so you can see how Orblane reports an affected package.
Its workflow checks the manifests without installing dependencies. The shop does not use this package.

- Package: `follow-redirects@1.15.5`
- Advisory: `GHSA-cxjh-pqwp-8mfp` / `CVE-2024-28849` (affected `<= 1.15.5`, fixed in `1.15.6`)
- Remediation: Dependabot opens a pull request updating both `package.json` and `package-lock.json` to `1.15.6`; CI accepts `1.15.5` or `1.15.6` on pull requests and keeps `main` on `1.15.5`.

## Verify manifests locally

```bash
jq -e '.dependencies["follow-redirects"] == "1.15.5"' package.json
jq -e '.packages["node_modules/follow-redirects"].version == "1.15.5"' package-lock.json
```
