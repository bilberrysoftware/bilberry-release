# bilberry-release — APT A1 public workflow-only publisher

Public workflow-only repository for the APT phase A1 test-channel publisher.
It contains no signing keys, no signing service code and no repository secrets
in files. The single workflow requests a GitHub OIDC token for the dedicated
WP1 signing service, submits the exact canonical `Release` candidate from the
Artefact Manager (AM), and submits the returned signatures to AM for pinned-key
verification and publication.

- **Owner chain:** CI/CD package-signing chain (not AM, not the licensing
  server).
- **Repository:** public `bilberrysoftware/bilberry-release` (GitHub Free
  compatible; no Enterprise-only features).
- **Workflow:** `.github/workflows/apt-release-sign.yml`.
- **Design / review:** `bilberry-artefact-manager-service` commits `fc8422e`
  and `a04c6e7`; Graham's A1 design review and WP1/WP3 implementation review.
- **Status:** initial WP2 implementation for review. No push, no production
  channel, no real signing key, no spend.

## Workflow contract

1. Trigger: `workflow_dispatch` (A1 test path; `refs/heads/main`,
   `event_name: workflow_dispatch`) or `release: [published]` (future gate;
   requires the signer allowlist to include event `release` and an approved
   `refs/tags/...` ref before use). No `pull_request_target`, no self-hosted
   runners, no third-party actions.
2. Job environment `apt-test-signing` (protected environment; required
   reviewers Adam + deputy configured in GitHub repository settings; the job
   pauses for approval before any secret/OIDC token is exposed).
3. Start an AM publication with a publish-scoped AM API key
   (`artefact:publish`, scoped to the registry/repository; Bearer only). Poll
   the publication status until AM returns the exact canonical `release_base64`
   candidate and digests while `awaiting_signature`.
4. Request a fresh GitHub OIDC token with custom audience
   `bilberry-apt-signer` (from `ACTIONS_ID_TOKEN_REQUEST_URL` with
   `id-token: write`; token stays in process memory and is never printed).
5. Call the WP1 signing service over HTTPS with the exact candidate bytes and
   digests; reject TLS/HTTP/digest/key-fingerprint mismatches; there is no
   verify-off path. The signer must already have a live signer-side digest
   approval (local operator command on the signing host; hold timeout default
   15 minutes, configurable up to 30 minutes for manually approved runs).
6. Submit `InRelease` and `Release.gpg` signatures to AM; poll until
   `published`. On any failure the workflow attempts to cancel the pending AM
   publication so the hold lock is released; no automatic retry loop.

## Exact GitHub OIDC claim values (for signer configuration)

The following values are the A1 test-channel pin for `workflow_dispatch` on
`refs/heads/main`; any change requires an audited signer-configuration update
and Graham review.

| Claim | Exact value |
| --- | --- |
| `iss` | `https://token.actions.githubusercontent.com` |
| `aud` | `bilberry-apt-signer` |
| `repository_id` | `1512919673` |
| `repository` | `bilberrysoftware/bilberry-release` |
| `repository_owner_id` | `144629851` |
| `environment` | `apt-test-signing` |
| `sub` | `repo:bilberrysoftware/bilberry-release:environment:apt-test-signing` |
| `job_workflow_ref` | `bilberrysoftware/bilberry-release/.github/workflows/apt-release-sign.yml@refs/heads/main` |
| `workflow_ref` | `bilberrysoftware/bilberry-release/.github/workflows/apt-release-sign.yml@refs/heads/main` |
| `job_workflow_sha` / `workflow_sha` | Workflow commit pin: `79469fbae3d0be33c1869d784f3fed6060a5037d` (pin this exact commit; any commit that changes the workflow file requires a new audited pin. README-only commits do not change the workflow file.) |
| `ref` | `refs/heads/main` |
| `event_name` | `workflow_dispatch` |
| `runner_environment` | `github-hosted` |
| `repository_visibility` | `public` |

For a `release` trigger the token uses `event_name: release` and
`ref: refs/tags/<tag>`; those values are deliberately **not** enabled in the
A1 test pin. A future release pin must add the exact tag ref/event to the
signer allowlist.

## GitHub settings required before running

These are repository/environment settings, not workflow-file configuration:

- Repository is public and workflow-only; no secrets or keys are committed.
- Environment `apt-test-signing`: required reviewers Adam + deputy, prevent
  self-review, deployment branches restricted to `main`. This is available on
  public repositories on GitHub Free.
- Environment-scoped secrets (only accessible after reviewer approval):
  - `AM_PUBLISH_API_KEY` — publish-scoped AM API key (`artefact:publish`,
    registry/repository scoped, scheduled rotation; **not** a signing secret
    and never a signing key).
  - `AM_CA_PEM` and/or `SIGNER_CA_PEM` — optional public CA certificates for
    the test-channel private CA/tunnel CA; leave unset to use GitHub runner
    system trust. The workflow never disables TLS verification.
  - There are no signing secrets or key material in GitHub; the signing key
    stays on the dedicated signer token.
- Repository variables: `AM_BASE_URL`, `SIGNER_BASE_URL` (both must be
  `https://`), `AM_REGISTRY_ID`, `AM_REPOSITORY_ID`, `AM_SUITE`,
  `AM_PACKAGES`; optional `AM_COMPONENT` (default `main`), `AM_ACTION`
  (default `promote`), `APT_CHANNEL` (default `test`),
  `APT_HOLD_TIMEOUT_SECONDS` (default `1800`), `APT_POLL_SECONDS` (default
  `5`).
- `workflow_dispatch` inputs override registry/repository/suite/action/
  component/packages/generation; `release` events use the repository variables
  above.
- Branch protection/CODEOWNERS for `main`, no `pull_request_target`, default
  workflow `permissions: {}` (the sign job requests only `id-token: write`),
  and a create-only tag ruleset (block tag update/delete and restrict tag
  creation) for release tags. No org-wide signing secret exists.
- No self-hosted runners; `ubuntu-latest` is GitHub-hosted and the signer
  claim policy requires `runner_environment=github-hosted`.

## Local verification

The workflow embeds its Python publisher logic to avoid third-party actions;
Python stdlib only (`urllib`, `ssl`, `json`, `hashlib`, `base64`). Verify YAML
and Python syntax locally; no secrets are required for syntax checks. There
is no `verify=False`/`-k` path in the workflow, and no token/API key is printed.

## Explicit deferral

ML-DSA-87 sidecar production/verification is outside the WP1 signing API
(`inrelease_base64`/`release_gpg_base64` only) but remains an explicit item in
the A1 test-flow plan (same canonical bytes, Bilberry verification tooling)
unless Adam/Graham decide otherwise.
