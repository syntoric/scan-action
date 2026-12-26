# Syntoric scan

Fails a build on secrets, vulnerable packages, unsafe code or infrastructure, or a vulnerable container image.

## Scan the code

The whole repository is read on the runner. The findings are sent to Code Security in your project, never the secrets it finds. Masked lines around a finding are sent only when the repository opted into AI review. The names and versions of the packages you use are checked against the public OSV database.

```yaml
permissions:
  contents: read
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with: { fetch-depth: 0 }
      - uses: syntoric/scan-action@COMMIT
        with:
          api-key: ${{ secrets.SYNTORIC_API_KEY }}
          project: proj_...
          fail-on: high
```

With `upload: "false"` nothing is sent to Syntoric, and no key is needed.

## Scan an image

```yaml
      - run: docker build -t app:${{ github.sha }} .
      - uses: syntoric/scan-action@COMMIT
        with:
          scan: image
          image: app:${{ github.sha }}
          ignore-unfixed: "true"
          api-key: ${{ secrets.SYNTORIC_API_KEY }}
          project: proj_...
```

The list of packages in the image is sent to Syntoric to be checked, and not kept.

Replace `COMMIT` with the full commit id of a release, so a build always runs the same action. Make the key for a service account under IAM, Service accounts, and keep it in a repository secret.

## Inputs

| Input | Default | |
|---|---|---|
| `scan` | `code` | `code` or `image` |
| `image` | | Image scan: an image, a saved image file or a registry reference |
| `fail-on` | `high` | Lowest severity that fails: `critical`, `high`, `medium` or `low` |
| `ignore-unfixed` | `false` | Image scan: leave out vulnerabilities without a published fix |
| `sarif` | | Image scan: also write a SARIF report to this file |
| `upload` | `true` | Code scan: send the result to Code Security |
| `api-key` | | Service account key, from a secret |
| `project` | | The project's id |

`samples` holds a clean and a deliberately insecure project. This repository's own workflow checks that the scan fails with the insecure one and passes without it.
