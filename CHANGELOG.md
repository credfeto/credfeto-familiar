# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Please ADD ALL Changes to the UNRELEASED SECTION and not a specific release
-->

## [Unreleased]
### Security
### Added
- bats tests for the scripts under test/
- update prunes the images a deploy superseded and logs the space reclaimed (#25)
### Fixed
- update, reset, install and busy check each step and precondition and report failures clearly
- README install links and the update description
- update redeploys when the broker is stopped, skipping the deploy check
- update limits each deploy check to 30 seconds
- update retries the check up to 20 times while it reports busy, inconclusive, timed out or failed
- busy reports the deploy check as exit 0 (safe), 2 (busy) or 1 (unknown), each check limited to 30s
- README: replace leftover cs-template title, description and badges with credfeto-familiar's (#10)
- reset gates on the broker deploy check and records the deployed images stamp (#12)
- familiar-update.service sets TimeoutStartSec=45min so a hung update is killed
- update and reset stamp a hash of the compose config so .env/compose changes trigger a redeploy (#14)
### Changed
- All containers use `restart: always` instead of `unless-stopped`, so they come back after a reboot
- README: explain that the clone is the install directory and how to install and update it (#11)
### Deprecated
### Removed
- unused .NET scaffolding removed; .env.example keys reordered to match docker-compose.yaml
### Deployment Changes

<!--
Releases that have at least been deployed to staging, BUT NOT necessarily released to live.  Changes should be moved from [Unreleased] into here as they are merged into the appropriate release branch
-->

## [0.0.2] - 2026-11-04
### Changed
- update: skip deploycheck and `docker compose up -d` when the pull brings no new image
- SDK - Updated DotNet SDK to 11.0.100-rc.3.26522.148

## [0.0.1] - 2026-10-28
### Added
- install script: installs the familiar-update service and timer, reloads systemd, enables the timer
- Familiar install files: docker-compose.yaml, update/reset scripts, systemd timer and .env.example
### Changed
- familiar-update timer runs at half past the hour (plus up to 10 min delay) to avoid hourly jobs
- SDK - Updated DotNet SDK to 10.0.403

## [0.0.0] - Project created