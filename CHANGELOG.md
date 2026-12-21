# Changelog for Stronger Mobs Below 1.21.1 for Neoforge.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2026-12-20

### Fixed
- the config loading no longer fails when the config has no file path (synced from a server), as in Stronger Mobs Below 1.0.1.

### Changed
- Requires GottschCore 2.7.0 or newer (GottschCore's version format changed from `1.21.1-2.x.x` to `2.x.x`, which older range checks rejected).
- Requires Enemy Echelons API (Server) 1.0.1 or newer.

## [1.0.0] - 2025-08-08

Initial Release of Stronger Mobs Below - Server

## Changed
- server-side version.
- renamed from Enemy Echelons (Enemy Echelons is now only an API).
- uses Enemy Echelons API for core functionality.
- config files use the name "smb-xxx.toml"