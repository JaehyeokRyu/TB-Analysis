# TB-Analysis

This repository contains test beam data analysis software developed and maintained by the Korea Barrel Imaging Calorimeter group.
(This document is created as an example and will be updated.)

## Beam Test Analyses

| Beam Test | Facility | Date | Maintainer |
|---|---|---|---|
| [CERN2407](./CERN2407) | CERN PS T10 | July 2024 | jbok |
| [KEK2503](./KEK2503/) | KEK PF-AR TBL | March 2025 | jbok |
| [CERN2507](./CERN2507/) | CERN PS T10 | July 2025 | jbae |
| [CERN2608](./CERN2608/) | CERM PS T09 | August 2026 | jryu,bgseo |


## Repository Structure

Each beam test directory contains analysis software, configuration files, and documentation specific to the corresponding beam test.
(Reusable analysis tools may be shared across different beam tests.)

## Documentation

Each analysis directory should include a README.md describing:

- Overview and purpose of the analysis
- Maintainers
- Software requirements
- Input data and data location
- Analysis procedure and usage
- References and known issues, if applicable

## Contribution Guidelines

- Create a separate branch for development and updates.
- Submit a pull request for review before merging into the main branch.
- Update the relevant README.md when modifying the analysis procedure.
- Do not upload large raw data files or analysis output files to this repository.

## Raw data files
- It will be located in NPL server and KNU server. You will get access by contacting jbok.
