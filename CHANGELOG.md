# Changelog

This file documents all notable changes to the GCHP wrapper repository starting in version 14.0.0. See also CHANGELOG files for individual submodules, such as:
- `src/GCHP_GridComp/GEOSChem_GridComp/geos-chem/CHANGELOG.md`
- `src/GCHP_GridComp/GEOSChem_GridComp/HEMCO/HEMCO/CHANGELOG.md`
- `src/GCHP_GridComp/GEOSChem_GridComp/Cloud-J/CHANGELOG.md`
- `src/GCHP_GridComp/GEOSChem_GridComp/HETP/CHANGELOG.md`
- `src/MAPL/CHANGELOG.md`

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased] - TBD
### Changed
- Changed `LUO_WETDEP` to `ON` by default (except for TOMAS, which dies upon compilation); Updated RTD docs accordingly
- Bumped GitHub Actions `actions/checkout` to v7, `actions/setup-python` to v7, and `actions/stale` to v11
- Changed `SCALE_TRACERS_BY_RESTART_DELP_DRY` to off by default in `GCHP.rc` and updated docs accordingly
- Changed first-timestep restart pressure scaling in FVdycoreCubed_GridComp to apply only in hybrid levels and only where the relative difference exceeds a tolerance of 1e-10
- Updated FVdycoreCubed_GridComp submodule to commit 2b5173c ("Merge PR #19...")

## [14.8.1] - 2026-12-03
### Added
- Added `.gitattributes`, `GOVERNANCE.md`, `SECURITY.md`, and `CITATION.cff` files for GitHub
- Added `CLAUDE.md`, which gives guidance to Claude Code AI
- Added "AI disclosure" section to `.github/PULL_REQUEST_TEMPLATE.md`
- Added `.github/dependabot.yml` to open monthly version-update PRs for GitHub Actions against `main`
- Added `SCALE_TRACERS_BY_RESTART_DELP_DRY` (FVdycore option toggle) in `GCHP.rc`

### Changed
- Updated `.release/changeVersionNumbers.sh` to update only the version number and date in `CITATION.cff` and to only update changelog files in the GCHP repo
- Updated `.release/changeVersionNumbers.sh` to exit with an error if the `CITATION.cff` edits did not land
- Renormalized `docs/make.bat` to LF in the repository (still checked out with CRLF, per `.gitattributes`)
- Added read-only `permissions` blocks to the `cloud-benchmarking-workflow.yml` and `spack-deployment-workflow.yml` GitHub Actions
- Changed GCHPctmEnv dry edge pressure exports to always be exported even if using total pressure in advection
- Updated MAPL3 support behind `MAPL3` preprocessor and CMake switches
- Abstracted MAPL3 interface code into separate `*.mapl3.F90` files
- Updated GEOS-Chem submodule to 14.8.1
- Updated HEMCO submodule to 3.13.1
- Updated MAPL submodule to commit 620afc3b3
- Updated FVdycoreCubed_GridComp submodule to commit 27d80c0
- Updated Cloud-J submodule to commit 35b5425
- Updated geos-chem-shared-docs submodule to commit f0a04b1
- Updated GCC/OpenMPI requirements in ReadTheDocs documentation

### Fixed
- Fixed the HEMCO submodule changelog path listed at the top of `CHANGELOG.md` (the submodule is at `src/GCHP_GridComp/GEOSChem_GridComp/HEMCO/HEMCO`)
- Fixed finalization bug in MAPL causing silent seg faults at end of GCHP runs
- Fixed dry mass flux derivation in GCHPctmEnv when using mass flux imports
- Corrected inconsistent information in the ReadTheDocs documentation

## [14.8.0] - 2026-09-15
### Added
- Added `fetch-tags: true` to `checkout@v4` in the GitHub Actions file `.github/workflows/cloud-benchmarking-workflow.yml`
- Added MAPL3 code blocks for developing MAPL3 compatibility
- Added "Customize emissions with HEMCO" ReadTheDocs page

### Changed
- Require 96 vcpus for AWS instance used for benchmarking
- Updated Python packages needed for ReadTheDocs
- Updated default GCHP resolution in createRunDir.sh from c24 for MERAA2/GEOS-FP and c30 for GEOS-IT to c90 in all cases. 
- Updated GEOS-Chem submodule to version 14.8.0
- Updated HEMCO submodule to version 3.13.0
- Updated FVdycoreCubed_GridComp submodule to commit 9d86304 (`Merge PR #13 ...`)
- Updated MAPL submodule to commit e87909dbc (`Merge PR #45 ...`)
- Updated HETP submodule to commit df2f942 (`Merge PR #4 ...`)
- Updated geos-chem-shared-docs submodule to commit f882128 (`Added several last minute doc updates for 14.8.0`)

## [14.7.1] - 2026-04-14
### Added
- Added build option `MPI_LOAD_BALANCE` to enable MPI load balancing in GEOS-Chem chemistry
- Added CMake build switch called `JACOBIAN` for carbon Jacobian runs

### Changed
- Changed default settings to use MPI load balancing in chemistry to speed up GCHP runs unless KPP standalone is enabled
- Updated GitHub Actions to the latest versions
- Added several supplemental science guides to ReadTheDocs
- Added splash pages for "Supplemental Science Guides" and "Supplemental Technical Guides" to ReadTheDocs
- Updated Cloud-J submodule to commit 16d18b0 ("Fixed issues in format statements for verbose output")
- Updated GEOS-Chem submodule to 14.7.1
- Updated HEMCO submodule to 3.12.1
- Turned off vertical flipping of top-down meteorology in GCHPctmEnv if using ExtData2G

### Fixed
- Fixed zero UpwardsMassFlux diagnostic

## [14.7.0] - 2026-02-06
### Added
- Added R4 exports in GCHPctmEnv for diagnostics since R8 to R4 conversion in MAPL 2.55 History is broken
- Added submodule for GFE (Goddard-Fortran-Ecosystem) which includes GMAO libraries yafYaml, pFlogger, gFTL, gFTL-shared, fArgParse, and pFUnit as its own submodules
- Added connectivity from GEOS-Chem to FV3 dynamics to pass DELP_DRY in GEOS-Chem restart file to advection for restart file species mass conservation
- Added supplemental guides for GCHP horizontal and vertical grids to ReadTheDocs
- Added "Particulate matter in GEOS-Chem" supplemental guide to ReadTheDocs
- Added `docs/read_the_docs_environment.yml` Conda environment file

### Changed
- Changed minimum CMake version from 3.13 to 3.24
- Changed minimum ESMF version from 8.4.2 to 8.6.1
- Updated docs to indicate timing information now printed to allPEs.log
- Updated docs to include library requirement udunits2 and additional information about stretched grid parameters
- Updated `lint-ci-workflows` to run on `main` and `dev/*` branches
- Updated badges on `README.md` and `docs/source/index.rst`
- Updated submodule ESMA_cmake for GNU Fortran compiler compatibility with CPUs returning processor description INTEL
- Updated `geos-chem-shared-docs/editing_these_docs.rst` with instructions for using a Conda environment to build RTD doc
- Updated the ESMF version used in ReadTheDocs installation instructions from 8.4.2 to 8.6.1
- Updated GEOS-Chem submodule to version 14.7.0
- Updated HEMCO submodule to version 3.12.0
- Updated ESMA_cmake submodule to commit 01bbf2f (Merge PR #9)
- Updated geos-chem-shared-docs submodule to commit 03078d4
- Updated `.github/workflows/cloud-benchmarking-workflow.yml` to skip submodule clone (that is done on AWS) and clear cached state

### Fixed
- Fixed security issues in GitHub Actions that caused the `lint-ci-workflows` action to fail
- Fixed vertical flipping bug in GCHPctmEnv when using C720 fields with GEOS-FP processed data

### Removed
- Removed individual submodules for yafYaml, pFlogger, and gFTL-shared since now located in new submodule GFE

## [14.6.3] - 2025-07-28
### Added
- Added `-DSANITIZE` option for use with GNU Fortran compiler to check for memory leaks
- Added "Known Bugs" page under "Reference" section of the ReadTheDocs documentation

### Changed
- Updated ReadTheDocs documentation to state that we are using Spack v0.23.1 in the Spack installation guide
- Reordered entries in the ReadTheDocs reference section to match the GCClassic documentation
- Updated GEOS-Chem submodule to 14.6.3
- Updated HEMCO submodule to 3.11.2

### Fixed
- Fixed bug in GCHP adjoint code to compute mass fluxes after first run

### Removed
- Removed descriptions of GEOS-IT as "beta release" in ReadTheDocs documentation

## [14.6.2] - 2025-06-12
### Changed
- Updated GEOS-Chem submodule to 14.6.2

## [14.6.1] - 2025-05-29
### Added
- Added ReadTheDocs documentation updates for GCHP 14.6.1

### Changed
- Updated GEOS-Chem submodule to 14.6.1
- Updated HEMCO submodule to 3.11.1

## [14.6.0] - 2025-04-18
### Added
- Added ReadTheDocs documentation about GEOS-Chem simulations

### Changed
- Increased execution memory for GCHP cloud benchmarks from 80 to 120 GB in `.github/workflows/cloud-benchmarking-workflow.yml`

### Fixed
- Check if mass flux import is top-down and flip accordingly
- Bumped `jinja2` to 3.1.6 in `docs/requirements.txt` (fixes a security issue id

## [14.5.3] - 2025-03-05
### Added
- Updated RTD docs to state that users wishing not to open AWS account can use AWS CLI commands with `--no-sign-request`

### Changed
- Updated GEOS-Chem submodule to 14.5.3
- Updated HEMCO submodule to 3.10.2

## [14.5.2] - 2025-02-12
### Added
- Added text to RTD stating that data download from `s3://geos-chem` is and `s3://gcgrid` is free

### Changed
- Bumped `jinja2` to version 3.1.5 in `docs/requirements.txt` to fix a security issue
- Changed the build sequence so that the KPP-Standalone is only built when configuring with `-DKPPSA=y`
- Updated RTD documentation for fullchem rundir creation, which now asks users if they wish to build KPP-Standalone

## [14.5.1] - 2025-01-10
### Added
- Added code to `src/CMakeLists.txt` to build & install the KPP standalone executable when `fullchem` or `custom` mechanisms are selected
- Added ReadTheDocs Supplemental Guide on using the KPP-Standalone Box Model and KPP-Standalone Interface in GEOS-Chem

### Fixed
- Fixed dry mass flux derivation in GCHPctmEnv when using mass flux imports
- Fixed UpwardsMassFlux sign to make positive represent upwards direction
- Fixed logic error in `src/CMakeLists.txt` that attempted to build the KPP standalone for the carbon simulation (see geoschem/GCClassic #78)

## [14.5.0] - 2024-11-08
### Added
- Added documentation about GEOS convection change affecting meteorology starting June 1, 2020

### Changed
- Updated GEOS-Chem to 14.5.0
- Updated HEMCO to 3.10.0
- Updated Cloud-J to 8.0.1

### Fixed
- Fixed formatting error in `.github/workflows/stale.yml` that caused the Mark Stale Issues action not to run
- Updated compiler requirements to specify max GNU version is 12
- Updated documentation for version 14.5.0
- Updated `docs/requirements.txt` to use `jinja2==3.1.4` (fixes a security issue)

## [14.4.3] - 2024-08-13
### Changed
- Updated GEOS-Chem (science codebase) to 14.4.3
- Updated HEMCO to 3.9.3
- Updated Cloud-J to 7.7.3

### Fixed
- Added brackets around `exempt-issue-labels` list in `.github/workflows/stale.yml`

## [14.4.2] - 2024-07-24
### Changed
- Updated Cloud-J submodule to 7.7.2
- Disable support for FAST-JX for all simulations except Hg

## [14.4.1] - 2024-06-28
### Fixed
- Fixed formatting error in `.github/workflows/stale.yml` that caused the Mark Stale Issues action not to run

## [14.4.0] - 2024-05-30
### Added
- RTD docs now includes Supplemental Guide "Archiving Output with the History diagnostics"
- GitHub Action config file `.github/workflows/stale.yml`, which replaces StaleBot
- Added git submodule HETP for aerosol thermodynamics in GEOS-Chem

### Changed
- Updated Python package versions for ReadTheDocs in `docs/requirements.txt`
- Now request Python 3.12 for ReadTheDocs builds in `.readthedocs.yaml`
- Updated GEOS-Chem submodule to 14.4.0
- Updated HEMCO submodule to 3.9.0
- Changed subdirectory name HEMCO_GridComp to HEMCO since not its own gridded component
- Moved HEMCO and Cloud-J submodules from GCHP_GridComp to GCHP_GridComp/GEOSChem_GridComp where they are used
- Converted Github issue templates to issue forms using YAML definition files

### Removed
- GitHub config files `.github/stale.yml` and `.github/no-response.yml`

## [14.3.1] - 2024-04-02
### Added
- Now print container name being read by ExtData when `CAP.EXTDATA` is set to `DEBUG` in `logging.yml`
- Added new pre-processer setting GCHP_WRAPPER for use in submodules
- Added PLEadv export to FV3 submodule for inclusion in GCHP HISTORY.rc files
- Added git submodule for HETP aerosol thermodynamics

### Changed
- Updated GEOS-Chem submodule to 14.3.1
- Updated HEMCO submodule to 3.8.1
- Now use short names for submodules (i.e. without the path) in `.gitmodules`

### Fixed
- Fixed bug where SPHU used to construct PLE for advection was vertically inverted if using raw GMAO meteorology files
- Fixed bug in UpwardsMassFlux diagnostic that was causing all values to be zero

## [14.3.0] - 2024-02-07
### Added
- Added capability for TOMAS simulations in GCHP
- Added Cloud-J as submodule within GCHP_GridComp directory
- Added compile option FASTJX to use legacy Fast-JX to compute J-values in GEOS-Chem instead of Cloud-J (required for mercury simulation)

### Changed
- Updated GEOS-Chem submodule to 14.3.0
- Updated HEMCO submodule to 3.8.0

### Fixed
- Avoid semicolon in `CMAKE_ Fortran_FLAGS` variable when additional flags are passed to `cmake`
- Updated debugging guide with clearer examples

## [14.2.3] - 2023-12-01
### Added
- Script `.release/changeVersionNumbers.sh` to change version numbers before a new GCHP release

## [14.2.2] - 2023-10-23
### Changed
- Updated GEOS-Chem submodule to 14.2.2

## [14.2.1] - 2023-10-10
### Changed
- `test` now points to `src/GCHP_GridComp/GEOSChem_GridComp/geos-chem/test`
- Hard-coded ESMF logging option removed from GCHPctm.F90
- Updated version numbers and documentation

## [14.2.0] - 2023-10-05
### Added
- Added run-time option to use dry air pressure in advection
- Added run-time option to correct mass flux for humidity
- Added `.readthedocs.yaml` to configure ReadTheDocs builds

### Changed
- Updated GEOS-Chem submodule to 14.2.0
- Updated HEMCO submodule to 3.7.0
- Updated version numbers in `CMakeLists.txt` and `docs/source/conf.py` to 14.2.0
- Changed default air pressure in advection from total to dry
- Updated `AUTHORS.txt` for GCHP 14.2.0
- Updated `README.md` so that links point to http://geos-chem.org
- Updated logo & badge links in `README.md`
- Updated version number to 14.2.0

### Fixed
- Fixed post-advection pressure edges (PLE1) passed to advection to be derived from the correct surface pressure
- Fixed typo in `docs/source/conf.py`, "_static" should be "_static/"

## [14.1.1] - 2023-03-03
### Added
- Added `EXE_FILE_NAME` and `INSTALLCOPY` to src/CMakeLists.txt (facilitates integration testing)

### Changed
- Changed "carboncycle" to "carbon" in `src/GCHP_GridComp/GEOSChem_GridComp/CMakeLists.txt`
- Simplified Github issue and pull request templates
- Updated ReadTheDocs to specify 8.1 is minimum version of ESMF
- Updated version numbers in `CMakeLists.txt` and `docs/source/conf.py` to 14.1.1

### Fixed
- Fixed global attributes written to stretched grid checkpoint files to enable restart
- Fixed day-of-week scale factor handling in MAPL ExtData
- Fixed stretched grid checkpoint file issue in MAPL that prevented restarting stretched grid simulations

## [14.1.0] - 2023-02-01
### Changed
- Updated GEOS-Chem submodule to 14.1.0
- Updated HEMCO submodule to 3.6.0
- Updated MAPL submodule from v2.18.3 -> v2.26.0
- Updated gFTL-shared submodule from v1.4.1 -> v1.5.0
- Updated yaFyaml submodule from v1.0-beta.4 -> v1.0.4
- Updated pFlogger submodule from v1.6.1 -> v1.9.1
- Updated ReadTheDocs documentation for 14.1.0

### Fixed
- Fixed logic in .github/workflows/findRefKey.sh for determining previous commit

## [14.0.2] - 2022-11-29
### Changed
- Updated GEOS-Chem submodule to 14.0.2
- Updated HEMCO submodule to 3.5.2
- Updated the documentation for clarity

### Fixed
- Removed memory leaks in GEOS-Chem and HEMCO submodule code
- Units for State_Diag%RxnRate diagnostic are now `molec cm-3 s-1` instead of `s-1`

## [14.0.1] - 2022-10-31
### Changed
- Updated GEOS-Chem submodule to 14.0.1

## [14.0.0] - 2022-10-25
### Added
- Created CHANGELOG.md

### Changed
- Changed GEOS-Chem submodule to 14.0.0 release
- Changed HEMCO submodule version: 3.4.0 -> 3.5.0
- Changed GEOS-ESM submodule versions:
  * MAPL: v2.6.3 -> v2.18.3
  * FVdycoreCubed_GridComp: v1.2.12 -> v1.8.0
  * fvdycore: geos/v1.1.6 -> geos/v1.4.0
  * GMAO_Shared: v1.3.8 -> v1.5.3
  * FMS: geos/2019.01.02+noaff.6 -> geos/2019.01.02+noaff.8
  * ESMA_cmake: v3.0.6 -> v3.8.0
- Changed Goddard-Fortran-Ecosystem submodule versions:
  * gFTL-shared: v1.2.0 -> v1.4.1
  * gFTL: v1.3.1 -> v1.6.0
  * pFlogger: v1.5.0 -> v1.6.1
  * yaFyaml: v0.5.0 -> v1.0-beta.4
- Updated build files for compatibility with new submodule versions
- Updated CONTRIBUTING.md and SUPPORT.md to retire guidelines on GEOS-Chem wiki
- Updated GCHP ReadTheDocs documentation
- Updated spack deployment action to use new installation procedure
- Update AWS benchmarking github actions to act on all dev* branches

### Removed
- Removed Azure continuous integration test pipeline
- Removed pFUnit submodule since not used

### Fixed
- Fixed broken CMAKE_BUILD_TYPE options for intel and gfortran compilers
