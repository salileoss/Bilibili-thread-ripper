# BTR West Coast changelog

Fork releases are recorded here. Original project release notes remain in [CHANGELOG.md](CHANGELOG.md).

## [Unreleased]

- Request maintainer reviews for blocked upstream updates, with deduplicated GitHub email notifications and assigned issue alerts when conflicts prevent a PR.
- Keep upstream and fork release histories separate so upstream release notes merge without recurring fork insertions.
- Explicitly run candidate CI and publication when using the built-in GitHub token for guarded auto-merging.

## [2026.12.9.1] - 2026-12-09

### BTR West Coast upstream update

- Integrate [upstream 2026.12.9.1](https://github.com/MrTangLuyao/Bilibili-thread-ripper/releases/tag/2026.12.9.1) (4509919cced95b22bfb79cad36e70f1647fe005f).
- Switch manual and automatic video quality in full takeover while keeping the audio track and playback position. Smooth switching is enabled by default and can be disabled in Advanced settings.
- Preserve West Coast Auto CDN routing, saved settings, and optional progressive appending.

## [2026.12.4.1] - 2026-12-04

### BTR West Coast upstream update

- Integrate [upstream 2026.12.1.1](https://github.com/MrTangLuyao/Bilibili-thread-ripper/releases/tag/2026.12.1.1) (`8e7e7e6244e24076f4b50d8a699f7e8444010acb`).
- Cache previously downloaded media in compatibility mode for backward seeks, disable peer-to-peer fetching during compatibility acceleration, and accelerate live replay segments.
- Fix Safari Userscripts page injection and synchronize settings and playback statistics with embedded live players.
- Preserve West Coast Auto CDN routing, saved settings, and the fork's update URLs and reviewed release workflow.

## [2026.11.15.1] - 2026-11-15

### BTR West Coast upstream update

- Integrate [upstream 2026.11.15.1](https://github.com/MrTangLuyao/Bilibili-thread-ripper/releases/tag/2026.11.15.1) (ef014b27098bbdc431000c1b80d6db0405e305a5).
- Add an audio acceleration switch, an automatic quality ceiling and an independent BTR statistics panel with download, buffer, thread and CDN graphs.
- Adopt the updated settings layout and help text while preserving West Coast Auto CDN routing, optional progressive appending, conservative buffering defaults, saved settings and fork update URLs.
- Resolve source and diagnostic-test conflicts and regenerate both userscripts from the merged source.
- Fix saving and reloading the progressive appending switch, and keep its help bubble inside the redesigned panel.

## [2026.11.13.1] - 2026-11-13

### BTR West Coast upstream update

- Integrate [upstream 2026.11.13.1](https://github.com/MrTangLuyao/Bilibili-thread-ripper/releases/tag/2026.11.13.1) (c3451e4710a6d3e0ee868cd4f456a78639635593).
- Adapt automatic quality to measured download speed and upcoming video bitrate, retain the manual quality when returning to Auto, and accelerate compatible playback addresses supplied by other scripts.
- Preserve West Coast Auto CDN routing, playback-rate-aware demand estimates, conservative buffering defaults, optional progressive appending, saved settings and fork update URLs.
- Resolve the playback demand-estimator conflict and regenerate both userscripts from the merged source.

## [2026.11.10.1] - 2026-11-10

### BTR West Coast upstream update

- Integrate [upstream 2026.11.10.1](https://github.com/MrTangLuyao/Bilibili-thread-ripper/releases/tag/2026.11.10.1) (129dac7b8648df01118ec839df46d064867c81a9).
- Fix playback stalling at startup, source-switch recovery, automatic quality selection and blocking unwanted international-site redirects.
- Replace the retired debug controls and page notices with the upstream diagnostic report and media event history.
- Retain West Coast Auto CDN routing, saved settings, conservative buffer defaults, optional progressive appending and fork update URLs.
- Resolve source and test conflicts and regenerate both userscripts from the merged source.

## [2026.11.4.1] - 2026-11-04

### BTR West Coast upstream update

- Integrate [upstream 2026.11.3.1](https://github.com/MrTangLuyao/Bilibili-thread-ripper/releases/tag/2026.11.3.1) (e409a42cbec60d4ceb430dc53d8a7942e07c1d31).
- Settings reopen on the main page, with Network selected when entering advanced settings.
- Retain West Coast adaptive routing, conservative buffering defaults, saved settings and fork update URLs.
- Preserve both upstream and fork release history while resolving the changelog conflict.

## [2026.11.2.1] - 2026-11-02

### BTR West Coast fork

- Independent Tampermonkey identity and stable/Canary updates from `salileoss/Bilibili-thread-ripper`.
- New installations default to Auto CDN selection across original, overseas and mainland routes; explicit manual/custom selections remain available.
- Latency-aware route ranking, bounded exploration, and short-lived host priors shared across tracks/videos.
- Useful-delivery and playback interruption diagnostics, stricter concurrency trial gains and conservative downward trials.
- Playback-rate-aware safety buffers and upcoming-segment demand estimates; same-quality codec capability checks respect explicit preferences.
- Optional low-buffer progressive appending, disabled by default, plus validated route probes and serial browser benchmarks.

### 修复

- 全接管下，断网后交回 B 站、B 站也恢复失败时，自动重新接管会从头播放（@KeWu5678，#62）。现在保留断网前的位置；B 站已经恢复播放时，使用它当前的进度。
