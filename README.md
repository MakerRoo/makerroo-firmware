# makerroo-firmware

MakerRoo's firmware host, served by GitHub Pages at
**https://firmware.makerroo.com.au**. Devices check here for firmware
updates. Each product has its own top-level folder: SwitchRoo's is
`/switch/`.

This repo holds only built files: update manifests and the `.bin` images
they name. It has no source code. SwitchRoo's firmware source is published
in [MakerRoo/switchroo-firmware](https://github.com/MakerRoo/switchroo-firmware)
(not public yet), and the user docs are at https://docs.makerroo.com.au.

## The URL every SwitchRoo polls

Every SwitchRoo has this URL compiled into its `update` entity, and it can't
be changed after the unit ships:

    https://firmware.makerroo.com.au/switch/<board>/manifest.json

A unit that never gets updated keeps polling this URL as long as it runs.
Whatever serves `firmware.makerroo.com.au` must keep serving `/switch/` at
the same paths. The domain is ours, so moving off GitHub Pages later only
needs a DNS change, and no unit notices.

## Layout

    CNAME                 firmware.makerroo.com.au (GitHub Pages custom domain)
    .nojekyll             serve files as-is, no Jekyll build
    index.html            a one-line page pointing to the docs (noindex)
    robots.txt            Disallow: /
    switch/<board>/
      manifest.json                          the newest release for this board
      switchroo-<board>-<version>.ota.bin    OTA image (the manifest's `ota`)
      switchroo-<board>-<version>.factory.bin  full flash image (the manifest's `parts`)

`<board>` is the board slug, plus `-mw` for radar images, e.g.
`sr-v0-6-0` and `sr-v0-6-0-mw` (the v0.6.0 review units).

The manifest names its `.bin` files by relative path, and the device
resolves them against the manifest URL. It is both the manifest that
ESPHome's `update: platform: http_request` reads (`version`, `ota.path`,
`ota.md5`) and an ESP Web Tools manifest (`parts`).

## Publishing a SwitchRoo release

1. In makerroo-switch-firmware, check out the release tag (e.g. `v0.1.0`).
   Never build from an untagged commit. Use a clean worktree so no
   uncommitted change gets into the image.
2. Run its release tool with `--out` pointing at this repo's checkout:

       ESPHOME=<path to esphome> tools/factory_release.py \
         --out <path to this repo> \
         staging/factory/<config>.yaml [...]

   `ESPHOME` must name the esphome binary itself (e.g. the one in your
   ESPHome virtualenv's `bin/`); a shell alias won't work. It builds into
   `staging/factory/.esphome/build/`, compiles each factory config, and
   writes `switch/<board>/`: a new `manifest.json` and the new version's
   `.bin` files. Earlier `.bin` files
   stay where they are.
3. Check each manifest: it is valid JSON, `version` is the release, and
   `builds[0].ota.md5` matches the `.ota.bin` it names
   (`md5 -q switch/<board>/<file>.ota.bin`).
4. Commit, with the source tag in the message.
5. Push to `main` only with Sam's OK. Pages deploys within a minute or two,
   and every unit in the field is then offered the new version on its next
   daily check.
6. Verify the live site:

       curl -sI https://firmware.makerroo.com.au/switch/<board>/manifest.json   # 200, application/json
       curl -s  https://firmware.makerroo.com.au/switch/<board>/<file>.ota.bin | md5   # matches the manifest

Later, switchroo-firmware's release workflow will commit here directly.
The rules below still apply to it.

## Rules

- **Pushing to `main` publishes to every unit in the field.** Push only with
  Sam's OK.
- **Never move, rename or delete anything under `/switch/`** once a unit has
  shipped with that URL. A board's folder only ever gets a new manifest and
  new `.bin` files.
- **Only files written by makerroo-switch-firmware's
  `tools/factory_release.py` go under `/switch/`.** No source, no secrets, no
  hand edits to manifests.
- **Keep old `.bin` files** if any manifest a unit might still hold refers
  to them.
