# SignInLens Lite

The smallest edition of [SignInLens](https://github.com/salman12c/signinlens): an offline,
zero-trust explainer for Entra ID sign-in log exports. No sign-in data ever leaves your browser.

**Use it:** https://salman12c.github.io/signinlens-lite/, or download `signinlens-lite.html` from
the [latest release](https://github.com/salman12c/signinlens-lite/releases/latest) and open it
from disk.

## What this repository is

**It contains no application source.** All code lives in
[salman12c/signinlens](https://github.com/salman12c/signinlens). This repo holds one workflow,
[`build-lite.yml`](.github/workflows/build-lite.yml), which runs daily and:

1. finds the newest `v*` release of salman12c/signinlens, and stops if it is already built here;
2. checks out that tag, fetches the datasets pinned by SHA-256, and runs the unit and lite
   end-to-end tests (zero network requests, strict CSP, no storage);
3. builds the lite edition and **fails unless it is byte-identical** to `signinlens-lite.html` in
   the upstream release (builds are reproducible);
4. attests the file's build provenance, publishes it as a release here with the same tag, and
   deploys that exact file to GitHub Pages.

## Check it yourself

```sh
gh release download v0.1.2 --repo salman12c/signinlens-lite
gh attestation verify signinlens-lite.html --repo salman12c/signinlens-lite
sha256sum -c SHA256SUMS
curl -s https://salman12c.github.io/signinlens-lite/ | sha256sum   # same hash
```

## Lite versus full

Lite classifies networks from the ASN column in the export. The full edition adds an IP-to-ASN
lookup for rows where that column is blank, a dated Tor exit list, and user-built range packs.
Everything else (rules, explanations, redaction, exports, KQL) is the same code.

Data sources and licences: [DATA_SOURCES.md](https://github.com/salman12c/signinlens/blob/main/DATA_SOURCES.md)
in the main repository (lite bundles only the datasets marked "lite" there).
Security and privacy: [SECURITY.md](https://github.com/salman12c/signinlens/blob/main/SECURITY.md),
[PRIVACY.md](https://github.com/salman12c/signinlens/blob/main/PRIVACY.md).

Built with [Claude Code](https://claude.com/claude-code).

Not affiliated with or endorsed by Microsoft. Licensed under the [MIT License](LICENSE).
