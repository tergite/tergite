# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project follows versions of format `{year}.{month}.{patch_number}`.

## [Unreleased]

## [2026.11.0] - 2026-12-02

This is part of the tergite release v2026.11.0.

### Added

- Added an account from the environment variables `TERGITE_API_URL` and `TERGITE_API_TOKEN`, named
  `env` and returned by `get_provider()` ahead of saved ones, so a token need not be saved to disk
- Added pulse-level jobs: `backend.run()` takes OpenQASM 3 programs with OpenPulse, as text or an oqpy program,
  and `calibrations=` of `defcal`s that a job's gates run with; `backend.frames` and `backend.calibrations` give
  the frames and gate `defcal`s a device publishes; oqpy is the new `pulse` extra
- Added `backend.pulse_limits`, the amplitudes, energies and durations a device's pulse-level jobs are kept to, where
  before a user learnt a limit only from a job refused for going beyond it

### Changed

- Changed the `test` and `dev` extras into a `dev` dependency group, installed with `uv sync`;
  `pip install tergite[test]` and `tergite[dev]` no longer exist
- Changed the supported Python to 3.13 and later, as the rest of the Tergite stack; Python 3.12
  users keep the last release that supports it
- Changed the calls to MSS and the backends to httpx, from requests; their errors are `tergite.exc.ApiError`, a
  `RuntimeError` as before, and an unknown backend raises `BackendNotFoundError`, a `QiskitBackendNotFoundError`
- Changed `Job.submit()` to return nothing, raising `ApiError` when the upload fails, rather than the requests
  response
- Changed backends to run circuits, sent as OpenQASM 3 and compiled to pulses by the backend
  from its calibration, rather than pulse schedules the SDK built; it needs a tergite-backend
  that accepts them, and pulse schedules are no longer accepted: "Migrating from pulse schedules" in
  `docs/pulses.md` shows how to write one in OpenPulse
- Changed `OpenPulseBackend` and `OpenQASMBackend` into deprecated names of `TergiteBackend`,
  which every device now is
- Changed the counts of a circuit with a classical register it never measures into, such as `c` beside the
  `meas` of `measure_all()`, to include that register, as Qiskit's own backends do; the SDK dropped it before
- Changed `provider.job(job_id)` to read the job from MSS alone, its shots, level and circuits as the backend says
  it ran them; counts come without register names, and of an older backend's job without leading zeros either;
  the SDK no longer needs h5py or sympy
- Changed to Qiskit 2.1 and later, from Qiskit 1.2, which kept the SDK from installing beside
  current Qiskit packages; each experiment result's `header` is a dict, as in Qiskit 2
- Changed `tergite.services.configs.AccountInfo` to `tergite.accounts.Account`, with the rc file
  read and written by `load_accounts` and `save_account`; the file's format is unchanged
- Changed `get_provider(name)` to raise a `TergiteError` for a name no account has, rather than
  return the first account's provider, which sent a misspelt service's jobs to another service
- Changed the e2e to start without waiting for the simulators to recalibrate, which tergite-backend 2026.11.0rc6 no
  longer does as a device starts; waiting for it failed the e2e after fifteen minutes
- Changed the repository to keep no `archive/` of live demonstrations, whose scripts no longer ran against the SDK;
  `examples/` shows how it is used
- Changed the e2e's check of the specs MSS and the backend serve to fail only on what breaks the SDK, where a
  reworded description or a new optional field failed it before, and to run against their newest release of the same
  minor where they have no branch or tag of the SDK's name, rather than their `main`
- Changed the package's modules into packages by what they do: `providers`, `backends`, `jobs`, `clients.mss` and
  `clients.bcc`, and `utils`; importing from `tergite` and `tergite.exc` is unchanged, but a submodule imported
  directly, such as `tergite.types.provider` or `tergite.api`, has moved
- Changed the linting from black, isort and pyflakes to ruff, which formats, sorts the imports and finds what
  pyflakes did, and formats the models `dev/openapi/generate.py` writes; contributors run `ruff format` and
  `ruff check` where they ran the three
- Changed the models of MSS's devices, calibrations and jobs, and the backend's jobs, to hold only the fields their
  specs declare, now that MSS and the backend keep no others; a calibration's couplers gain `short_name`,
  `full_name`, `control_qubit` and `target_qubit`, and its qubits and resonators `name`
- Changed the README to a short quick start, with accounts, running circuits and pulses each in a page under `docs/`,
  and the testing and code conventions moved from DESIGN.md to CONTRIBUTING.md
- Changed the wire models to MSS's and the backend's current specs, which add a device's `pulse_limits`

### Fixed

- Fixed a logfile served with `Content-Encoding: gzip` being saved still compressed
- Fixed the rc file, which holds account tokens, being readable by every user of the computer; it
  is saved for its owner alone (0600), and loading one that others can read warns how to fix it
- Fixed installing tergite failing on current setuptools, by dropping the unused
  `qiskit-ibm-runtime` and `pandas` dependencies
- Fixed listing backends crashing when any device takes no pulse jobs; running on such a
  backend now raises before a job is registered, rather than after
- Fixed backends being unhashable, which made them unusable as set members or dict keys
- Fixed saving a provider account failing when `~/.qiskit` did not exist or the account was
  already saved, and an account saved without a token being read back with the token "None"
- Fixed saving an account whose URL or token holds a `%` failing, and saving an account again
  moving it to the end of the rc file, which could change the account `get_provider()` defaults to
- Fixed `import tergite` reading `~/.qiskit/tergiterc` and printing warnings; the file is read
  on first use, and warnings and the job submission notice go through `warnings` and `logging`
- Fixed calls to MSS and the backends waiting forever on a server that never answers; they now
  time out after 30 seconds, or 300 for uploading a job and downloading its logfile
- Fixed `job.result()` of a failed or cancelled job raising "failed to GET memory"; it raises a
  `JobFailedError` with the job's failure or cancellation reason
- Fixed every `get_backend()` call failing whenever any device had a coupled pair without a
  coupler or without its calibration; such pairs get no CZ, with a warning
- Fixed `get_backend(name)` fetching every device's calibration, so that one device's
  incomplete calibration failed every `get_backend()`; it fetches only its own backend's
- Fixed `backend.run(..., meas_level=2)` returning a single count unless `meas_return="single"` was
  passed; counts always ask for every shot, as `meas_return` applies only to levels 0 and 1
- Fixed averaged IQ points (`meas_level=1`, `meas_return="avg"`) coming back as one shot of points
  rather than one point per measured qubit
- Fixed a provider never seeing a device that came online after it first listed the backends; it
  lists them from MSS on each call, and a backend rebuilds its target when its device is recalibrated
- Fixed a device MSS sends in a shape the SDK cannot read vanishing from the backends without a
  word; it is still skipped, with a warning naming the device and its invalid fields
- Fixed the README's examples printing `None` for a job not yet done, as `job.result()` does not wait; they now call
  `job.wait_for_final_state()` first
- Fixed a job whose upload the backend refused, as for an instruction it cannot run, staying `pending` at MSS for
  good; `backend.run` now deletes it at MSS before raising
- Fixed `job.submit` uploading a job that was already submitted, as its check for one passed until the job's status
  was read; it now raises `ValueError`

## [2026.11.0-rc.6] - 2026-11-10

### Fixed

- Fixed a job whose upload the backend refused, as for an instruction it cannot run, staying `pending` at MSS for
  good; `backend.run` now deletes it at MSS before raising
- Fixed `job.submit` uploading a job that was already submitted, as its check for one passed until the job's status
  was read; it now raises `ValueError`

## [2026.11.0-rc.5] - 2026-11-09

### Added

- Added `backend.pulse_limits`, the amplitudes, energies and durations a device's pulse-level jobs are kept to, where
  before a user learnt a limit only from a job refused for going beyond it

### Changed

- Changed the wire models to MSS's and the backend's current specs, which add a device's `pulse_limits`

## [2026.11.0-rc.4] - 2026-11-06

### Changed

- Changed the README to a short quick start, with accounts, running circuits and pulses each in a page under `docs/`,
  and the testing and code conventions moved from DESIGN.md to CONTRIBUTING.md

### Fixed

- Fixed the README's examples printing `None` for a job not yet done, as `job.result()` does not wait; they now call
  `job.wait_for_final_state()` first

## [2026.11.0-rc.3] - 2026-11-04

### Changed

- Changed the linting from black, isort and pyflakes to ruff, which formats, sorts the imports and finds what
  pyflakes did, and formats the models `dev/openapi/generate.py` writes; contributors run `ruff format` and
  `ruff check` where they ran the three
- Changed the models of MSS's devices, calibrations and jobs, and the backend's jobs, to hold only the fields their
  specs declare, now that MSS and the backend keep no others; a calibration's couplers gain `short_name`,
  `full_name`, `control_qubit` and `target_qubit`, and its qubits and resonators `name`

## [2026.11.0-rc.2] - 2026-11-04

### Changed

- Changed the e2e's check of the specs MSS and the backend serve to fail only on what breaks the SDK, where a
  reworded description or a new optional field failed it before, and to run against their newest release of the same
  minor where they have no branch or tag of the SDK's name, rather than their `main`
- Changed the package's modules into packages by what they do: `providers`, `backends`, `jobs`, `clients.mss` and
  `clients.bcc`, and `utils`; importing from `tergite` and `tergite.exc` is unchanged, but a submodule imported
  directly, such as `tergite.types.provider` or `tergite.api`, has moved

## [2026.11.0-rc.1] - 2026-11-04

### Changed

- Changed the e2e to start without waiting for the simulators to recalibrate, which tergite-backend 2026.11.0rc6 no
  longer does as a device starts; waiting for it failed the e2e after fifteen minutes
- Changed the repository to keep no `archive/` of live demonstrations, whose scripts no longer ran against the SDK;
  `examples/` shows how it is used

## [2026.11.0-rc.0] - 2026-11-04

### Added

- Added an account from the environment variables `TERGITE_API_URL` and `TERGITE_API_TOKEN`, named
  `env` and returned by `get_provider()` ahead of saved ones, so a token need not be saved to disk
- Added pulse-level jobs: `backend.run()` takes OpenQASM 3 programs with OpenPulse, as text or an oqpy program,
  and `calibrations=` of `defcal`s that a job's gates run with; `backend.frames` and `backend.calibrations` give
  the frames and gate `defcal`s a device publishes; oqpy is the new `pulse` extra

### Changed

- Changed the `test` and `dev` extras into a `dev` dependency group, installed with `uv sync`;
  `pip install tergite[test]` and `tergite[dev]` no longer exist
- Changed the supported Python to 3.13 and later, as the rest of the Tergite stack; Python 3.12
  users keep the last release that supports it
- Changed the calls to MSS and the backends to httpx, from requests; their errors are `tergite.exc.ApiError`, a
  `RuntimeError` as before, and an unknown backend raises `BackendNotFoundError`, a `QiskitBackendNotFoundError`
- Changed `Job.submit()` to return nothing, raising `ApiError` when the upload fails, rather than the requests
  response
- Changed backends to run circuits, sent as OpenQASM 3 and compiled to pulses by the backend
  from its calibration, rather than pulse schedules the SDK built; it needs a tergite-backend
  that accepts them, and pulse schedules are no longer accepted: the README's "Migrating from Pulse Schedules"
  shows how to write one in OpenPulse
- Changed `OpenPulseBackend` and `OpenQASMBackend` into deprecated names of `TergiteBackend`,
  which every device now is
- Changed the counts of a circuit with a classical register it never measures into, such as `c` beside the
  `meas` of `measure_all()`, to include that register, as Qiskit's own backends do; the SDK dropped it before
- Changed `provider.job(job_id)` to read the job from MSS alone, its shots, level and circuits as the backend says
  it ran them; counts come without register names, and of an older backend's job without leading zeros either;
  the SDK no longer needs h5py or sympy
- Changed to Qiskit 2.1 and later, from Qiskit 1.2, which kept the SDK from installing beside
  current Qiskit packages; each experiment result's `header` is a dict, as in Qiskit 2
- Changed `tergite.services.configs.AccountInfo` to `tergite.accounts.Account`, with the rc file
  read and written by `load_accounts` and `save_account`; the file's format is unchanged
- Changed `get_provider(name)` to raise a `TergiteError` for a name no account has, rather than
  return the first account's provider, which sent a misspelt service's jobs to another service

### Fixed

- Fixed a logfile served with `Content-Encoding: gzip` being saved still compressed
- Fixed the rc file, which holds account tokens, being readable by every user of the computer; it
  is saved for its owner alone (0600), and loading one that others can read warns how to fix it
- Fixed installing tergite failing on current setuptools, by dropping the unused
  `qiskit-ibm-runtime` and `pandas` dependencies
- Fixed listing backends crashing when any device takes no pulse jobs; running on such a
  backend now raises before a job is registered, rather than after
- Fixed backends being unhashable, which made them unusable as set members or dict keys
- Fixed saving a provider account failing when `~/.qiskit` did not exist or the account was
  already saved, and an account saved without a token being read back with the token "None"
- Fixed saving an account whose URL or token holds a `%` failing, and saving an account again
  moving it to the end of the rc file, which could change the account `get_provider()` defaults to
- Fixed `import tergite` reading `~/.qiskit/tergiterc` and printing warnings; the file is read
  on first use, and warnings and the job submission notice go through `warnings` and `logging`
- Fixed calls to MSS and the backends waiting forever on a server that never answers; they now
  time out after 30 seconds, or 300 for uploading a job and downloading its logfile
- Fixed `job.result()` of a failed or cancelled job raising "failed to GET memory"; it raises a
  `JobFailedError` with the job's failure or cancellation reason
- Fixed every `get_backend()` call failing whenever any device had a coupled pair without a
  coupler or without its calibration; such pairs get no CZ, with a warning
- Fixed `get_backend(name)` fetching every device's calibration, so that one device's
  incomplete calibration failed every `get_backend()`; it fetches only its own backend's
- Fixed `backend.run(..., meas_level=2)` returning a single count unless `meas_return="single"` was
  passed; counts always ask for every shot, as `meas_return` applies only to levels 0 and 1
- Fixed averaged IQ points (`meas_level=1`, `meas_return="avg"`) coming back as one shot of points
  rather than one point per measured qubit
- Fixed a provider never seeing a device that came online after it first listed the backends; it
  lists them from MSS on each call, and a backend rebuilds its target when its device is recalibrated
- Fixed a device MSS sends in a shape the SDK cannot read vanishing from the backends without a
  word; it is still skipped, with a warning naming the device and its invalid fields

## [2026.06.0] - 2026-06-26

This is part of the tergite release v2026.06.0.

### Added

- Added e2e test for the quantify executor type of backend

### Changed

- Changed the e2e tests to use the new tergite-backend images from >2026.06.0 
  where those with qiskit and those with quantify are different images

## [2026.06.0-rc.1] - 2026-05-21

### Changed

- Changed the e2e tests to use the new tergite-backend images from >2026.06.0 
  where those with qiskit and those with quantify are different images

## [2026.03.1] - 2026-03-17

### Fixed

- Fixed failing end-to-end tests

## [2026.03.0] - 2026-03-16

- No Change

## [2025.12.0] - 2026-03-16

### Added 

- Add qobj fields c_reg_len and q_to_c to preserve circuit-level details in qobj for proper bitstring composition

### Changed

- Adapted qiskit_ibm_runtime models class for compatibility due to deprecation
- Changed rxy pulse to DRAG pulse and add motzoi param from calibration

### Fixed 

- Fixed CZ gate target and control qubit assignment in accordance with parity of qubit id number in calibration 
- Fix measurement_level=2 using c_reg_len in the job result method 

## [2025.09.0] - 2025-10-02

### Added

- Add e2e tests for meas_level 1 with clustering algorithm populaton and distance 

### Changed

- Extend data type of the job results to allow IQpoints together with HexMap for meas_level 1
- Clean up classical register of quantum circuits before scheduling them to remove idle classical registers
- Changed to use the `access_token` got on job submission to MSS, to submit/cancel jobs to BCC as well as download logfiles.

## [2025.06.1] - 2025-06-17

### Changed

- Removed unwanted artefacts from the packaged library

### Fixed

- Make folder removal in e2e fault tolerant

## [2025.06.0] - 2025-06-16

### Added

- Implemented job cancellation

### Changed

- BREAKING: Changed the MSS endpoints `/v2/devices` to `/devices`
- BREAKING: Changed the MSS endpoints `/v2/calibrations` to `/calibrations`
- BREAKING: Changed the expected Device info schema to include 'number_of_resonators' and 'number_of_couplers'
- Added pydantic as an explicit dependency
- Moved completely from dataclasses to pydantic models
- Set the minimum permitted python to 3.12
- Removed the `tergite.qiskit` package and moved everything to the `tergite` package
- Removed the `tergite.qiskit.providers` package and moved everything to the parent package
- Raise `QiskitBackendNotFoundError` when malformed backend is returned in data instead of `TypeError`
- BREAKING: Remove `extras` from `AccountInfo`
- BREAKING: Change signature of `Tergite.use_provider_account(account, save)` to `Tergite.use_provider_account(service_name, url, token, save)`

## [2025.03.1] - 2025-03-18

### Changed

- Changed the backend configurations for the full e2e to run with the new backend configuration files

## [2025.03.0] - 2025-03-14

### Changed

- Refactor: Changed a few error messages to include the original error
- Refactor: Changed the Job metadata to always be generated on the backend.  
  It was originally setting them both on the backend and the SDK.
- Upgraded to Poetry > 2.1

### Added

- Added caching of calibration requests to reduce number of calls to remote API
- Added caching on Job's `status()`, `result()`, `download_url` to reduce number of calls to remote API
- Added sending of `calibration_date` (str) query parameter during job registration.
- Added end-to-end tests for `qiskit_pulse_1q` simulator backend
- Added end-to-end tests for `qiskit_pulse_2q` simulator backend
- Added Gitlab and Github CI configurations for end-to-end tests

## [2024.12.1] - 2024-12-18

### Changed

- Updated tests to run tests against multiple backends
- Updated `Provider.job()` to return a `Job` instance without an upload_url

### Fixed

- Fixed the error 'Coupling (0, 0) not a coupling map' for backends without couplers

## [2024.12.0] - 2024-12-13

### Added

- Added the `job()` method to provider to retrieve job by job ID
- Added functionality to get control channel index given qubit tuple
- Added two qubit CZ gate functionality 

### Changed

- Upgraded Qiskit version to 1.0+, <1.3
- Use MSS v2 endpoints for backend and calibration data

## [2024.09.1] - 2024-09-26

## Fixed

- Limited to qiskit == 0.39.0 to avoid unexpected errors with packages that depend on qiskit

## [2024.09.0] - 2024-09-16

- Nothing changed

## [2024.04.1] - 2024-05-29

### Added

### Changed

- Changed README.rst to README.md
- Changed CONTRIBUTING.rst to CONTRIBUTING.md
- Changed CREDITS.rst to CREDITS.md
- Updated the contribution guidelines and government model statements

### Fixed

## [2024.04.0] - 2024-04-19

### Added

### Changed

- Renamed tergite-qiskit-connector to `tergite`

### Fixed

## [2024.02.0] - 2024-03-14

This is part of the tergite release v2024.02.0 which introduces authentication, authorization and accounting to the
tergite stack

### Added

### Changed

### Fixed

### Contributors

-   Martin Ahindura <martin.ahindura@chalmers.se>

## [2023.12.0] - 2024-03-04

This is part of the tergite release v2023.12.0 that is the last to support [Labber](https://www.keysight.com/us/en/products/software/application-sw/labber-software.html).
Labber is being deprecated.

### Added

### Changed

- The format of the version to `{year}.{month}.{patch_number}`

### Fixed

### Contributors

-   Martin Ahindura <martin.ahindura@chalmers.se>

## [0.2.1] - 2024-02-21

### Added

### Changed

### Fixed

- Fixed 'TypeError: 'NoneType' object is not iterable' in use_provider_account(account, save=True)
- Fixed 'ProviderAccount.__init__() got an unexpected keyword argument' when loading accounts from tergiterc file

## [0.2.0] - 2024-02-15

### Added

### Changed

- Removed username-password authentication

### Fixed

## [0.1.2] - 2024-02-15

### Added

### Changed

- Changed the examples in the examples folder to experiments that work

### Fixed

## [0.1.1] - 2024-02-14

### Added

- Reintroduced the archives of past projects

### Changed

### Fixed

- Fixed wrong backend attached to jobs created in MSS

## [0.1.0] - 2023-11-16

### Added

### Changed

### Fixed

- Fixed typo of `pulse_amptitude` of `readout_resonator` in `template_schedules.py`
  - This is a breaking change that makes versions before 0.1.0 fail with our current backends

## [0.0.2] - 2023-10-02

### Added

- Added automated tests
- Added examples folder with notebooks and python scripts

### Changed

### Fixed

- Fixed `backend.run()` when backend has basic auth
- Fixed `backend.run()` when backend has bearer auth
- Fixed `job.result()` when backend has basic auth
- Fixed `job.result()` when backend has bearer auth
- Fixed `job.status()` when backend has basic auth
- Fixed `job.status()` when backend has bearer auth
- Fixed `job.download_url` when backend has basic auth
- Fixed `job.download_url` when backend has bearer auth

## [0.0.1] - 2023-09-20

### Added

- Initial release

### Changed

### Fixed