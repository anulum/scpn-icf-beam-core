<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN ICF Beam Core — README
-->

<div align="center">
  <img src="docs/assets/repo_header.png"
       alt="Paired particle-track illustrations distinguish two beam-driven research families.">
</div>

# SCPN ICF Beam Core

[![CI](https://github.com/anulum/scpn-icf-beam-core/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-icf-beam-core/actions/workflows/ci.yml)
[![CodeQL](https://github.com/anulum/scpn-icf-beam-core/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-icf-beam-core/actions/workflows/codeql.yml)
[![Pre-commit](https://github.com/anulum/scpn-icf-beam-core/actions/workflows/pre-commit.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-icf-beam-core/actions/workflows/pre-commit.yml)
[![Security audit](https://github.com/anulum/scpn-icf-beam-core/actions/workflows/security-audit.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-icf-beam-core/actions/workflows/security-audit.yml)
[![Docs](https://github.com/anulum/scpn-icf-beam-core/actions/workflows/docs.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-icf-beam-core/actions/workflows/docs.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/anulum/scpn-icf-beam-core/badge)](https://scorecard.dev/viewer/?uri=github.com/anulum/scpn-icf-beam-core)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24910199.svg)](https://doi.org/10.5281/zenodo.24910199)
[![License: AGPL-3.0-or-later](https://img.shields.io/badge/License-AGPL--3.0--or--later-blue.svg)](LICENSE)
[![Commercial license available](https://img.shields.io/badge/Commercial_license-available-success.svg)](mailto:protoscience@anulum.li?subject=SCPN%20ICF%20Beam%20Core%20Commercial%20License)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)

Governed device-family repository for particle-beam-driven inertial
confinement fusion systems within the SCPN Reactor Systems Research Group.
This repository is the designated owner of device-level truth for the two
beam-ICF configurations of the SCPN Phase Orchestrator reactor registry:
`ion_beam_icf` (particle-beam-driven target) and
`pulsed_electron_beam_icf` (electron-beam-driven target).

**Evidence maturity: `computational_prototype`** (per-capability; ADR 0002).
Five capabilities are implemented: the device configuration model —
validated parameter objects with documented consistency estimates,
canonical serialisation, and a data-only SPO registry pin
(evidence: `VALIDATION.md#device-configuration-model`); the
diagnostic and clock semantics model — synthetic channel and clock
declarations aligned fail-closed with the pinned SPO observability
catalogue (ADR 0003, evidence:
`VALIDATION.md#diagnostic-and-clock-semantics`); and level-0 device
physics — the illumination geometry a particle-beam driver puts on a
target, the mass inventory of a layered capsule, and the chain of
efficiencies between the beam and the energy the fuel releases,
anchored on two freely published laboratory preprints (ADR 0005,
evidence: `VALIDATION.md#level-0-device-physics`); the device 3D model
— the tessellated capsule and its three layers, every radius of which
is printed by the filed source, built on the shared reactor kernel
library (ADR 0006, evidence: `VALIDATION.md#device-3d-model`); and the
device CAD model — the same bodies as exact solids with fail-closed
evidence against their analytic forms and a normalised STEP export,
behind the optional `cad` extra (ADR 0006, evidence:
`VALIDATION.md#device-cad-model`). No radiation enclosure is drawn at
either tier: the design has one and no filed source prints a dimension
of it. No parameter set or
channel describes any real machine or diagnostic; the claim inventory
is empty and verified by the domain validator.

## Scope

This repository owns, for the beam-ICF device family:

- the device boundary: plant and experiment truth, shot lifecycle, and
  configuration policy for capsule implosions driven by intense particle
  beams — heavy- or light-ion beams from accelerator chains, and pulsed
  relativistic electron beams from high-current diodes — where the
  driver-side physics is accelerator transport, final focusing, and
  beam-target energy deposition rather than laser-plasma coupling;
- beam-campaign semantics at device level: accelerator-chain and diode
  declarations, final-focus and pointing contracts, deposition-profile
  declarations, and target metrology contracts;
- diagnostic semantics, reference frames, and clock identity declarations;
- actuator-response model boundaries and the declared safety envelope;
- the device-owned CONTROL adapter specification;
- the binding to the SCPN Phase Orchestrator reactor registry
  (version `1.0.0`, digest
  `786d9542ce76c56dd7748fa948b17efed6c073525e527ce90e6d5e29a2d00090`);
- the machine-readable domain manifest `reactor-domain.json` and the derived
  Studio portfolio descriptor (integration state `not_federated`).

## Explicit exclusions

- **Laser-driven ICF** (all three coupling paths): `SCPN-ICF-LASER-CORE`.
- **Projectile and impact ICF**: `SCPN-ICF-IMPACT-CORE`.
- **Non-imploding beam-target fusion** (fixed-target and colliding-beam
  systems without implosion): `SCPN-BEAM-TARGET-CORE`.
- **Solver mathematics and validation evidence**: `SCPN-FUSION-CORE` until
  an exact surface passes the reactor family migration gate; no solver code
  exists in, or was copied into, this repository.
- **Typed signal semantics and comparability**: `SCPN-PHASE-ORCHESTRATOR`
  (review-only output; never actuation).
- **Control admission and action formation**: `SCPN-CONTROL` is the sole
  software authority that forms an admitted `ControlAction`.
- **Machine protection**: independent systems retain the final veto.
- **Portfolio presentation, identity, entitlement, and execution gating**:
  `SCPN-STUDIO`.

## Non-claims

This repository is not machine-ready, not safety-certified, and not
reactor-ready. It contains no implemented solver, no controller, no
benchmark result, no experimental correlation, no dataset, and no published
artefact, and no parameter set describes or validates any real machine. Driver-species, accelerator-architecture, and fuel
choices are configuration facets, not separate claims. No capability has reached any
evidence-maturity state beyond `computational_prototype`.

## Installation

The package needs Python 3.13 or later. It is installed from this
repository; it is not on PyPI yet.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install "scpn-icf-beam-core @ git+https://github.com/anulum/scpn-icf-beam-core.git@v0.1.0"
```

The optional CAD back-end (B-rep geometry and STEP export) is the `cad`
extra; it also needs the host's OpenGL utility library (`libglu1-mesa` on
Debian and Ubuntu):

```bash
python -m pip install "scpn-icf-beam-core[cad] @ git+https://github.com/anulum/scpn-icf-beam-core.git@v0.1.0"
```

For an environment whose every download is checked against a hash, install
from a checkout of the release tag. The build back-end comes from its own
hash-locked set first, and both packages are then built without build
isolation, so pip fetches nothing unhashed:

```bash
git clone --branch v0.1.0 https://github.com/anulum/scpn-icf-beam-core.git
cd scpn-icf-beam-core
python -m pip install --require-hashes -r requirements-build.txt
python -m pip install --no-build-isolation --require-hashes -r requirements-kernels.txt
python -m pip install --no-build-isolation --no-deps .
```

## Quick start

Validate a synthetic heavy-ion driven configuration and evaluate two level-0
closed forms: the energy that burning 30 % of 2 mg of deuterium–tritium
releases, and the target gain it gives against the configured 5.375 MJ
driver. The parameter set describes no real machine; the registry pin is the
one this repository binds to.

```python
from scpn_icf_beam_core import configuration_from_record
from scpn_icf_beam_core.physics import fusion_yield_mj, target_gain

record = {
    "identifier": "ion_beam_icf",
    "driver": {
        "beam_energy_mj": 5.375,
        "particle_energy_gev": 4.0,
        "pulse_duration_ns": 10.0,
        "species": "ion",
    },
    "target": {"pellet_radius_um": 2340.0},
    "registry": {
        "version": "1.0.0",
        "digest_sha256": "786d9542ce76c56dd7748fa948b17efed6c073525e527ce90e6d5e29a2d00090",
    },
}
configuration = configuration_from_record(record)
released = fusion_yield_mj(fuel_mass_mg=2.0, burnup_fraction=0.3)
print(configuration.digest_sha256())
print(f"{released:.0f} MJ, gain {target_gain(released, 5.375):.1f}")
```

It prints the configuration digest, the released energy and the target
gain:

```text
adfc2b2b59f68a214783bb2fd462de1b9231192bf65c868f19a2cfa9f43eed83
202 MJ, gain 37.7
```

`tests/test_readme_quick_start.py` runs this example and compares its output
with the text above.

## Architecture

The five-surface boundary and the position of this repository in the SCPN
ecosystem are defined in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and
fixed by
[`docs/adr/0001-repository-boundary.md`](docs/adr/0001-repository-boundary.md).
The threat model is in [`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md); the
CONTROL adapter contract is in
[`docs/CONTROL_ADAPTER_SPECIFICATION.md`](docs/CONTROL_ADAPTER_SPECIFICATION.md).

## Validation

Every gate currently active in this repository is listed in
[`VALIDATION.md`](VALIDATION.md). The local sequence is:

```bash
make lint        # ruff check, ruff format --check, pydoclint
make typecheck   # mypy --strict and basedpyright
make test        # pytest with 100 % statement and branch coverage on src/ and tools/
make validate    # domain manifest, descriptor, inventory, and workflow checks
make links       # strict documentation site and its internal links
make changelog   # change fragments render
make preflight   # the full fail-closed gate sequence
```

## Security

See [`SECURITY.md`](SECURITY.md) for the supported states and the private
reporting route (<protoscience@anulum.li>).

## Licensing

AGPL-3.0-or-later for the public repository, with a commercial licence
available (see [`NOTICE.md`](NOTICE.md)). Licence texts are under
[`LICENSES/`](LICENSES/); machine-readable licensing metadata follows
REUSE 3.x (`REUSE.toml`).

## Citation

Citation metadata is provided in [`CITATION.cff`](CITATION.cff). Every release
is archived on Zenodo under the concept DOI
[10.5281/zenodo.24910199](https://doi.org/10.5281/zenodo.24910199), which always
resolves to the latest version. The source archive of version 0.1.0 has the
version DOI [10.5281/zenodo.24910200](https://doi.org/10.5281/zenodo.24910200).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/anulum_logo.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-10-19. Requests for permission: contact the
rightsholder through the contact listed in this repository.
