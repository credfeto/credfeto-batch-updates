# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Please ADD ALL Changes to the UNRELEASED SECTION and not a specific release
-->

## [Unreleased]
### Security
- Firewall: proxies' Servers VLAN addresses no longer allowed; proxy-01/02 reached via DMZ VLAN only
- .NET SDK version check fetches releases-index.json via the dotnet package cache, not directly
- Updater images opt out of .NET telemetry and cloud metadata probes; egress rejects 169.254.169.254
- Firewall: proxies' DMZ VLAN addresses allowed alongside Servers VLAN ones, for a gradual move
- Host egress lockdown (`firewall/configure`, kept current by a timer); observe-only until enforced
- Pinned GitHub Actions in the Docker image build workflows to commit SHAs
### Added
- scripts/clear-nuget-cache empties every NuGet local folder so the next restore starts clean
- Updater containers are memory-capped: 80% of host RAM each (override: UPDATER_MEM_LIMIT)
- Validate GPG signing and SSH connectivity to GitHub at container startup (#48)
### Fixed
- egress takes a lock and uses a unique temp file, so concurrent runs no longer FileNotFoundError
- Egress firewall is one nftables table loaded atomically, so a killed reload can't cut the host
- Fixed stale ssh key ownership on host-provisioned dirs that blocked git clones after uid/gid pin
- optimise-git reports failed git steps and exits non-zero; remaining repositories still processed
- optimise-git no longer skips repos whose paths contain "cache"; only .cache directories excluded
- Updaters exit with an error when the tool update or pipeline fails (failed tool install ignored)
- Each updater deletes its own temp directory on exit, so they no longer pile up on /local/work
- Updaters run optimise-git at the start of every cycle, clearing stale git locks before updating
- optimise-git only optimises normal clones at owner/repo depth, not submodules/worktrees/mirrors
- optimise-git no longer optimises leftover git repositories in /local/work/tmp
- Weekly git optimisation marker no longer records the prior ISO week when a run straddles midnight
- Docker image build workflows read the workspace and env values from the environment in run bodies
- optimise-git fails when /local/work is missing or unreadable instead of reporting success
- optimise-git: fail fast when the weekly marker cannot be written
- Stop temporary directories piling up under /local/work/tmp in the updaters
- install, update and run scripts now fail when a command fails
- Set persist-credentials: false on repo-owned actions/checkout steps
- scripts/install-dotnet fails on find/sort/copy pipeline, mkdir, rm or cp errors (#78)
- setup-gpg: check the exit status of the initial commit.gpgsign config write (#77)
- setup-git: check git config failures and stop with a clear message
### Changed
- Push dev container images to ghcr.io/credfeto instead of the private registry; compose updated
- Each updater runs remote prune, reflog expire and gc at most weekly, on its own GIT_OPTIMIZE_DAY
- Weekly git optimisation is done once every repo was attempted, so one failure doesn't rerun all
- optimise-git processes repositories in parallel (concurrency of nproc / 2)
- optimise-git: skip .git/objects and match files only when clearing stale locks
- Updater images now built on debian:trixie-slim (pinned) instead of dotnet runtime-deps noble
- Shared the common install and update logic between the four updaters
- Use shared ./.github/actions/commit instead of git-auto-commit-action in egress ranges workflow
### Deprecated
### Removed
### Deployment Changes

<!--
Releases that have at least been deployed to staging, BUT NOT necessarily released to live.  Changes should be moved from [Unreleased] into here as they are merged into the appropriate release branch
-->

## [0.0.0] - Project created