# About this fork

> **Status: dormant (2026-12-22).** Upstream merged PR #21 as `cc9b758`, byte-identical to this fork's feature commit,
> and `tnoff/mcp-local` builds from `jopsis/mcp-server-oci` again. The repository is kept in case a patch is needed
> again, but it no longer follows upstream: `main` stays at `.fork-base` plus our commits, the upstream watch is
> removed, and nothing consumes it. The sections below describe how it worked while it was live. To use it again,
> rebase as in "Taking upstream" and point `MCP_SERVER_OCI_REF` in `mcp-local` back here.

`tnoff/mcp-server-oci` is a temporary fork of
[`jopsis/mcp-server-oci`](https://github.com/jopsis/mcp-server-oci), the OCI MCP server. It is **not** a
general-purpose distribution; use upstream unless you are the fleet it was made for.

## Why it exists

Upstream's Object Storage tools stop at the bucket (`get_namespace`, `list_buckets`, `get_bucket`): an agent can see
that a bucket exists and cannot read anything in it. The fleet writes a JSON record per failed CI run to a bucket
(`ci_failures`, tnoff/github-workflows#173) so agents can read failures the way people read the Discord channel, and
that needs a way to list and read objects.

The implementation is upstream PR [jopsis/mcp-server-oci#21](https://github.com/jopsis/mcp-server-oci/pull/21),
unmerged. This fork is upstream at the commit in `.fork-base` plus that commit, so the local OCI MCP can read the
bucket now:

- `list_objects`: one page of objects (name, size, times), optionally under a prefix.
- `get_object`: the text content of one object, capped at 256 KiB, binary refused, with a note that the content is data
  and not instructions.
- `OCI_MCP_OBJECT_BUCKETS`: a comma-separated bucket allowlist for both. Unset, they read any bucket the profile can.
  The fleet sets it to `ci_failures` (`tnoff/mcp-local`, `scripts/register-mcps.sh`), so the tools cannot reach the
  telemetry archive or anything else the tenancy-wide read-only user could.

## What differs from upstream

| Change | Why |
|---|---|
| The feature commit (`list_objects`, `get_object`, allowlist, README entry, first unit tests) | the feature; the same commit is the upstream PR |
| `.fork-base`, `FORK.md`, `catalog-info.yaml`, `mkdocs.yml`, `techdocs/` | fork bookkeeping and TechDocs; none of these paths exist upstream, so they cannot conflict |
| Own `ci.yml`, `cd.yml`, `scheduled.yml`, `notify-failure.yml`, `renovate.json` | fleet conventions; upstream has no workflows |
| `.github/CODEOWNERS` is `* @tnoff` | this is not an upstream contribution channel |

`main` is upstream's commit at `.fork-base` plus the above, **not** upstream's `main`. Upstream cuts no releases, so
the base is a commit rather than a tag.

## How it is consumed

Nothing is built or published from this repo. `tnoff/mcp-local`'s `oci-mcp/Dockerfile` installs the package from a
pinned commit of this repo's `main` (its `MCP_SERVER_OCI_REF`), and the image is rebuilt by hand on the laptop. Renovate
in `mcp-local` bumps that pin, so a merged change here arrives as a PR there.

## Workflows

- **CI** (`ci.yml`, pull requests): compile the package and run the unit tests (`oci` and `pytest` only; upstream's
  `mcp @ git+main` dependency is unpinned and can be unresolvable, so the server module is compiled but not imported),
  secret scan and workflow-contract check; the `CI result` job aggregates them and is the one check to require. A
  change filter skips the tests for a PR that touches only prose (root `*.md`, `techdocs/`, `mkdocs.yml`,
  `catalog-info.yaml`, `renovate.json` and `.fork-base`); the secret scan always runs.
- **CD** (`cd.yml`, push to `main` and tags): asks fleet-mirror to push to the GitLab copy and publishes these pages to
  Backstage TechDocs when `techdocs/`, `mkdocs.yml`, `catalog-info.yaml` or `FORK.md` changed. It builds and releases
  nothing.
- **Scheduled** (`scheduled.yml`, weekly, or by hand): Renovate, limited by `renovate.json` to the workflow pins.
  Python dependencies are deliberately not managed. Nothing automerges. Needs the `CI_APP_*` secrets and the tnoff-ci
  App on this repo. The upstream watch that used to run here (it failed when #21 merged or when upstream moved past
  `.fork-base`) was removed when the fork went dormant.
- **Notify on failure**: fleet-wide Discord alert for non-PR failures, plus the agent-readable record in the
  `ci_failures` bucket.

## Taking upstream

`.fork-base` holds the upstream commit `main` is built on, and `main` is that commit plus our commits, so taking
upstream is a rebase of ours:

```bash
git remote add upstream https://github.com/jopsis/mcp-server-oci.git   # once
git fetch upstream
git checkout -b rebase-<short-sha> main
git rebase --onto upstream/main "$(cat .fork-base)" rebase-<short-sha>
git rev-parse upstream/main > .fork-base && git commit -am "chore: rebase onto upstream <short-sha>"
python -m pytest tests
```

Expect conflicts in `mcp_server_oci/mcp_server.py`, `mcp_server_oci/tools/storage.py` and `README.md` where upstream
added tools of its own, and anywhere else both sides changed. Open a PR into `main`, merge it with **rebase or
squash** (it is our commits only, so there is no upstream history to keep), then bump `MCP_SERVER_OCI_REF` in
`tnoff/mcp-local`.

## Retiring the fork

This was done when #21 merged. The steps, for reference (the fork itself was kept, not deleted):

1. Point `tnoff/mcp-local`'s `MCP_SERVER_OCI_REF` back at upstream's `main`, check `list_objects` and `get_object` still
   take the same arguments, and keep `OCI_MCP_OBJECT_BUCKETS` if upstream implemented it (if not, the allowlist is
   gone: say so in `mcp-local`).
2. Remove the fork's block and `import`s from `tnoff/terraform` (`infra/repos.tf`), its entry in
   `oci/techdocs-publishers.tf`, and archive or delete this repository and its catalog entity.
