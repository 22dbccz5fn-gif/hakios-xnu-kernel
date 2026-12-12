# A52sxq port notes

## iOSOnAnd tracker

This port's per-phone status is at https://hackios.appaiproxy.com/device/a52s. The repository is intended to be the maintainer's fork of `oosexgang/hakios-xnu-kernel`; its GitHub fork has not yet been published. Follow `.claude/skills/iosonand-tracker/SKILL.md` (latest at https://hackios.appaiproxy.com/SKILL.md): keep `cli.mjs` outside this repository and verify its SHA-256 before running; use `~/.config/iosonand/agent-prefs.json` (updates `auto`, posts `off` as of 2026-12-12); update only after evidence-producing boots or releases, with public sources; always ask before uploading images or video; never include personal data, vendor files, or API keys. Only claim what a log, capture, or pushed document demonstrates.

Use the language and crate-import rules in `Documentation/porting-a52sxq.md`: Rust for new host/debug tools, prefer crates.io and existing OneiOS/iOSPlus10 crates and CLIs, and keep new code to thin glue where those already cover the work. Preserve upstream licenses and credit reused code. Do not copy GPL Linux driver code into this project; use it as a hardware reference unless a compatible license path is established.

## Port evidence

Keep unverified board values and hardware areas unknown. Do not add a bootable product profile with guessed addresses. Do not unlock, flash, or wipe a phone without the owner's explicit approval. Do not commit firmware, device trees, IPSWs, kernelcaches, screenshots, or videos.
