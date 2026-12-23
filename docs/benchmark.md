# Benchmark

How close each machine-learned potential comes to published DFT, and which one to use.

## What was tested

15 models relaxed O and OH on the (110) and (100) facets of 33 rutile oxides (MO₂), with the same workflow as this site. Each result is compared with the DFT value in Comer et al., J. Phys. Chem. C 2022 ([10.1021/acs.jpcc.2c02381](https://doi.org/10.1021/acs.jpcc.2c02381)): PBE, with a Hubbard U on 3d metals.

Seven oxides are not scored (CdO₂, GaO₂, HgO₂, InO₂, ReO₂, TlO₂, ZnO₂). Fewer than 90% of their relaxations finished, because the rutile structure is unstable for them.

## What the error means

The error is the average distance from the DFT value, in eV, over the relaxations that finished. Lower is better. It measures agreement with DFT, not with experiment.

## How a model is recommended

The recommended model has the lowest average error for that adsorbate on oxides whose metal is in the same row of the periodic table (3d, 4d or 5d).

| Evidence | Meaning |
|---|---|
| Tested | This oxide was in the benchmark |
| Similar | It was not, but oxides of the same row were |
| None | Nothing comparable was tested. The model shown is only the best overall |

Models within 0.05 eV of the best are as good as tied.

## How far to trust it

Each of the 26 scored oxides was hidden in turn, and a model picked from the rest. The picks were off by 0.45 eV on average, against 0.51 eV for always using UMA-omat. They were better on 9 oxides and worse on 13, and this many oxides cannot show that the gain is real. Treat a recommendation as a starting point, and check important values with DFT.

The public site runs Orb-v2 only, so other recommended models need your own installation.
