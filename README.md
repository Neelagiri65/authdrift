# authdrift

> Find OAuth code that identifies users by the `email` claim instead of the stable `sub` claim.

[**Site & rule catalogue → authdrift.nativerse-ventures.com**](https://authdrift.nativerse-ventures.com) · [PyPI](https://pypi.org/project/authdrift/) · MIT licensed

**Status:** archived on 25 December 2026. This repository is read-only and no further changes are planned. See [Status](#status).

**Coverage:** 6 rules · 24 test fixtures (11 vulnerable + 11 safe + 2 edge). On its own test files the ruleset flags all 11 vulnerable samples and none of the 11 safe ones. Those files were written by the rule author; precision on real-world code has not been measured.

On 31 March 2026, Google began letting users in the US change their Google Account username, which is their Gmail address. Google's guidance for developers ([Google Developers Blog, 2 April 2026](https://developers.googleblog.com/en/supporting-google-account-username-change-in-your-app/)) describes two cases:

- While the grant the user gave your application before the change is still active, Google keeps sending the old email address.
- If the user has revoked that grant, Google sends the new email address on the next sign-in.

In the second case, an application that looks users up by email may not find the existing account, which can lead to a duplicate account and loss of access to existing data. The `sub` claim does not change in either case.

`authdrift` is a static analysis tool: a small set of Semgrep rules and a thin CLI wrapper. It flags code that looks up a user by an email value where the `sub` claim should be the key. A finding is a place to review, not a confirmed vulnerability.

## Install

```bash
pip install authdrift
```

Requires `semgrep` (installed automatically).

<!-- Release note: this paragraph is the single statement of what each install contains. Update it when a new version is published. -->
**What each install contains.** `pip install authdrift` installs release 0.1.1 from PyPI, which contains all six rules and the corrected finding messages. Release 0.1.0 contained three rules (Passport.js, NextAuth, Python Django / SQLAlchemy) and finding messages that overstated the risk; upgrade with `pip install -U authdrift`.

## Use

```bash
authdrift scan ./
```

Example output (abridged):

```
src/auth/google.ts
   12:18  WARNING  oauth-passport-email-as-primary-key
            This OAuth handler is using `profile.emails[0].value` as a user lookup key.
            The `email` claim is not a stable identifier [...] once the user has
            revoked that grant, the next sign-in returns the new address. This lookup
            may then miss the existing user, which can create a duplicate account
            and cut the user off from their existing data.
            Fix: use `profile.id` (the OIDC `sub` claim) as the immutable primary key.
```

JSON output for CI:

```bash
authdrift scan ./ --json
```

## Exit codes

- `0` — no findings
- `1` — findings detected (code matching a rule was found)
- `2` — error (semgrep not found, invalid path, etc.)

## CI Integration

Add this to `.github/workflows/authdrift.yml`:

```yaml
name: authdrift
on: [push, pull_request]
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install authdrift
      - run: authdrift scan ./
```

The scan exits `1` on findings, failing the CI check. The `pip install authdrift` line installs the PyPI release; see [Install](#install) for what it contains and for the git install line.

## Why this matters

OpenID Connect Core ([section 5.7](https://openid.net/specs/openid-connect-core-1_0.html#ClaimStability)) says that only the `iss` and `sub` claims, used together, are a stable identifier for a user; `email` is not. Google's developer guidance on username changes ([2 April 2026](https://developers.googleblog.com/en/supporting-google-account-username-change-in-your-app/)) says the subject ID stays the same, that an application with a still-active grant keeps receiving the old address, and that after the user revokes the grant the next sign-in returns the new address, which can cause duplicate accounts and loss of access to existing data.

So a Gmail address change does not by itself break an email-keyed lookup. The lookup may fail later, once the user's existing grant has been revoked and they sign in again. A longer guide is at [nativerse-ventures.com/oauth-sub-claim](https://nativerse-ventures.com/oauth-sub-claim).

`authdrift` flags code shapes that can lead to a duplicate account in that case. The rules are narrow and are meant to run in CI alongside other scanners such as `semgrep`, `trufflehog` and `gitleaks`.

## What it catches today

The six rules are listed here.

- **Passport.js** handlers using `profile.emails[0].value` as a user lookup key (`passport-google-oauth20`, `passport-google-oauth2`)
- **NextAuth** / Prisma code resolving users by `user.email` (`findUnique` / `findFirst` with `where: { email }`)
- **Python** (Django / SQLAlchemy) code querying a user model by `userinfo['email']`
- **authlib** (Flask/Django) handlers using `userinfo['email']` or `userinfo.get('email')` as a lookup key
- **Firebase Auth** code using `getUserByEmail()` instead of `getUser()` with uid
- **Lucia v3** auth flows resolving users by email instead of provider subject ID

## What it deliberately does NOT do

- Flag every reference to `email` in an OAuth file. The rules require the email value to be used as a lookup key, not just read or logged.
- Flag handlers that key on `sub` / `profile.id` and use email only as a contact attribute.
- Auto-fix anything. Read-only by design.

## Limitations

authdrift catches **direct** patterns only — where email is used inline as a database lookup key in the code that the rule matches. It does **not** catch:

- **Indirect patterns** — email extracted into a variable or passed to a helper function in a different file. These require manual review.
- **Runtime-only email keying** — applications that resolve email to a user at the database level (stored procedures, views) rather than in application code.
- **Database-level identity** — if your user table has a unique constraint on `email` rather than on `sub`, that is a schema-level risk this tool can't see.

It can also flag code that is fine:

- **Rule scope** — the rules match lookup shapes and are not scoped to Google or to a sign-in flow. A match in code that is not resolving a federated sign-in (a password reset or an admin lookup, for example) is not a problem of the kind described here. Review each finding.

## False positive?

If authdrift flags code you've verified is safe, suppress with a Semgrep inline comment:

```javascript
// nosemgrep: oauth-passport-email-as-primary-key
const user = await db.findUser({ email: profile.emails[0].value });
```

This keeps the finding suppressed for that line while continuing to scan the rest of the file.

## Status

Archived. The project was parked in June 2026 and this repository was made read-only on 25 December 2026: no new rules, features or fixes are planned, and issues and pull requests are closed. Release 0.1.1 stays on PyPI and the rules stay usable as they are. For what to change in your own sign-in code, see the guide at [nativerse-ventures.com/oauth-sub-claim](https://nativerse-ventures.com/oauth-sub-claim).

## License

MIT.
