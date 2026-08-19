# AGPLv3 compliance for Aurevo maintainers

This is an operational checklist, not legal advice. The authoritative terms are in the repository's [`LICENSE`](../../LICENSE).

## Baseline requirements for this fork

- Keep the unmodified AGPLv3 license text in `LICENSE`.
- Preserve original copyright, license, and attribution notices in inherited files.
- Keep [`NOTICE`](../../NOTICE) and the README's origin/trademark notice with distributed source and releases.
- Do not present Aurevo as Maybe or use Maybe Finance's logo/branding. State that Aurevo is not affiliated with or endorsed by Maybe Finance, Inc.
- License the whole modified covered work under AGPLv3; do not add terms that restrict the freedoms granted by AGPLv3.
- Mark material modifications with a relevant date. Repository commits and `NOTICE` record the initial fork date.

## When operating Aurevo for network users

AGPLv3 section 13 requires offering users who interact with a modified version over a network an opportunity to receive the Corresponding Source of that version.

Before deployment:

1. Push the exact deployed commit, including deployment scripts and required configuration templates, to a public source location under AGPLv3.
2. Set the in-app **Source code** link to the repository and deployed revision/release, not merely a moving branch if it does not represent production.
3. Retain the in-app legal/attribution notice and make it readily reachable in the interactive interface.
4. Keep the source available for as long as the deployment and any distributed binaries require it.
5. If distributing container images or other object code, provide equivalent, no-charge access to the complete corresponding source and clear directions beside the artifact.

## Before each release

- [ ] `LICENSE`, `NOTICE`, and README attribution remain present and correct.
- [ ] The release notes identify material modifications and date.
- [ ] Public UI and metadata do not use Maybe Finance names or logo as Aurevo branding.
- [ ] The release/tag maps to public corresponding source.
- [ ] Third-party dependency licenses and notices have been reviewed if dependencies/assets changed.
- [ ] A maintainer has verified links and performed the project test/lint/security checks.

## Scope note

This checklist covers the AGPLv3 and explicit upstream fork guidance found in the upstream README as of the base revision. It does not replace advice from a qualified lawyer, especially for commercial distribution, privacy, financial regulation, data processing, or trademark questions.
