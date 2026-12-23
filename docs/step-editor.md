# Step Editor

A reaction built by hand, one relaxed state at a time.

## Starting a reaction

Open **Step Editor** and choose a finished run, then one of its structures. An adsorption run gives a surface with a molecule on it. A bare surface works too. With no finished run, run an adsorption energy in the Workbench first.

## Editing a structure

- **Add hydrogen:** drag the H onto an atom. The side it is dropped on is the side it goes on.
- **Move the molecule:** drag it to another surface atom.
- **Remove atoms:** select them, then press **Remove**. Selecting a surface oxygen offers **Remove this O**, which makes an oxygen vacancy.
- **Undo last edit** steps back.

Grey atoms are held fixed and cannot be edited. One step takes up to 4 edits, and a molecule can hold up to 20 atoms.

## Relaxing a step

Press **Relax from here**. The edited structure relaxes first and its result appears as soon as it is ready. A search then places the same molecule on other positions of the bare surface, to see whether a better one exists. **Stop searching** ends the search and keeps the first result.

The search is skipped when two separate pieces are on the surface.

## Reading a step

- The product is named from its bonds after relaxing. HCOO and COOH contain the same atoms, so the place where the hydrogen is dropped decides which one forms.
- The step energy is the change from the previous state, with added or removed atoms counted against H₂, H₂O and CO₂ gas.
- A gap below 0.05 eV between your position and the best one found is within the model's noise.

The trail under the title shows the route so far. Select any state to return to it.

## Limits of step energies

Step energies are electronic energies. They leave out vibrations, temperature and entropy, and there are no reaction barriers yet, so they show which states are lower, not how fast a step goes.
