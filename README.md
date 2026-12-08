# FAIR Data Point

## Overview

This repository was made by the VODAN FDP Team and is meant for the development, deployment and troubleshooting of FDPs within the VODAN Architecture. To learn more about FAIR Data Points, visit this wiki [link](https://github.com/VODAN-Development/FAIR-Data-Point/wiki).

### Main Objective

This deployment of the FDPs is based on the FAIR Data Point implementation by the FAIR Data Team [link](https://github.com/FAIRDataTeam/FAIRDataPoint?tab=readme-ov-file). We use it as a REST API with graphical interface for cataloging datasets and for automated discovery and querying of these.

## Installation and setup instructions

- Clone this repository to a machine with docker installed.
- Adjust ClientURL to match the domain name of the server you want to expose the FDP on.
- Set certificates through e.g. letsencrypt at the path given in docker-compose.yml.
- Run the following command from the /src/ directory
    > docker compose up -d

For frequently occuring problems and troubleshooting see the issue board.

### Prerequisites and dependencies

- Docker

## Usage guide

See the usage and REST API documentation by the FAIR Data Team [link](https://docs.fairdatapoint.org/en/latest/)

## FAQ

See wiki [link](https://github.com/VODAN-Development/FAIR-Data-Point/wiki)


## Example

See [https://fairdp.colo.ba.be](https://fairdp.colo.ba.be)
See [https://fdp.tangaza.ac.ke](https://fdp.tangaza.ac.ke)


---

## FDP Metadata Rules & Audit Specification

**Contributor:** Mostafa Rezvanifar  
**Current Phase:** Phase 1 — Metadata Rules Extraction & Audit Baseline (`v0.2.0`)

### Completed (Included in This Update)
1. **Extract all metadata rules (all 4 FDP layers):** Extracted all 60 official metadata fields across `fdp` (17), `catalog` (11), `dataset` (15), and `distribution` (17) from the main FDP instruction page, plus 5 undefined platform fields documented separately.
2. **Structure them in a single `rules.json`, with versioning:** Published `rules.json` (`v0.2.0`) categorizing each field (`pattern`, `fixed_value`, `leave_empty`, `free_text`, `automatic`, `date`), cross-referencing audit IDs (`F-01` to `F-65`), and documenting proposed `description` constraints (`proposed_constraints`, pending review).
3. **`FDP_vs_Manual_Audit.xlsx`:** Baseline row-by-row audit table (`F-01` to `F-65`) comparing live FDP metadata against the instruction manual and recording remediation proposals.

### Planned Next Updates
3. Design read-only GET endpoints 
4. Build the Python web server
5. Add security and constraints 
6. Deploy on a free provider 
7. Validate the API against the real FDP pages from the audit
8. Write the documentation and final report
## Contributing & issue reporting

For reuse see the [license](https://github.com/VODAN-Development/FAIR-Data-Point/blob/main/LICENSE).
For contributing to this project see the [contributor file](https://github.com/VODAN-Development/FAIR-Data-Point/blob/main/CONTRIBUTING.md).
For issue reporting use the [issue board](https://github.com/VODAN-Development/FAIR-Data-Point/issues).
