# git-flow on GitHub

## Problem

- GitHubのPRはスリードットdiffなので、git-flowにそって、`release-xxx` を `master` と `develop` 双方にマージしていると、その後の `release-xxx` ブランチのPRでも、すでにマージ済みのコードがdiffに現れてしまう

## Solution

- `master` から `develop` を切る(最初の1回)
- `develop` から `feature-xxx` を切って、開発し、`develop` にPR、squash mergeする
- `develop` から `release-xxx` を切って、リリース準備をし、 `master` にPR、rebase mergeする
- `master` を `develop` にrebase mergeする(force push)

