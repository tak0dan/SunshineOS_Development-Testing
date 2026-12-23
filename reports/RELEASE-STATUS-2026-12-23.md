# Release status and how to help, 2026-12-23

This is the place where the maintainer and other developers exchange test results for the next Sunshine OS release. Follow the rules in the [pull request policy](https://github.com/tak0dan/.github) (tests, compatibility, integration; English, Ukrainian, Spanish and French are welcome).

## Goal

A published ISO in all four compression formats (standard zstd 15, compact 22, performance 11, alpha 1) that competes with EndeavourOS, CachyOS and Garuda. The factual gap analysis is in `docs/COMPETITION.md` of `tak0dan/SunshineOS`.

## What is on `main` of SunshineOS (not yet in a published ISO)

| Area | State |
|---|---|
| `sunshine-migration` 0.1.0 | move between suns, compose a system from add-ons, change only the look (own repo `tak0dan/sunshine-migration`) |
| `sunshine-health` 2.0 | independent rewrite: 68 checks, each with reasoning, filesystem checks and repairs, `sunshine-doctor` runs health before and after |
| Offline installation | Arch-based suns install from the image; the network is used when it exists |
| Installer | Btrfs first, kernel choice, CachyOS optimised repos option, Gaming option |
| Tools look | one shared style for the `sunshine-*` tools |
| Localisation | Ukrainian, Spanish, French for tools, installer data, READMEs and sites |
| Temple, Midra, Priorus, Eirwen | previews: install paths exist, broad testing is missing |

## What needs testers

1. Real hardware: live boot, install, drivers, suspend, on the laptops and desktops you have. Report the model, GPU and what happened.
2. Installer click-through: Btrfs and ext4, encrypted and plain, UEFI and BIOS, offline and online, each sun.
3. Upgrade of an existing installation to the new `sunshine-base`.
4. Filesystem checks of `sunshine-health` on real Btrfs, ext4 and XFS volumes (a scrub that repairs a bad copy, real defragmentation). These ran only on stubs and small images so far.
5. Translations: native-speaker review of Ukrainian, Spanish and French text.

## Known open items

- The privileged-container tests of the mounted filesystem checks have not run.
- The patched installer page (apps `needs` support) has not been built into Calamares yet.
- Two `test_boot_menus` tests fail on a clean `main` (a fake LUKS container).
- Secure Boot is not supported; the installer offers GRUB only.

## How to report

Open an issue in this repository with the template (version and sun, firmware and file system, what happened, output of `sunshine-doctor` or `sunshine-health` with personal data removed). Attach logs under `logs/`, screenshots under `evidence/screenshots/`. Never post passwords, keys, tokens or personal data.
