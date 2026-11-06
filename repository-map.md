# Repository map and change routing

The archive contains the production image repository in `butrelinux/`, the separately published BlueBuild module collection in `modules/`, and experimental material in `lab/`. Paths below are relative to the image repository (`butrelinux/`) unless otherwise noted.

| Path | Responsibility | Typical changes |
|---|---|---|
| `recipes/<variant>.yml` | Top-level BlueBuild recipe for one published image | Kernel choice, NVIDIA toggle, image identity |
| `recipes/common/common.yml` | Imports the shared recipe fragments, in execution order | Shared composition/order |
| `recipes/common/bootstrap.yml` | Runs SELinux/repository scripts and creates SDDM runtime directories | Build-time setup |
| `recipes/common/nix.yml` | Configures the published Nix module | Nix flavor, features, build users, trusted users |
| `recipes/common/dnf.yml` | Removes selected packages and installs the common RPM set, including the Fedora RPM module | Desktop/system packages and firmware |
| `recipes/common/files.yml` | Copies `files/system/` into the image and sets executable bits | Runtime files and utilities |
| `recipes/common/end.yml` | Fonts, service state, kernel args, repository cleanup, signing | Global finalization policy |
| `files/scripts/` | Build-time scripts called by `bootstrap.yml` | SELinux policy compilation, repository setup |
| `files/system/` | Files copied into the root filesystem | Shell helpers, fetch config, wallpaper, system defaults |
| `boot/ks-base.cfg` | Template used to generate one kickstart per ISO variant | Anaconda installation and bootc switch |
| `boot/grub.cfg` | GRUB menu template with `@MENU_ENTRIES@` insertion point | Installer menu behavior |
| `.github/workflows/build.yml` | Container image build/publish matrix | Recipe matrix, signing action settings |
| `.github/workflows/image-tests.yml` | QCOW2/VM smoke tests and report aggregation | Runtime checks, SSH, test artifacts |
| `.github/workflows/build-iso.yml` | ISO generation, installer-start tests, release pipeline | ISO variant list, bootloader patching, release |
| `.github/workflows/auto-retry.yml` | Retry failed BlueBuild runs | Retry policy and attempt limit |
| `.github/tests/` | CI guest blueprint template and remote test harness | Assertions and collected diagnostics |
| `cosign.pub` | Public key for image signature verification | Trust key rotation; keep synchronized with signing setup |

The separately published module source project is at archive-root `modules/modules/`. Recipes reference the published collection as `ghcr.io/butrelinux/modules`, not as local module directories. Changes to module implementations therefore need to be built/published by that project before image recipes use them.

## Variant change checklist

When adding, removing, or renaming a production variant, update these locations together:

1. Add/update `butrelinux/recipes/<variant>.yml`.
2. Update the `matrix.recipe` list in `butrelinux/.github/workflows/build.yml`.
3. Update the `matrix.variant` list and aggregation loops in `butrelinux/.github/workflows/image-tests.yml`.
4. Update the `IMAGES` variable and boot-test matrix in `butrelinux/.github/workflows/build-iso.yml`.
5. Confirm generated kickstarts use the matching `boot/ks-base.cfg` template.
6. Update the user-facing image table in `butrelinux/README.md` and `docs/kernels.md`.
7. Check any generated test/report logic for hard-coded variant lists.

The `lab/` tree is experimental and is not part of the seven-variant production matrix.
