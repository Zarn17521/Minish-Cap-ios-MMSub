# The Legend of Zelda: The Minish Cap — iOS MM Sub

Independent iOS port and full Burmese localization project based on the
[zeldaret/tmc](https://github.com/zeldaret/tmc) decompilation.

## Current status

- [x] Repository initialized.
- [x] USA baseline GitHub Actions workflow added.
- [ ] First baseline build validation.
- [ ] Dialogue/text extraction audit.
- [ ] Full Burmese translation dataset.
- [ ] Myanmar Unicode shaping and font integration.
- [ ] Native iOS runtime, rendering, audio and touch input.
- [ ] IPA packaging and on-device testing.

**Important:** The upstream decompilation is a work in progress and builds a
Game Boy Advance ROM. It is not an iOS app or an iOS-ready runtime. The iOS
engine/runtime port is a separate phase; this initial workflow only validates
the upstream baseline build.

## Translation goals

Translate all player-facing text: story dialogue, NPC dialogue, menus, items,
descriptions, prompts, hints and other in-game text. Preserve character and
place names in English unless a documented localization rule says otherwise.

Myanmar text must render as proper Unicode, including shaping, glyph coverage,
line wrapping and dialogue-box sizing. Square/tofu glyphs are a release blocker.

## Source and game assets

- Decompilation: https://github.com/zeldaret/tmc
- Upstream build instructions: https://github.com/zeldaret/tmc/blob/master/INSTALL.md

The upstream repository does not include the original game assets. A legally
obtained personal USA ROM dump is required. The expected USA revision SHA-1 is
`b4bd50e4131b027c334547b4524e2dbbd4227130`.

Do not commit ROMs, BIOS files, extracted copyrighted assets, signing
certificates or provisioning profiles to this repository.

## Run the baseline workflow

1. Open **Settings → Secrets and variables → Actions**.
2. Add a repository secret named `BASE_ROM_BASE64` containing the Base64
   encoding of your own USA ROM dump.
3. Open **Actions → Minish Cap USA Baseline Build → Run workflow**.
4. Check the SHA-1 verification and build logs.
5. The workflow uploads a one-day baseline artifact if the build succeeds.

The workflow clones the upstream source at its current `master` branch and
builds its custom USA target. It does not yet produce an IPA.

## Planned iOS architecture

The iOS port needs a native runtime integration layer for graphics, audio,
input, lifecycle and save data. The selected decompilation source alone does
not provide those iOS facilities. We will audit available platform code and
licenses before selecting or implementing the runtime layer.

## License and attribution

Preserve the upstream project's license and attribution when incorporating
its code. This repository does not distribute the original game or ROM data.
