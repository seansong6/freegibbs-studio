# Troubleshooting

## A run is missing

Finished runs are saved in the browser that made them, so they stay in **My Runs** after the site restarts. A run still going at a restart is lost. Another browser, or this one after its data is cleared, needs the file from **Download**.

## The slab is too large

Use a smaller supercell or a thinner slab. The public site allows 100 atoms.

## The uploaded file is refused

The file must be a bulk crystal in CIF or POSCAR format, up to 500 kB and 200 atoms, with every site fully occupied. A slab is refused because the slab is cut here.

## The facet and termination do not build a slab

Try another termination number, starting from 0. Some facets have only one.

## Warning: adsorbate barely moved

The molecule started too far away to feel the surface and stayed there, so the energy does not describe binding. Look at the other rows of the site ranking, or allow more sites per position type.

## Warning: desorbed

The molecule drifted away from the surface. That position does not bind it.

## Not converged

The forces were still above fmax at the last step. Run again with more steps, or start from a better structure.

## Imaginary frequencies

The structure is not a true minimum. One small imaginary frequency is often numerical noise. Several, or a large one, mean the zero-point energy, entropy and free energy should not be used.

## A run is waiting

One calculation runs at a time for everyone. A pathway ahead in the queue can take a long time.

## A calculation stopped after 15 minutes

Each stage has a 15-minute limit on the public site. Use fewer sites, fewer orientations or a smaller slab.

## The product is not the expected molecule

Molecules are named from their bonds after relaxing. If an edited HCOO relaxes into COOH, the hydrogen moved, or was placed nearer the oxygen. Undo the edit and drop it on the other side.
