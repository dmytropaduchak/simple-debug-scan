# simple-debug-scan

Warn when debug leftover calls appear in a pull request diff.

## Usage

```yaml
name: Simple Debug Scan
on:
  pull_request:

permissions:
  contents: read
  pull-requests: write

jobs:
  simple-debug-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dmytropaduchak/simple-debug-scan@v0.1.0
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `github-token` | `${{ github.token }}` | Token for PR API + sticky comment |
| `fail-on` | `none` | `none` / `medium` / `high` |

## Develop

```bash
npm install && npm run build
```
