# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.7] - 2026-12-15

### Fixed

- Build Poetry projects, Rust crates that link OpenSSL, and the lunatic runtime ([#56](https://github.com/gotempsh/autopack/issues/56))
- **deps:** Update serde_json to 1.0.157+ for RUSTSEC-2026-0649/0650/0659

## [0.1.6] - 2026-10-30

### Added

- **node:** Serve webpack single-page apps as static sites

### CI

- **conformance:** Build and run the webpack-spa example

### Documentation

- **node:** Document the webpack helpers and tests

### Fixed

- **node:** Only serve a webpack build whose output is certain
- **node:** Treat a merged webpack config without output.path as unknown

## [0.1.5] - 2026-10-05

### Added

- **dockerfile:** Declare build arguments in the build step

### Fixed

- **cli:** Forward only operator-granted build arguments
- **php:** Disable the incompatible inherited health probe

## [0.1.4] - 2026-10-05

### Added

- Let an operator scope cache mounts per app
- **plan:** Declare variables to generate and data that must persist
- **providers:** Resolve manifest version ranges to the newest published image
- **node:** Build server frameworks' front ends and support webpack 4 on Node 17+
- **ruby:** Deploy Rails apps without manual setup
- **php:** Deploy Laravel and Symfony apps without manual setup
- **python:** Collect Django static files and flag its SQLite database
- **elixir:** Deploy Phoenix apps with generated secrets and without releases

### Build

- **deps:** Bump thiserror from 2.0.19 to 2.0.21
- **deps:** Bump clap from 4.6.5 to 4.6.7
- **deps:** Bump toml from 1.1.4+spec-1.1.0 to 1.1.6+spec-1.1.0
- **deps:** Bump indexmap from 2.14.0 to 2.14.2
- **deps:** Bump globset from 0.4.19 to 0.4.20

### Fixed

- **core:** Do not read files through links out of the source tree ([#35](https://github.com/gotempsh/autopack/issues/35))
- **node:** Persist pnpm 11 downloads and Next.js compiler cache
- **node:** Isolate compiler caches and cover workspace apps
- **node:** Keep workspace cache identities stable
- **compat:** Keep generated commands for a nixpacks "..." phase entry
- **apt:** Install packages on end-of-life Debian images and across releases
- **providers:** Separate migrations and honor database configuration
- **providers:** Cover release overrides and persistence edge cases
- **ruby:** Persist configured Disk storage roots
- **ruby:** Parse storage roots conservatively
- **core:** Confine source reads to retained directory handles
- **core:** Acquire roots without following replacement links
- **core:** Anchor acquisition and preserve file indexing limits
- **core:** Bound directory traversal independently of indexed files
- **cache:** Require stable project keys for app scoping
- **static:** Copy Caddy without its file capability
- **static:** Avoid configured Caddy step collisions

### Testing

- **cache:** Verify app scope in generated plans

## [0.1.3] - 2026-08-15

### Fixed

- **mise:** Retry transient installer downloads ([#24](https://github.com/gotempsh/autopack/issues/24))

## [0.1.2] - 2026-08-15

### CI

- **release:** Build the Intel macOS binary on Apple silicon ([#10](https://github.com/gotempsh/autopack/issues/10))

### Fixed

- **node:** Make Puppeteer and Playwright apps work at run time ([#11](https://github.com/gotempsh/autopack/issues/11))
- Harden plan generation against app-controlled strings ([#12](https://github.com/gotempsh/autopack/issues/12))
- Resolve libraries ldd reports as missing instead of dropping them ([#19](https://github.com/gotempsh/autopack/issues/19))
- **node:** Discover the browser's libraries instead of hardcoding them ([#20](https://github.com/gotempsh/autopack/issues/20))
- **python:** Support mise source-build fallback ([#22](https://github.com/gotempsh/autopack/issues/22))

## [0.1.1] - 2026-08-05

### Added

- Read nixpacks.toml and railpack.json in compatibility mode
- Support tasks — release, worker and other Procfile processes
- **node:** Ship only the pruned server for Next.js standalone output
- **brand:** Add the autopack logo

### Build

- **deps:** Bump toml from 0.8.23 to 1.1.4+spec-1.1.0 ([#5](https://github.com/gotempsh/autopack/issues/5))
- **deps:** Drop the unused sha2 dependency ([#7](https://github.com/gotempsh/autopack/issues/7))

### CI

- Inherit portable temps workflows, hooks, and contributor tooling ([#2](https://github.com/gotempsh/autopack/issues/2))
- **release:** Publish binaries on a tag pushed from main ([#6](https://github.com/gotempsh/autopack/issues/6))
- **release:** Take release notes from git-cliff, not GitHub ([#8](https://github.com/gotempsh/autopack/issues/8))

### Documentation

- Point examples at the public temps-examples corpus
- Drop the private-repository credentials note
- **brand:** Centre the README hero and add raster logo exports ([#3](https://github.com/gotempsh/autopack/issues/3))

### Fixed

- **package-manager:** Add ci support for pnpm 10 and 11+ ([#1](https://github.com/gotempsh/autopack/issues/1))

### Refactor

- **brand:** Open the box lid into a chevron

## [0.1.0] - 2026-08-01

### Added

- Autopack — build container images from source, no Dockerfile

### Documentation

- Document the library surface, and check the public starters corpus
- Lead with the library, not the CLI

<!-- generated by git-cliff -->
