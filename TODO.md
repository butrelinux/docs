# butrelinux polyrepo — analysis

Analyzed 2026-11-28 against the local multi-repo checkout

---

## 1. Highest-impact

### H1 — `enable-extras` reads the wrong image-info path; NVIDIA support silently off
`butrelinux/files/system/usr/bin/enable-extras:20`

```bash
readonly IMAGE_INFO="/usr/share/ublue-os/image-info.json"
```

Nothing in this image ever writes that file. The `image-info` module writes
`/usr/share/butrelinux/image-info.json` (`modules/modules/image-info/image-info.sh:53-55`), as do
`files/system/usr/bin/image-info.sh:4` and `.github/tests/test.sh:62`. So `nvidia_enabled()`
(lines 304-311) always short-circuits on `[[ -r "$IMAGE_INFO" ]] || return 1`, and the `--nvidia`
distrobox flag (lines 330-333) is never passed. GPU acceleration inside the extras container is
missing on every `-nvidia` variant, with no error surfaced.
**Fix:** one-line path correction; better, share a single constant with `image-info.sh`.

### H2 — `custom-kernel.sh` has dead error guards and a destructive replacement path
`modules/modules/custom-kernel/custom-kernel.sh:18` uses `set -eu` **without `-o pipefail`**.

- `STOCK_VERSION=$(rpm -q ... | sort -V | tail) || exit 1` (596) and the `KERNEL_VERSION` twin (652)
  can never fire — `tail` exits 0 even when `rpm` fails, so empty version strings flow downstream.
- `dnf -y remove kernel*` then `rm -rf /usr/lib/modules/*` (580-588) is a point of no return *before*
  the replacement kernel installs; the EXIT trap then runs `dnf remove` against a half-destroyed tree.
- `rpm -ivh --nodeps` (719) for kmods bypasses all dependency resolution.
- `restore_kernel_install_hooks` ends its loop with `[ -f "${_f}.bak" ] && mv ...` (283-290), which
  returns 1 when the hook never existed — under `set -e` that kills the script at the call site (683).

At 1004 lines this is the single riskiest script in the estate, and the repo's own README calls it
"overgrown". The design is otherwise genuinely careful (rpmdb snapshot + EXIT-trap cleanup, sbsign +
`sbverify` + sha check, single-kernel final assertion), so the fix is mechanical, not architectural.

### H3 — Four different cosign keys, one documented trust anchor
```
butrelinux          44E822F6E9AA306E…
lab                 B3903A5D275912B1…
modules             899F5B763A418C9F…
bluebuild-template  B0D921D59731E4C2…
```
`butrelinux/README.md:42-51` documents key rotation causing `ASN.1 invalid signature` failures and
recovery by hand-curling a new key into `/etc/pki/containers/`, closing with "I hope to have a system
in place to automate this". Meanwhile `--enforce-container-sigpolicy` is baked into the installer
(`boot/ks-base.cfg:16`), so a rotation bricks upgrades for existing hosts. `bluebuild-template` ships
the *maintainer's own* public key, so forks that skip key rotation inherit broken verification.

### H4 — `docs/` describes code that no longer exists, and paths that never resolve
`docs` froze at `eea08a4` (2026-11-06). butrelinux commit `ce78444` (2026-11-16, "add systemd-container,
deprecate dcli-bootc") then removed the `fedora-rpm`/`dcli-bootc` COPR block. Today:

- `docs/architecture.md:39,83,87`, `docs/operations.md:51`, `docs/repository-map.md:11` all describe a
  live `fedora-rpm`/COPR flow. `grep -i 'fedora-rpm|dcli|copr'` across `butrelinux/recipes` → **zero hits**.
- `modules/modules/fedora-rpm/` is still built and published, with `dcli-bootc` in its `module.yml` example,
  and `modules/.github/CODEOWNERS` still claims it. Orphaned provider, silent removal.
- `docs/development.md:11` says `blue-build/github-action@v1.13`; `butrelinux/.github/workflows/build.yml:33`
  is `@v1.14` (bumped `4e50a4e`, 11-13).
- `docs/development.md:67` references `lab/modules/<name>/` — no such directory in `lab`.
- `docs/repository-map.md:3,25` and `architecture.md:77,97` use monorepo "archive-root" paths
  (`butrelinux/…`, `modules/modules/…`, `lab/`) that **404 as published**; they only resolve in this
  local multi-repo checkout.

The docs are honest about themselves (`docs/README.md:15-18`: "generated using AI … this repository is a
hallucination"), and most claims *do* check out — fragment order, nix settings, fonts/kargs, clean-repos
allowlist, kickstart flags, SELinux priority 300, the kernel matrix, initramfs path, the one-vmlinuz
assertion, the NVIDIA module list, cron schedules, SSH timeout, `go.sh` modes. The problem is drift,
not fabrication: ~20 butrelinux commits since 11-06 touched docs-referenced paths, and nothing
links docs to code.

### H5 — CI scaffolding is triplicated and already diverging
Byte-for-byte comparison of `butrelinux/.github` vs `lab/.github`:

| File | Result |
|---|---|
| `tests/test.sh` | identical (3532 B) |
| `tests/config.toml.in` | identical (151 B) |
| `dependabot.yml` | identical (213 B) |
| `workflows/auto-retry.yml` | 2 differing lines |
| `workflows/build.yml` | 8 differing lines |
| `workflows/image-tests.yml` | **214 differing lines** |
| `cosign.pub` | different key |

`bluebuild-template` is a third independent copy of the upstream scaffold. And `butrelinux` has a git
remote named `upstream` pointing at `butrelinux/lab` — backwards lineage that will mislead the next
contributor:

```
origin    https://github.com/butrelinux/butrelinux.git
upstream  https://github.com/butrelinux/lab.git
```

### H6 — The variant list is hand-maintained in at least seven places
`recipes/*.yml` (7 files) · `build.yml:22-29` · `image-tests.yml:45-52` (with the comment at `:54`
admitting the duplication) · the inline Python list at `image-tests.yml:353-361` · `build-iso.yml:18`
(`IMAGES`) · `build-iso.yml:230` (boot-test matrix) · `butrelinux.github.io/script.js:3-6` · the table in
`docs/kernels.md`. All agree today. The only sync mechanism is a manual checklist in
`docs/repository-map.md:27-38`. A missed entry yields an untested variant or a GRUB menu entry pointing
at a kickstart that isn't in the ISO.

---

## 2. Medium

**M1 — No build or test feedback on PRs.** No workflow in `butrelinux` triggers on `push` or
`pull_request`; `pr_event_number` at `build.yml:38` is vestigial. Feedback arrives on the weekly
schedule at the earliest. Also `concurrency` collapses to one slot per branch with
`cancel-in-progress: true`, so a manual dispatch cancels an in-flight scheduled run.

**M2 — The ISO boot test never exercises GRUB or a completed install.** `build-iso.yml:270-272` boots
with QEMU `-kernel pxeboot/vmlinuz -initrd pxeboot/initrd.img` and hand-written append args, bypassing
the bootloader. The generated `grub.cfg` is validated only by text diff (`:194-208`). Pass/fail greps
for panic markers or `dracut:|Starting installer|anaconda|Reached target .*Network` (`:287-296`) — this
proves the payload unpacks, not that kickstart parses, that `ostreecontainer` can pull from ghcr, or
that the installed system boots. Non-124 QEMU exits are logged as warnings only (`:280-282`).
Related: `boot/grub.cfg:3` is `set timeout=-1`, which waits forever — an unattended boot that *does*
reach GRUB hangs.

**M3 — Modules consumed at floating `:latest`, signed but never verified.** Every recipe uses
`source: ghcr.io/butrelinux/modules` with no digest or tag (`recipes/ml.yml:11-18`,
`recipes/lto-nvidia.yml:11-19`, `recipes/common/nix.yml:2-3`, `recipes/common/end.yml:35-36`). The
modules repo signs its images with cosign, but the consumer never verifies. Stacked with
`latest`-scraped NVIDIA drivers (`custom-kernel.sh:794-812`, no checksum — unlike `nix.sh`, which does
`sha256sum -c`), rolling COPR/ELRepo kernels, and `image-builder-cli:latest` in CI, builds are
non-reproducible by construction.

**M4 — Runtime utilities depend on packages no recipe installs.** `recipes/common/dnf.yml` (149 lines)
never lists `jq`, `whiptail`, `fastfetch`, or `python3-rpm`, yet `bfetch` (`:9`), `image-info.sh` (`:5-6`),
`enable-extras` (hard requirement checks `:549-559`), `dnf-compare` (`import rpm`, `:28`) and the
fastfetch `command` module all need them. Working today on transitive closure; one upstream packaging
change breaks the branding UX.

**M5 — Supply-chain surface.** `enable-extras:262-265,463-465` adds the Fyra Labs Terra repo with
`--nogpgcheck`. All Actions are pinned to mutable major tags (`checkout@v7`, `upload-artifact@v7`,
`download-artifact@v8`, `action-gh-release@v3`), except in the `modules` repo, which is fully SHA-pinned
with top-level `permissions: {}` — that repo's hygiene is the best in the estate and worth back-porting.

**M6 — SecureBoot signing is implemented, shipped, and never used.** `custom-kernel.sh:524-553`
embeds the **MOK password in a 0644 systemd unit** in the image; `module.yml:12-15`'s example uses the
default password `BlueBuild`. No butrelinux recipe enables a `sign:` block, so this is untested code
exposed as public API with a world-readable secret in it.

**M7 — SDDM overlay mounts depend on lowerdirs this repo doesn't provide.**
`usr-share-sddm-{faces,themes}.mount:10` use `lowerdir=/usr/share/sddm/{faces,themes}`; the repo ships
nothing under `/usr/share/sddm`, so those dirs exist only if an RPM creates them (`faces` is not
guaranteed). Enabled unconditionally at `recipes/common/end.yml:17-18`. Also
`recipes/common/bootstrap.yml:7-10` creates the same dirs `root:root` while
`tmpfiles.d/sddm-var-overlay.conf:2-6` owns them `sddm:sddm`.

**M8 — Smaller module-level defects.** `clean-repos.sh:19` interpolates repo IDs unescaped into a sed
range regex and only scans `/etc/yum.repos.d` (while `custom-kernel.sh` separately handles
`/etc/distro.repos.d`); `fedora-rpm.sh:24` names the repo file from the URL basename (breaks on query
strings) and removes it only on success, so failed builds leave foreign repos enabled;
`image-info.sh:70-88` interpolates config values into `sed` without escaping `|`/`&`, and only patches
keys that already exist, so `VENDOR_NAME`/`DOCUMENTATION_URL` can silently no-op;
`nix.sh:160-193`'s determinate branch curls an installer with no checksum (the README says to avoid it).

**M9 — Dead upstream workflow in `modules`.** `trigger-rebuilds.yml:22` is gated
`if: github.repository == 'blue-build/modules'` — never runs in the fork — and references files the fork
deleted. None of the five custom modules has a `.tsp` typespec schema, so the custom recipe fields
(`kernel`, `initramfs`, `nvidia`, `mok-password`) validate against nothing.

**M10 — Tests are informational, not a gate.** `.github/tests/test.sh` probes os-release, kernel,
`systemctl is-system-running`, Plasma/Mesa/NVIDIA versions, but every version probe is `|| true`; there
is no assertion on any value. It also stops/disables `nvidia-*` units before reporting systemd state
(`:49-56`) because runners have no GPU. It additionally sleeps a flat `sleep 360` (`test.sh:37`) in each
of 7 variant jobs.

**M11 — Download channel mismatch.** `README.md:9-10` makes SourceForge the primary download;
`build-iso.yml:310-329` only creates a GitHub Release; `butrelinux.github.io/index.html:33,99` links only
GitHub Releases. SourceForge publishing is manual and untracked, so the advertised channel can go stale.

**M12 — Licensing gaps.** `butrelinux` is Apache-2.0 while shipping a 2.09 MB wallpaper, a Plymouth
watermark, and four 24-27 KB anime-derived ANSI logos (`files/system/usr/share/butrelinux/symbols/*`)
with no NOTICE or per-asset license statement. Across the estate: Apache-2.0 (`butrelinux`, `modules`,
`bluebuild-template`, site), MIT (`local-test`), **no LICENSE** in `lab`, `docs`, or `.github`.

---

## 3. Low

- `butrelinux/AGENTS.md` is a single line: "fuck off". It is auto-loaded as instructions by coding agents —
  replace it with real instructions (read only, do not attempt to merge a PR or commit to these repositories, static analysis only, provide guidance for a would-be contributor) as coding agents just skip this now
- `files/system/etc/skel/.config/kwinrc:2-8` carries a live session's desktop UUID and tiling layout;
  `kdeglobals:137` carries a captured `ColorSchemeHash`. `ksplashrc:2` still selects
  `org.fedoraproject.fedoradark.desktop` and `kdedefaults/package` says `org.fedoraproject.fedora.desktop`
  — Fedora boot splash in a rebranded image. `.config/kdeglobals:136` sets BreezeDark while
  `kdedefaults/kdeglobals:2` sets BreezeLight; since kdedefaults seeds only when the user file is absent,
  the kdedefaults copy is dead code.
- `recipes/common/dnf.yml:5` removes `linux-firmware` and `:28` reinstalls it in the same module — churn,
  not size reduction.
- `end.yml:27-28` masks `bootc-fetch-apply-updates.service/.timer`, so images never self-update; updates
  happen only via the aliases in `etc/profile.d/10-butrelinux-alias.sh:5-6`. Deliberate, but documented
  nowhere in the product repo. `end.yml` also masks `system-flatpak-setup.timer` while
  `flatpak-kcm` and `plasma-discover-flatpak` are installed (`dnf.yml:117,147`).
- `.gitattributes:3` sets `.github/** merge=ours` — inert in CI, don't rely on it as protection.
- `custom-kernel.sh:214` lists `kernel-modules-extra` twice for hyperscale.
- `modules/constants.nu` declares 16 platforms (incl. mips64le, loong64, s390x) while the module content
  is effectively x86_64-only.
- `bluebuild-template/recipes/recipe.yml:4` is still `name: bluebuild-template` and its `image-info`
  variant is `my-personal-image`, despite commits titled "rename for butrelinux-personal"; its README
  still says "the Fedora version specified in recipe.yml", wrong for an EL10 base.
- `butrelinux.github.io/index.html:92` claims "built for x86_64-v3 architecture only" — no such flag
  exists anywhere in `butrelinux` or `modules`.
- `.github` org profile duplicates the butrelinux tagline verbatim, omits `modules`, `local-test`,
  `bluebuild-template` and the site, and provides no `community/` defaults — every repo carries its own
  CODEOWNERS (`butrelinux/.github/CODEOWNERS:1` is a single `* @butrejp`).
- `CONTRIBUTING.md:8` requires no trailing spaces; several recipes violate it
  (`recipes/lts.yml:13`, `recipes/lto.yml:10,19`, `recipes/common/nix.yml:4`, `recipes/common/dnf.yml:22`).
- `local-test/config.toml:6` has `password = "butrelinux"` in plaintext — intentional and documented,
  disposable VM only, but it's the kind of file that gets copied somewhere it shouldn't.

---

## 5. Recommended order of work

1. Fix `enable-extras:20` (H1). One line, fixes a user-visible feature.
2. Add `-o pipefail` to `custom-kernel.sh:18`, and fix the `[ -f ... ] && mv` loop terminator (H2).
3. Strip the MOK password from the shipped systemd unit, or gate the whole sign path out of the public
   module until it's tested (M6).
4. Consolidate shared CI: one reusable workflow or a sync source for `build.yml`, `image-tests.yml`,
   `auto-retry.yml`, `tests/test.sh`, `config.toml.in` across `butrelinux`/`lab`/`bluebuild-template`.
   Delete the backwards `upstream` remote in `butrelinux`. (H5)
5. Single source for the variant list — one repo variable or JSON matrix consumed by all four workflows. (H6)
6. Pin module inputs to digests and verify module signatures at consumption; pin `image-builder-cli`;
   SHA-pin Actions in the product repos the way `modules` already does. (H3/M5)
7. Rotate cosign deliberately: ship the new key in the image that introduces it, publish a key fingerprint,
   and stop shipping the maintainer's key in `bluebuild-template`. (H3)
8. Decide what `docs` is: either regenerate it from this multi-repo view with resolvable links and wire a
   link/path checker into CI, or archive it. As published, its paths 404. (H4)
9. Retire `modules/modules/fedora-rpm/` or document it as unused — it's still published and CODEOWNERed
   for a consumer that removed it.
10. Add explicit `jq`, `whiptail`, `fastfetch`, `python3-rpm` to `dnf.yml`; fix `grub.cfg` timeout; add a
    push/PR-gated build for at least one variant. (M4/M2/M1)
11. Replace `AGENTS.md`; add LICENSE to `lab`, `docs`, `.github`; add a NOTICE for bundled artwork.
