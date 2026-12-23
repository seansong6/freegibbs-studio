# FreeGibbs Studio

Gibbs free energies for catalysis, free to calculate.

**[Open FreeGibbs Studio](https://dehydrogenated-freegibbs.hf.space)**: it runs in the browser, with guest access and nothing to install.

FreeGibbs Studio takes a bulk crystal, cuts a surface, places molecules on it, and reports adsorption energies, oxygen-vacancy formation energies, vibrations and Gibbs free energies. The energies come from machine-learned interatomic potentials instead of DFT, so a typical calculation takes minutes.

![The Workbench, set up to calculate how strongly hydrogen binds to a titanium dioxide surface](docs/images/workbench.jpg)

Built at the Sustainable Materials Lab, UBC. [Sean Song](https://seansong6.github.io) leads the team of six. This repository holds the documentation. The app's code is in the Sustainable Materials Lab (SMAL) repository, which is private. An earlier version of the calculation code is public in [oxideflow](https://github.com/seansong6/oxideflow).

## Documentation

| Page | Contents |
|---|---|
| [Workbench](docs/workbench.md) | Calculations, structures, settings, results and downloads |
| [Step Editor](docs/step-editor.md) | Building a reaction by hand |
| [Reaction Web](docs/reaction-web.md) | Full pathways and microkinetic export |
| [Benchmark](docs/benchmark.md) | Which model to use, and how it was tested |
| [Research Assistant](docs/research-assistant.md) | What it can look up, and how to check it |
| [Methods and definitions](docs/methods.md) | How every number is calculated |
| [Accuracy and limits](docs/accuracy-and-limits.md) | What to trust, and what the public site allows |
| [Troubleshooting](docs/troubleshooting.md) | Warnings, errors and missing runs |

## Overview

| Tool | Purpose |
|---|---|
| Chemistry Explorer | Browse the available materials, adsorbates and models |
| Workbench | Run one calculation on one surface |
| Step Editor | Build a reaction one relaxed state at a time |
| Reaction Web | Run a full pathway and draw its free energy diagram |
| Research Assistant | Ask about reference data, your runs, published papers and this documentation |
| My Runs | Reopen, rename, download and share calculations |

## Quick start

Hydrogen on TiO₂ (110), about 2 minutes.

1. Open the site and choose **Continue as guest**.
2. Open the **Workbench** and keep **Adsorption energy**.
3. Under **Structure**, choose **Example**, then **TiO2 rutile**. Keep facet 110 and adsorbate H.
4. Step through the starting positions in the preview with ‹ and ›.
5. Press **Run calculation**.
6. Read the result. Expected: **E_ads of about −2.8 eV at site O2c**, the bridging oxygen that sticks out of the surface.
7. Click rows in **Site ranking** to compare positions. On titanium, hydrogen barely binds.

## Data sources

Reference values cite their original papers inside the app. Structures come from the [Materials Project](https://materialsproject.org), measured catalysis from [NOMAD](https://nomad-lab.eu), and part of the oxide adsorption data from [Catalysis-Hub](https://www.catalysis-hub.org) through the [CatBench collection](https://doi.org/10.5281/zenodo.17157086).
