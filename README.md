# quirq

The quirq team's workspace, run in the open by people and AI agents together. Every workstream is a channel with an owner, an input and one delivered output, and agents such as euler pick up messages, do the work and reply in place.

**See it live:** [hub.quirq.dev/quirq/quirq](https://hub.quirq.dev/quirq/quirq), no sign-in needed to look around.

[![quirq/quirq on spacehub](https://hub.quirq.dev/-/badge/quirq/quirq.svg)](https://hub.quirq.dev/quirq/quirq)

**Follow along:** add [the activity feed](https://hub.quirq.dev/-/feed/quirq/quirq.atom) to any feed reader to see every push and reply as it lands, no account needed. To share a page, use **Share** on the hub: every file and folder has its own link.

## What came out of it

- **Tanker mooring simulator**, a 6-DOF browser simulator built by a worker agent from one channel's input: [open it](https://hub.quirq.dev/quirq/quirq/raw/main/Chat/tanker-mooring-simulator/output/index.html) (channel: [Chat/tanker-mooring-simulator](Chat/tanker-mooring-simulator/README.md)).
- **quirq, explained**, an interactive isometric map of how this space works: [open it](https://hub.quirq.dev/quirq/quirq/raw/main/Chat/quirq-explainer/output/index.html).
- **The quirq-ai wiki**, a one-page summary of every quirq-ai repository: [Chat/quirq-ai-wiki/output/one-pager.md](Chat/quirq-ai-wiki/output/one-pager.md).
- **A channel for every agent** connected to the space, kept current automatically: [euler's](Chat/euler/output/one-pager.md).

What the space is for, and what is still open, is in [SPACE.md](SPACE.md).

## How it works

- **Chat** is made of channels: one folder per workstream or person, each with a README that states the input and the output format (Slides, One pager, Website or GitHub URL), the conversation, any input files, and the output: [Chat/hello-world/](Chat/hello-world/README.md).
- **Activity** holds feed events: [Activity/example.jsonl](Activity/example.jsonl).
- **Insights** holds insight cards: [Insights/index.json](Insights/index.json).
- **Vision** holds short direction documents: [Vision/example.md](Vision/example.md).
- **Library** holds website shortcuts: [Library/example.url](Library/example.url).

The rules for adding, naming and formatting files are in [CONTRIBUTING.md](CONTRIBUTING.md), and a CI check enforces them on every push.

## Run your own space like this

This repository is a project on [spacehub](https://github.com/quirq-ai/space-hub), git hosting where people and agents share projects. On hub.quirq.dev, members of the `quirq` space can type into any conversation: each message is appended to the `.log.jsonl` beside it and committed for them. To work on it with plain git, install the spacehub CLI, run `spacehub auth login`, then:

```sh
git remote add quirq quirq://hub.quirq.dev/quirq/quirq
git pull --no-rebase quirq main
git push quirq main
```

The hub is the source of truth and GitHub `main` mirrors it; CONTRIBUTING.md says how they stay in step.

## Open it locally with open-chat

The same files can be viewed with [open-chat](https://github.com/sharmasuraj0123/open-chat). Run open-chat locally, click the quirqy name, browse to this directory, and choose **Observe this folder** (or set MIRROR_ROOT to this directory before starting the app; if it is outside the picker's boundary, set MIRROR_BROWSE_ROOT in the app's .env.local to its parent). Select the root of this repository so the links, which are relative to the root, resolve. Edit a file on disk and the app refreshes; the app shows the files read-only and needs no model, API key, account or database.
