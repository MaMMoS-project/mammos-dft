# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This project uses [towncrier](https://towncrier.readthedocs.io/) and the changes for the upcoming release can be found in [changes](changes).

<!-- towncrier release notes start -->

## [mammos-dft 0.6.0](https://github.com/MaMMoS-project/mammos-dft/tree/0.6.0) – 2026-12-07

### Changed

- The `MicromagneticProperties` class is now a subclass of `mammos_entity.EntityCollection` and not a Pydantic `dataclass` anymore. Therefore the `pydantic` dependency was removed. ([#76](https://github.com/MaMMoS-project/mammos-dft/pull/76))


## [mammos-dft 0.5.0](https://github.com/MaMMoS-project/mammos-dft/tree/0.5.0) – 2026-03-06

### Added

- Added material Y2Ti4Fe18 to database. ([#56](https://github.com/MaMMoS-project/mammos-dft/pull/56))

### Changed

- Added source in the database of all calculations. ([#46](https://github.com/MaMMoS-project/mammos-dft/pull/46))

### Misc

- Updated local database: Renamed directories as chemical formulas, reduced decimal digits. ([#47](https://github.com/MaMMoS-project/mammos-dft/pull/47))
- Material Nd2Fe14B has been removed from the database. ([#49](https://github.com/MaMMoS-project/mammos-dft/pull/49))


## [mammos-dft 0.4.1](https://github.com/MaMMoS-project/mammos-dft/tree/0.4.1) – 2025-12-17

### Misc

- The values of posfiletype and maptype were added to the databases. ([#43](https://github.com/MaMMoS-project/mammos-dft/pull/43))


## [mammos-dft 0.4.0](https://github.com/MaMMoS-project/mammos-dft/tree/0.4.0) – 2025-12-15

### Added

- A new function `mammos_dft.db.get_uppasd_properties` to get inputs required for UppASD from the database. ([#41](https://github.com/MaMMoS-project/mammos-dft/pull/41))


## [mammos-dft 0.3.3](https://github.com/MaMMoS-project/mammos-dft/tree/0.3.3) – 2025-12-10

### Misc

- Materials Fe3Y and Fe2.33Ta0.67Y were added to the database. ([#39](https://github.com/MaMMoS-project/mammos-dft/pull/39))


## [mammos-dft 0.3.2](https://github.com/MaMMoS-project/mammos-dft/tree/0.3.2) – 2025-08-13

### Fixed

- Update attribute name of uniaxial anisotropy constant to `Ku_0` from `K1_0` for the returned `MicromagneticProperties` object during a database lookup. ([#19](https://github.com/MaMMoS-project/mammos-dft/pull/19))

### Misc

- Use [towncrier](https://towncrier.readthedocs.io) to generate changelog from fragments. Each new PR must include a changelog fragment. ([#20](https://github.com/MaMMoS-project/mammos-dft/pull/20))
