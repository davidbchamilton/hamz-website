# Security

## Next.js ImageResponse Advisory

For GHSA-vcvr-r3jv-pc5j, Next.js 16.3.6 is the first patched 16.x release.
The project uses the 16.4.x line with the resolved version recorded in
`package-lock.json`. Deploy the updated lockfile and rebuild on Hostinger.

The application currently does not use `next/og` or `ImageResponse`. If dynamic
social image generation is introduced, keep Next.js patched and do not pass
untrusted values into SVG content, attributes, or styles.

Advisory: https://github.com/vercel/next.js/security/advisories/GHSA-vcvr-r3jv-pc5j

## cross-spawn Windows Command Injection

ESLint introduces `cross-spawn` as a development dependency. The npm override
requires `^7.1.1`, and `package-lock.json` records the resolved patched version.
Version 7.1.0 fixes GHSA-ghv9-86vm-4v8m; 7.1.1 also fixes the related command
detection bypass in GHSA-w3gc-668g-rf8f. Keep the override and lockfile together
when deploying, reinstall dependencies, and rebuild on Hostinger.

Advisories:
- https://github.com/moxystudio/node-cross-spawn/security/advisories/GHSA-ghv9-86vm-4v8m
- https://github.com/moxystudio/node-cross-spawn/security/advisories/GHSA-w3gc-668g-rf8f

## flatted Parsing Denial of Service

ESLint introduces `flatted` through `file-entry-cache` and `flat-cache` as a
development dependency. The npm override requires `^3.5.0` to address the
reported residual recursion in the JSON reviver walk in versions through
3.4.4, along with the null-reference parsing issue fixed in 3.5.0.
Deploy the updated `package.json` and `package-lock.json` together, reinstall
dependencies, and rebuild on Hostinger.

Related advisory:
https://github.com/WebReflection/flatted/security/advisories/GHSA-2pmx-fqfh-7m9p

## brace-expansion Nested Brace Denial of Service

ESLint and TypeScript ESLint introduce `brace-expansion` through `minimatch`
as development dependencies. Version-scoped npm overrides require `^1.1.20`
and `^5.0.11`, the patched releases for the installed major versions, to
address GHSA-qhr7-859c-m2p7 (CVE-2026-102278). These releases cap nesting
depth so deeply nested brace groups cannot exhaust the native stack.
Keep both overrides and the lockfile together when deploying, reinstall
dependencies, and rebuild on Hostinger.

Advisory: https://github.com/advisories/GHSA-qhr7-859c-m2p7

## Zod Validation Resource Consumption

`eslint-plugin-react-hooks` introduces Zod as a development dependency through
`eslint-config-next`. The npm override requires `^4.6.6` to address
GHSA-mrhx-c7xc-m3w5, which affects validation of oversized collections in
earlier releases. `zod-validation-error` shares the patched Zod installation.
Deploy the updated `package.json` and `package-lock.json` together, reinstall
dependencies, and rebuild on Hostinger.

Advisory: https://github.com/advisories/GHSA-mrhx-c7xc-m3w5

## source-map-js Indexed Source Map Denial of Service

PostCSS introduces `source-map-js` through both the project's direct PostCSS
dependency and Next.js. The npm override requires `^1.2.2` to address
GHSA-68fv-2mgg-jv7q (CVE-2026-93749), which allows excessive synchronous
work from malicious indexed source-map section line offsets.
Deploy the updated `package.json` and `package-lock.json` together, reinstall
dependencies, and rebuild on Hostinger.

Advisory: https://github.com/advisories/GHSA-68fv-2mgg-jv7q

## minimatch Version and Compatibility

The npm override pins the TypeScript ESLint tooling's `minimatch@10` dependency
to `11.0.10`, which supports the project's Node.js 22 runtime.
ESLint and its React, accessibility, and import plugins still require the
legacy 3.x callable API. Their separate 3.x installation is retained because
minimatch 11 uses named exports; a global override would break those consumers.
Upgrade those parent packages to compatible releases before removing the
legacy copy. Keep the override and lockfile together when deploying.

Release: https://github.com/isaacs/minimatch/releases/tag/v11.0.10

## Application Requirements

Future implementation must follow these requirements:

- Never trust browser-side authorization.
- Validate access server-side.
- Never store invite codes in plaintext if they are intended to be secret.
- Hash secret invitation codes at rest.
- Never expose Supabase service-role credentials.
- Private ZIPs must not be placed in `/public`.
- Private storage must require authorization.
- Signed download URLs must expire quickly.
- Rate-limit invite-code attempts.
- Validate all form inputs server-side.
- Add anti-automation/spam controls where appropriate.
- Public forms should eventually use Cloudflare Turnstile or an approved equivalent.
- Authentication/session cookies should be HTTP-only.
- Production session cookies should be Secure.
- Use SameSite appropriately.
- Avoid exposing whether an unrelated email is registered.
- Avoid unnecessary collection of personal information.
- Marketing consent must be separately recorded and optional.
- Never commit secrets.
- Do not log secret invite codes.
- Avoid storing full IP addresses unless there is a documented need and privacy basis.
