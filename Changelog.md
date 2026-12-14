# Changelog

## Unreleased

- The image installs exactly the locked Radicale packages; the build fails instead of picking newer ones
- Image and helper scripts only use Python packages released at least 3 days ago, independent of the local uv settings
- Radicale itself is exempt from the 3 days, so a security release can be built right away

## Version 3.9.3 (2026-12-08)

- Upgrade to Radicale v3.9.3
- `build-image.sh` tags `localhost/xlrl/radicale`

## Version 3.9.2 (2026-11-17)

- Upgrade to Radicale v3.9.2

## Version 3.9.1 (2026-11-12)

- Upgrade to Radicale v3.9.1
- Upgrade to Alpine Linux v3.24.3
- `build-image.sh` checks that QEMU emulation for foreign platforms is registered before building

## Version 3.9.0-1 (2026-10-25)

- Bump certifi from 2026.4.22 to 2026.10.23 (also in the image, Dependabot only bumped the dev lock)
- Drop the `passlib` dependency, which conflicted with Radicale's `libpass`, and the redundant `pytz`
- Use `radicale[bcrypt]` instead of a separate `bcrypt` dependency

## Version 3.9.0 (2026-10-25)

- Upgrade to Radicale v3.9.0
- Upgrade to Alpine Linux v3.24.3
- `build-image.sh` reads the image version from `VERSION`
- Add README badges, kept in sync by `update_dockerfile.py`

## Version 3.8.3 (2026-10-18)

- Upgrade to Radicale v3.8.3

## Version 3.8.1 (2026-10-01)

- Upgrade to Radicale v3.8.1
- Upgrade urllib3 to v2.8.0 (GHSA-8988-9cw3-xx77, GHSA-vxq7-64xx-v4gw)
- Rename `build.sh` to `build-image.sh`, now builds a multi-arch image (amd64, arm64)

## Version 3.8.0 (2026-09-18)

- Upgrade to Radicale v3.8.0
- Upgrade to Alpine Linux v3.24.2
- Fixed: the .venv was synced to the mounted directory

## Version 3.7.8 (2026-08-07)

- Upgrade to Radicale v3.7.8

## Version 3.7.7 (2026-07-23)

- Upgrade to Radicale v3.7.7
- Add `build.sh` to build and tag the image with podman
- `update_dockerfile.py` now also updates the Radicale version

## Version 3.7.6 (2026-07-07)

- Upgrade to Radicale v3.7.5
- Upgrade to Alpine Linux v3.24.1

## Version 3.7.5 (2026-06-14)

- Upgrade to Radicale v3.7.5
- Upgrade to Alpine Linux v3.24.0

## Version 3.7.4 (2026-05-31)

- Upgrade to Radicale v3.7.4
- Fix and refactor `update_dockerfile.py` Alpine tag lookup

## Version 3.6.0 (2026-01-10)

- Upgrade to Radicale v3.6.0
- Migrate from PIP to Astral/UV

## Version 3.5.7 (2025-10-12)

- Upgrade to Radicale v3.5.7
- Upgrade to Alpine Linux v3.22.2

## Version 3.5.3 (2025-05-11)

Note: the Radicale version did not change, this is a bug!

## Version 3.4.1 (2025-02-18)

- Fix location of `config.ini`
- Upgrade to Alpine Linux v3.21.3
- Upgrade to Radicale v3.4.1
- Remove s6 overlay with simple setup/run script

## Version 3.1.9-2 (2025-01-30)

- Do not overwrite existing htpasswd file

## Version 3.1.9-1 (2024-05-05)

- Bugfix shebang for s6-overlay services

## Version 3.1.9 (2024-05-04)

- Update to radicale 3.1.9
- Multiple changes leading up to 3.1.9 (not going into detail as this Changelog is created in hindsight)
