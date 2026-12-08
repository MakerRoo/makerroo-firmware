# makerroo-firmware: notes for Claude

> **Company-wide context** (the business, every MakerRoo repo, Notion, the
> guardrails and approval gates) is `AGENT-CONTEXT.md` in the private
> `MakerRoo/hq` repo. In Sam's MakerRoo workspace it loads on its own, as the
> "MakerRoo: master context for agents" file. If that isn't already in your
> context (a Conductor worktree, a cloud agent), read it before you start:
> `gh api repos/MakerRoo/hq/contents/AGENT-CONTEXT.md -H 'Accept: application/vnd.github.raw'`

This repo is MakerRoo's public firmware host. GitHub Pages serves `main` at
`firmware.makerroo.com.au`; each product has its own top-level folder, and
every SwitchRoo polls `/switch/<board>/manifest.json` here for updates. It
holds only built files: source is in MakerRoo/switchroo-firmware. Keep the
root generic (not SwitchRoo-only).
The layout and how to publish are in [README.md](README.md).

## Rules

- **Pushing to `main` publishes to every unit in the field.** Push only with
  Sam's OK.
- **Never move, rename or delete anything under `/switch/`** once a unit
  ships with that URL. A board's folder only ever gets a new manifest and
  new `.bin` files.
- **Only files written by makerroo-switch-firmware's
  `tools/factory_release.py` go under `/switch/`.** No source, no secrets,
  no hand edits to manifests. Build only from a tagged commit.
- **Keep old `.bin` files** if any manifest a unit might still hold refers
  to them.
- **Leave `CNAME`, `.nojekyll` and `robots.txt` alone.** Without `CNAME`,
  Pages drops the custom domain, and every unit's update check fails.
- **Git flow:** commit to `main`; push only with Sam's OK. Track work in
  Notion Agent Work with Repo = makerroo-firmware.
