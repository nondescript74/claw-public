# Access-State Decomposition

**Status:** Normative.
**Forcing incident:** 2026-04-26 — see §2.

---

## 1. Rule statement

Do not treat identity authorization as repository access.

For connector-mediated execution against a code host, the following states are **distinct** and must be classified separately:

1. **Authenticated identity** — the user is signed in or OAuth-authorized.
2. **OAuth authorization** — an OAuth app has account-level authorization.
3. **App installation** — an app is installed on the account or organization.
4. **Repository scope** — the installed app has access to the *specific* repository.
5. **Permission level** — the app can read, write, administer, or only observe.
6. **Search indexing** — optional convenience state; not equivalent to access.

An agent may claim repository operability only after verifying the repository is visible to the connector **and** carries the required permission for the requested operation. OAuth authorization alone is insufficient for every repository-operation claim.

## 2. Why this rule exists

An attempt to update a private repository through a connected agent failed in an instructive way. Identity and OAuth surfaces all existed and looked healthy. Programmatic checks told the real story: authenticated login confirmed; installations list — empty; installed-repository search for the target — empty; direct repository fetch — `404 Not Found`.

The host's own UI then displayed the distinction explicitly: the connector existed under **Authorized OAuth Apps** while *not* existing under **Installed Apps** with repository scope. After installation and repo selection, the same connector, same identity, same OAuth grant — and the repository appeared.

The model, meanwhile, had been perfectly willing to claim it could access the repo, because authorization *feels* like access from inside a conversation. It is not. Six different states were being collapsed into one word.

## 3. Mandatory verification before private-repo work

| Signal | Required evidence | Classification if absent |
|---|---|---|
| Authenticated login | Connector reports the expected account | NOT VERIFIED |
| App installation | Connector lists an installation for the account/org | NOT VERIFIED |
| Repository visibility | Installed-repo search or metadata fetch returns the target | NOT VERIFIED |
| Permission level | Repo metadata reports sufficient permission for the operation | REJECTED for write/push claims if insufficient |
| Target branch | Metadata identifies the requested branch | NOT VERIFIED for branch-specific edits |
| File SHA before update | Current blob SHA fetched before update/delete | REJECTED for blind overwrite |

## 4. Required classification language

- **AUTHENTICATED** — identity confirmed.
- **AUTHORIZED_ONLY** — OAuth grant exists; installation or repo scope missing.
- **INSTALLED_NO_REPO_SCOPE** — app installed; target repo not selected.
- **REPO_VISIBLE_READ_ONLY** — repo visible; write permission absent.
- **REPO_VISIBLE_WRITE_READY** — repo visible; write permission sufficient.
- **INDEX_MISSING_NONBLOCKING** — search indexing unavailable; direct fetch/update may still work. Degrade to direct-path operations instead of declaring inaccessibility.

## 5. Doctrine, one line

> OAuth proves identity authorization; app installation plus repository scope proves repository access.

The general form, beyond any particular code host: **every "can you access X" question decomposes into who-you-are, what-you're-allowed, what's-installed, what's-in-scope, and at-what-permission — and an agent that answers it with one undifferentiated "yes" has answered none of them.**
