# Reaction Web

A full reaction pathway as a free energy diagram.

## Available pathways

**CO2 to methanol via formate** is calculated: CO2, HCOO, HCOOH, H2COOH, H2CO, H3CO, then methanol. The other presets, and pathways typed by hand, can be drawn but have no numbers yet, because their states depend on each other.

## Running a pathway

1. Keep the preset **CO2 to methanol via formate**.
2. Choose the material, facet, temperature and pressure. The defaults are Cu (211) at 500 K, the surface and temperature this route was published for.
3. Press **Run pathway**.

Every intermediate is placed, relaxed and vibrated, along with the gases. A pathway takes far longer than a single calculation, and it holds the queue while it runs.

## Reading the diagram

- Each level is the free energy of one state. The start, a clean surface with the feed gases, is zero.
- ΔG of a step is the difference between two neighbouring levels. Positive is uphill.
- The energy-determining step, marked EDS, is the step with the largest ΔG.
- Select a step to see its structure and vibrations.

One pressure applies to every gas. Published diagrams often use different pressures for each gas, so adjust before comparing.

## Microkinetic export

**Download CatMAP input** gives the formation energies, frequencies and elementary reactions in CatMAP's format, with a starter model file. H and OH are included, because a microkinetic model needs them even though the diagram counts hydrogen as ½ H₂.

Transition states are not calculated. Every step in the export behaves as if it had no barrier beyond its own ΔG, so rates mean nothing until barriers are added.
