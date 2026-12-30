---
name: update-github-info
description: Draft Mona's GitHub Info website updates from official GitHub sources.
on:
  schedule:
    - cron: "17 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
  issues: read
  pull-requests: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
  github:
    mode: gh-proxy
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    labels: [automation, github-info]
    draft: true
    allowed-files:
      - "site/content/github-info.md"
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before making changes.

Use these sources:
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Web fetch https://awesome-copilot.github.com/workflows/ for Awesome Copilot workflow updates.

Update `site/content/github-info.md` with concise, practical updates for readers.
Include source context whenever a change comes from the GitHub Blog or GitHub Changelog.

Open a pull request for Mona to review. Use the pull request title
"Create Mona website updater workflow" and rely on the configured
`create-pull-request` safe output. Do not write directly to `main`.
