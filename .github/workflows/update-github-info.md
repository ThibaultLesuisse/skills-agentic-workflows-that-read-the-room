---
name: update-github-info
description: Keep Mona's GitHub Info page current with practical, sourced updates.
intent: Help developers learn GitHub faster by surfacing accurate, practical updates on Mona's GitHub Info website.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:title "[github-info] "'
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    base-branch: main
    reviewers: [mona]
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Fetch
https://github.blog/latest/, https://github.blog/changelog/, and
https://awesome-copilot.github.com/workflows/ with `web_fetch`.

Identify recent, verifiable updates that are useful to developers and fit
Mona's editorial notes. Keep summaries short and practical, cite each update
with its official source title and link, and avoid repeating content already
on the page. Do not invent details or include an item unless the source
supports it.

Edit only `site/content/github-info.md`. If either required file or source
cannot be read, use `report_incomplete`. If there are no useful, new, verified
updates, use `noop` with a brief reason.

When the page has meaningful changes, use the configured
`create_pull_request` safe output to open a reviewable PR for Mona. Summarize
the changes and link the official sources in the PR description. Never push
changes directly to `main` or use another write path.
