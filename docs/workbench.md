# Workbench

One calculation on one surface.

## Calculations

| Calculation | Result |
|---|---|
| Surface relaxation | The relaxed slab and its energy |
| Adsorption energy | How strongly a molecule binds, and at which site |
| O vacancy formation energy | How easily the surface loses an oxygen, and which one |
| Vibrational analysis (ZPE, H, S) | Zero-point energy, enthalpy and entropy of the adsorbate at a temperature |
| Gibbs free energy | Whether adsorption is favourable at a temperature and pressure |

## Choosing a structure

- **Example** fills in a tested setup: TiO2, RuO2 and IrO2 rutile, In2O3 bixbyite, Cu, α-Bi2O3 or LaCoO3 perovskite.
- **Upload** reads your own bulk crystal from a CIF or POSCAR file, up to 500 kB and 200 atoms.
- **MP ID** fetches a crystal from the Materials Project, for example mp-2657. Find the ID on materialsproject.org.

Supply the bulk crystal, not a slab: FreeGibbs Studio cuts the slab. A file with an empty layer thicker than 5 Å is refused as a slab, and so is a crystal with partly occupied sites.

## Surface settings

| Setting | Meaning |
|---|---|
| Facet | The crystal face to cut, as three digits such as 110 |
| Termination | Which atomic layer ends up on top. Another termination is another surface, so check the preview |
| Supercell a, b | How many times the surface cell repeats in each direction. A larger supercell means lower coverage and a slower run |
| Min slab thickness | At least this thick; 12 Å by default |
| Vacuum above the top atom | Empty space above the surface; 10 Å by default |
| Freeze | The share of the slab, from the bottom, held at bulk positions; half by default |

## Adsorbate settings

| Setting | Meaning |
|---|---|
| Adsorbate | The atom or molecule to place: H, O, OH, H2, O2, H2O, CO, CO2, propane, propene, and the intermediates HCOO, HCOOH, H2COOH, H2COO, H2CO, H3CO and CH3OH |
| Orientations | Off uses one pose per position. Auto also turns the molecule to 4 angles. Use Auto for anything longer than CO |
| Sites per position type | How many on-top, bridge and hollow positions to try. More positions are safer and slower |

The preview shows every starting position the run will relax. Step through them with ‹ and ›.

## Relaxation settings

| Setting | Meaning |
|---|---|
| Model | The machine-learned potential. The public site runs Orb-v2; the greyed-out models are not available yet |
| fmax | The largest force left on any atom when a relaxation stops. 0.05 eV/Å is recommended. Larger is faster and less exact |
| Max steps | A relaxation that reaches this many steps stops unconverged |
| Optimizer | FIRE by default. It changes the route to the answer, not the answer |

## Temperature and pressure

Temperature applies to vibrational analysis and Gibbs free energy. Pressure applies to Gibbs free energy only, through the reference gases: an adsorbed molecule is treated as a set of vibrations, which pressure does not change.

## Running a calculation

Press **Run calculation**. The bulk crystal, the slab and then every starting position relax in turn, and the viewer shows the one in progress. A calculation can be cancelled while it runs. Other people's runs may be ahead in the queue.

## Reading the results

- **Headline** shows the energy at the best position and its site label.
- **Site ranking** lists every position tried, best first. Click a row to play its relaxation.
- **Relaxation** plots energy and largest force against step. Both should level off.
- **Vibrational analysis** lists the modes. Imaginary modes appear as negative frequencies.
- **Gibbs free energy** splits ΔG into electronic energy, zero-point energy, heat and entropy, with the reference gases.

## Site labels

A label such as O2c names the surface atom at the site and how many neighbours it has. O2c is an oxygen with 2 neighbours, the bridging oxygen on rutile (110). O3c is an in-plane oxygen with 3. Ti5c is a titanium with 5 neighbours, one fewer than in the bulk, so it can bind a molecule.

## Downloads

| File | Contents |
|---|---|
| Run folder (.zip) | Everything, including inputs and logs |
| Trajectory (.xyz) | Every step of the best site's relaxation |
| Results (.csv, .json) | The numbers |
| Structure (.cif, POSCAR) | The relaxed structure |

## Sharing a run

**Visibility** decides who can open a run. Private runs are yours alone. Shared link lets anyone signed in open it with its address.
