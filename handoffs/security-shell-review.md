# Independent review: shared shell and Beta discovery

Date: 2026-11-28  
Reviewer: independent reviewer under GPT-4 orchestration. No separate GPT-5 plugin execution is claimed.

## Reviewed scope and revisions

- Main-website commit: `dd465fe1dd84589a87fc6b51250b3e46514e5b41` (PR #72), seven changed/added files inspected through GitHub.
- 2D Analysis baseline: `f5740d9a655c37c572e03b8c2a57709d457401aa`.
- 2D candidate: local working-tree visual changes, not yet committed at review time. Principal file SHA-256 values:
  - `index.html`: `8445c7d2d1d2e6db696980ae448a7ee6a21174ec2118bf83944abf90db50bf58`
  - `src/App.vue`: `f65aaab27f2933f2c7d6669576f42c9b6a980025296830096093ee30923fbbd7`
  - `src/assets/main.scss`: `8b11c47b4bb72f8119fd4d4ed496ec35207d101263681df5429c18ef1d8e657c`
  - `src/utils/exportImage.ts`: not separately hashed; reviewed diff switches font asset only.
  - Bundled Source Sans 3 WOFF2: `19143dca075972bc84e3fd9eab7416dd40cc565dccb2435a044bdfabe060c7d5`.
- Source Sans OFL text is included in `src/assets/fonts`. The implementer reports the WOFF2 is copied from the main-site asset; this review confirms the candidate asset/hash and inclusion of license text, not an independent remote binary hash comparison.

## Verdict

**PASS for the narrow visual/discovery scope, subject to deployment-order and visual QA gates. NOT approval for unrestricted public calculator launch or full production readiness.**

No newly introduced high/critical security issue was identified in these visual changes. The main-site navigation points to the Beta information page, not the standalone executable application. The page provides a support/access inquiry CTA and explicitly discloses that integrated access control and release review remain in progress.

## Verified changes

1. Main-site registry and shared header add 2D Analysis pointing to `/tools/2d-analysis`.
2. The public preview has a unique title/description, absolute canonical and Open Graph URL, Beta disclosure, and support CTA; sitemap includes its route.
3. The 2D candidate consumes the site-owned pinned header and CSS release at `/design-system/releases/20261128-2d/`, without copying global navigation into Vue.
4. Header uses the actual `linkoteq-engineering-technology-20261126.svg` site asset.
5. Main-site Source Sans 3 / Geist replace independent Google Fonts styling; export embeds the locally bundled Source Sans asset for offline rendering.
6. Changes do not modify the solver, calculation inputs/outputs, parsing, account session bridge, tool-origin allowlist, grants, or entitlement policies.
7. The new hosted-calculator entry uses the main-site origin, so it does not expand the account iframe origin allowlist. On the standalone Vercel origin, the shared account connector returns without creating the cross-origin session iframe.
8. Sentry changes in the candidate are formatting only; optional environment activation and existing masking remain intact.

## Observed validation evidence

Read directly from local candidate logs:
- `/tmp/2d-shell-test.log`: 88 test files / 768 tests passed.
- `/tmp/2d-shell-build.log`: Vite build successful; PWA service worker generated.
- `/tmp/2d-shell-lint.log`: 0 errors, 263 formatting warnings.

These logs do not establish main-site CI success, live asset availability, responsive UI correctness, or deployed revision identity. The release coordinator must record those separately.

## Required rollout gates

- Publish and verify the pinned main-site assets before deploying the dependent 2D candidate.
- Check desktop/mobile navigation, actual logo/font loading, modal/toolbars/canvas overlap, keyboard/touch menu behavior and lack of horizontal overflow.
- Verify canonical/font/logo URLs and deployed commit identity.
- Recheck candidate revision after commit and ensure scope remains visual only.
- Do not treat `noindex`, a preview page, or a shared visual header as an access-control mechanism.
- Reverting the 2D integration commit restores its previous shell; reverting the main-site commit restores prior navigation/assets.

## Existing blockers and follow-up owners

| ID | Severity | Existing issue | Owner / disposition |
| --- | --- | --- | --- |
| ACCESS-2D | High release-policy blocker | Browser-local solver has no trusted execution authorization. Existing public standalone deployment remains reachable. | Application/auth integration owner, coordinated by GPT-4. Full protected-calculator launch blocked. Visual preview must not imply entitlement enforcement. |
| SOURCE-2D | High publication-compliance gap | Repository is private while app and FEM/plot dependencies are GPL-3.0. Public recipients need accessible corresponding source/build instructions/notices. | Release owner. Full public publication approval blocked until evidence is provided. Do not change repository visibility without authorization. |
| IMPORT-2D | Moderate | JSON/XML imports lack explicit file-byte/entity/depth limits; local tab exhaustion possible. Compressed links already have a 16 MiB inflation limit and entity-list limits. | Application/import maintainer. Existing issue; not changed by visual scope. |
| DEP-2D | Moderate | Production dependency audit found four moderate advisories in build-time Sentry plugin → glob/minimatch; zero high/critical. | Dependency maintainer. No automatic major upgrade in visual release. |
| PRIVACY-2D | Low | Optional telemetry can capture URLs/error context containing model-share data despite replay masking. | Telemetry maintainer. Scrub sensitive query parameters before enabling engineering-session telemetry. |

## Limits

Static source/diff and existing log review only. No independent professional engineering certification, full penetration test, GPT-5 plugin verdict, account-role end-to-end validation, GPL legal opinion, or live visual/deployment certification is claimed.

