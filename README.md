# RustChain Mining Badge Action

Display live RustChain mining status badge in your GitHub repo README.

## Usage

```yaml
name: Update RustChain Badge
on:
  schedule:
    - cron: '0 */6 * * *'  # Every 6 hours
  workflow_dispatch:

jobs:
  update-badge:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Update RustChain Badge
        uses: jojo-771771/rustchain-badge-action@v1
        with:
          wallet: 'your-wallet-name'
      
      - name: Commit badge
        run: |
          git config user.name github-actions
          git config user.email github-actions@github.com
          git add rustchain-badge.json
          git commit -m "Update RustChain badge" || exit 0
          git push
```

## Add to README

```markdown
![RustChain Mining](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_REPO/main/rustchain-badge.json)
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `wallet` | Your RustChain wallet name | Yes | - |
| `node-url` | RustChain node URL | No | `https://50.28.86.131` |
| `badge-path` | Path to save badge JSON | No | `rustchain-badge.json` |

## What it shows

- ⛏️ **Balance**: Your current RTC balance
- 📊 **Epoch**: Current mining epoch
- 🟢 **Status**: Active/Inactive

## About RustChain

[RustChain](https://rustchain.org) is a Proof-of-Antiquity blockchain that rewards vintage hardware mining.

- Website: https://rustchain.org
- GitHub: https://github.com/Scottcjn/Rustchain
