# Security policy

This repository holds the source of my personal site, a static Jekyll site deployed on GitHub Pages at <https://lucapalomba.github.io/lucapalomba/>, plus the Node and Ruby tooling that builds and lints it. There is no server-side application, no database, no authentication and no user accounts.

## Supported versions

The site has no versioned releases: whatever is on `main` is what is published, continuously, through the GitHub Actions deploy. That means:

| Supported | What it is |
| --- | --- |
| `main` | the deployed site and the tooling that builds it |
| the live URL above | the only published instance |

Anything on a branch, a fork, or an older commit is not supported and will not receive a fix.

## Reporting a vulnerability

Please **do not open a public issue** for a security problem.

1. **Preferred — GitHub private advisory:** use [Report a vulnerability](https://github.com/lucapalomba/lucapalomba/security/advisories/new). This opens a private thread with me, keeps the details out of search engines and lets us agree on a fix before anything is public.
2. **Alternative:** email <luca.palomba.developer@gmail.com> with `security` in the subject.

Include what you have, roughly in this order of usefulness:

- the URL or file affected, and what an attacker gains;
- the steps to reproduce (browser and version if it is client-side);
- a proof of concept — a payload, a screenshot, a request, a short screen recording;
- whether you want to be credited in the advisory.

## Scope

In scope, because it is code I own and ship:

- **The site's own JavaScript** (`js/`): DOM injection, unsafe `innerHTML`, prototype pollution, anything that turns a URL parameter, a fragment or the translation data into executable content.
- **Generated HTML and JSON-LD** from `_layouts/` and `_includes/`: template injection, injected attributes, broken escaping.
- **The service worker** (`sw.js`): scope abuse, cache poisoning that could serve content that is not in the repository, or a registration path that can be hijacked.
- **Dependency and supply-chain issues** that are reachable from the published site — the npm tree, the Ruby gems, the self-hosted fonts, the icons.
- **Privacy leaks**: anything on the site that sends visitor data somewhere I did not disclose.
- **Exposed secrets** in the repository, its history or the deploy workflow.

Not in scope, because it is not mine to fix:

- GitHub Pages, GitHub Actions, `github.io` DNS/TLS or GitHub accounts — report those to [GitHub](https://bounty.github.com/).
- The visitor's browser, OS or extensions, and third-party destinations the site links to (LinkedIn, GitHub).
- Header-only hardening that GitHub Pages cannot set: response headers such as `Content-Security-Policy` are not configurable on Pages, so "missing CSP header" is not actionable here — a `meta` fallback is the only lever.
- Denial of service, spam, rate-limit or traffic-volume reports, and load testing.
- Social engineering, physical access, or reports about my personal accounts elsewhere.
- Output of an automated scanner with no exploit path and no affected component named.

## What to expect

This is a personal project maintained by one person in his own time.

- **Acknowledgement:** best effort, usually within a few days.
- **Fix:** I aim to land a fix on `main` within 30 days for confirmed issues, sooner for anything that is actively exploitable. Deploys happen on merge, so the live site follows the fix.
- **No bug bounty, no PGP key, no SLA.** If a report needs a formal deadline, say so up front and I will tell you honestly whether I can meet it.

## Disclosure

Coordinated disclosure: give me a reasonable window to fix and deploy before publishing, and I will tell you when the fix is live. Credit in the advisory is yours unless you ask otherwise. If you report through a GitHub private advisory, the advisory itself can be published afterwards, with your write-up attached.

## What already runs here

So you can aim your report at something new rather than at the baseline:

- Dependabot alerts and security updates, with weekly grouped version PRs;
- CodeQL analysis on every push and pull request (actions, JavaScript/TypeScript, Ruby);
- secret scanning with push protection;
- a required markdownlint check and an HTML-proofer plus Lighthouse CI gate on every deploy;
- no analytics, no tracking scripts, no third-party CDN, no forms: the site requests nothing but its own origin.
