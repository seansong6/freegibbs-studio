# Methods and definitions

How every number is calculated.

## Machine-learned potentials

A machine-learned interatomic potential (MLIP) predicts energies and forces after training on DFT calculations. It is far faster than DFT and inherits the errors of its training data. The public site uses Orb-v2, trained on the MPtrj and Alexandria datasets at the PBE level.

## Surface construction

The bulk crystal is relaxed first. The slab is then cut at the chosen facet and termination, and its lower half is held at bulk positions by default. The slab relaxes on its own before anything is placed on it.

## Adsorbate placement

Exposed surface atoms define the on-top, bridge and hollow positions. The binding atom starts at roughly a covalent bond length above the surface. Every position relaxes separately, and the lowest energy wins.

## Adsorption energy (E_ads)

E_ads = E(slab with adsorbate) − E(clean slab) − E(isolated fragment)

Negative means it binds. The fragment is the bare atom or radical in vacuum, such as an H atom or an OH radical. Many papers use H₂ or H₂O gas instead, which shifts the value by several eV. ΔG_ads uses gas references.

## Oxygen vacancy formation energy (E_OV)

E_OV = E(slab with a vacancy) − E(slab) + ½ E(O₂)

Smaller means easier to remove. Each distinct surface oxygen is tried, up to the limit on sites. The O₂ energy comes from the same model and carries PBE's known O₂ error, so differences between surfaces are more reliable than single values.

## Vibrations (ZPE, H, S)

Each adsorbate atom is moved by 0.01 Å in every direction to find the vibrational frequencies, with the surface held still. The harmonic approximation turns them into zero-point energy (ZPE), enthalpy (H) and entropy (S).

Entropy depends mostly on the lowest frequencies, which are also the least certain. An imaginary frequency means the structure is not a true minimum.

## Gibbs free energy of adsorption (ΔG_ads)

ΔG = ΔE + ΔZPE + ΔH − TΔS, for forming the adsorbate from gases at the chosen temperature and pressure. Negative means favourable.

| Element | Reference |
|---|---|
| H | ½ H₂ |
| O | H₂O − H₂ |
| C | CO₂ − 2 H₂O + 2 H₂ |

The gases are treated as ideal, and calculated with the same model. Adsorbates containing other elements have no reference yet.

## Glossary

| Term | Meaning |
|---|---|
| Adsorbate | An atom or molecule on the surface, written with a star, as in OH* |
| Slab | A thin slice of crystal that stands in for a surface |
| Termination | Which atomic layer the slab ends on |
| Relaxation | Moving atoms downhill in energy until the forces are small |
| Coverage | How many adsorbates there are per surface site |
| Energy-determining step | The step of a pathway with the largest ΔG |
| Microkinetic model | A model that turns energies and barriers into reaction rates |
