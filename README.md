# Phylax reusable workflows

Reusable GitHub Actions workflows for verifying artifacts with Phylax, so every repository in an organization gets the same gate without copying YAML between them.

## Install

Add a caller workflow to any repository.

```yaml
name: Security

on:
  push:
    branches: [main]
  pull_request:

jobs:
  phylax:
    uses: praxi-labs/phylax-workflows/.github/workflows/verify.yml@v1
    secrets:
      api-token: ${{ secrets.PHYLAX_API_TOKEN }}
```

## Usage

### verify.yml

Verifies the repository's lockfiles, writes SARIF, and uploads it to code scanning.

| Input | Default | Description |
| --- | --- | --- |
| `artifact-path` | `.` | Directory or lockfile to verify. |
| `policy` | none | Named policy. Empty uses the organization default. |
| `fail-on` | `block` | `block`, `warn` or `never`. |
| `upload-sarif` | `true` | Upload to GitHub code scanning. |
| `runs-on` | `ubuntu-latest` | Runner label. |

| Output | Description |
| --- | --- |
| `verdict` | Strictest verdict across all artifacts. |
| `blocked-count` | Artifacts that returned BLOCK. |

Two details are handled for you. The workflow declares `security-events: write`, without which the SARIF upload fails with a 403 on repositories that default `GITHUB_TOKEN` to read only. And the upload step runs `if: always()`, so a blocked verdict still produces a report rather than failing the job before the findings are uploaded.

### verify-fork-pr.yml

GitHub does not pass secrets to workflows triggered by `pull_request` from a fork, so the standard workflow cannot verify outside contributions. Those are exactly the pull requests you most want verified.

```yaml
on:
  pull_request_target:

jobs:
  phylax:
    uses: praxi-labs/phylax-workflows/.github/workflows/verify-fork-pr.yml@v1
    secrets:
      api-token: ${{ secrets.PHYLAX_API_TOKEN }}
```

`pull_request_target` runs with write permissions and access to secrets, so this workflow checks out the **base** commit rather than the fork head, and sets `persist-credentials: false`. Never check out fork code under `pull_request_target`: it hands both write access and your secrets to arbitrary code from a stranger.

## Pinning

Pin to a tag rather than a branch. A reusable workflow runs with your secrets, so an unpinned reference means whatever lands on the default branch runs with them next time.

```yaml
uses: praxi-labs/phylax-workflows/.github/workflows/verify.yml@v1
```

## License

MIT
