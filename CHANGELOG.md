# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.1] - 2026-12-19

### Added

- Add the `utility` tag to the package metadata.

### Changed

- Update the client target to Minecraft Bedrock 26.60.5 and LeviLamina 26.60.14.
- Use LeviLamina's default package variant for client installation.
- Shorten the English and Simplified Chinese READMEs.

## [0.1.0]

### Added

- Add a LeviLamina 26.51.6 client mod for saving received Bedrock chunks.
- Add local start, save, stop and status commands.
- Write block palettes, biomes and block entities to an uncompressed LevelDB world.
- Add bounded background writes, separate dimension keys and session isolation.
- Add storage tests and an offline .mcworld packaging script.
- Configure air-only Overworld generation for undownloaded terrain.
- Retry the final capture when the write queue is full.
- Add English and Simplified Chinese documentation, contribution guidelines and dependency notices.

### Changed

- Coalesce subchunk loading notifications and limit normal tick capture with a time budget.
- Combine queued snapshots into synchronous LevelDB batches and drain only on queue pressure or final saves.
- Report snapshot write and batch counts in download status.
- Split the mod entry into `src/mod`, `src/hooks`, and `src/command`, and keep the session state in one place.
- Drive packaging from a single file list in `xmake.lua`, so `bin/WorldDL` is a complete release directory and the release job only archives it.
- Report the manifest and loader versions in the startup log instead of hardcoded strings.

### Fixed

- Remove the ordinary-mod dependency on the preloaded LeviLamina loader, which prevented WorldDL from loading. Keep the client loader requirement in tooth.json.
