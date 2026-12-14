# A52sxq port notes

## iOSOnAnd tracker

This port's per-phone status is at https://hackios.appaiproxy.com/device/a52s. The public fork is `22dbccz5fn-gif/hakios-xnu-kernel`, branch `a52sxq-port`, based on `oosexgang/hakios-xnu-kernel`. Follow `.claude/skills/iosonand-tracker/SKILL.md` (latest at https://hackios.appaiproxy.com/SKILL.md): keep `cli.mjs` outside this repository and verify its SHA-256 before running; use `~/.config/iosonand/agent-prefs.json` (updates `auto`, posts `off` as of 2026-12-12); update after evidence-producing boots or releases, with public sources; always ask before uploading images or video; never include personal data, vendor files, or API keys. Only claim what a log, capture, or pushed document demonstrates.

Use the language and crate-import rules in `Documentation/porting-a52sxq.md`: Rust for new host/debug tools, prefer crates.io and existing OneiOS/iOSPlus10 crates and CLIs, and keep new code to thin glue where those already cover the work. Preserve upstream licenses and credit reused code. Do not copy GPL Linux driver code into this project; use it as a hardware reference unless a compatible license path is established.

## Build state

Rust/Cargo and the OneiOS/iOSPlus10 CLIs are installed on the current host. An arm64 XNU development kernel with the local A52s board table has built; the package and kernel output remain ignored local artifacts, and the result is not handset-tested. The generic loader compiles with an iPhone identity and local iOS root/system images have been assembled, but there is no A52s UEFI board profile or boot result. See `Documentation/porting-a52sxq.md` for limits and hashes.

## Port evidence

Keep unverified board values and hardware areas unknown. Do not add a bootable product profile with guessed addresses. Do not unlock, flash, or wipe a phone without the owner's explicit approval. Do not commit firmware, device trees, IPSWs, kernelcaches, screenshots, or videos.

## Boot-chain safety

The phone has a Windows partition. Any UEFI flow for this port must launch only the explicitly staged A52s iOS payload and must never auto-select, chainload, or fall back to a Windows boot entry or Windows partition. Do not use generic UEFI boot-order discovery for this port. Keep Windows out of the boot path; only read/write a separately identified Darwin image location after its bounds are verified. No phone boot, flash, wipe, or partition access is authorized by this rule.
