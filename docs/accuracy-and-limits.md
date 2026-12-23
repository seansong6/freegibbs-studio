# Accuracy and limits

## What results are good for

Results are predictions of a machine-learned potential, not DFT or experiment. Use them to compare surfaces, positions and molecules, and to choose what is worth a DFT calculation. A difference of several tenths of an eV from DFT is not unusual.

## Comparing results

- Compare energies only within one model. Each model has its own energy scale.
- Compare with a published value only when the reference state, facet, site, coverage and functional match.
- The same calculation on different hardware can differ by about 0.02 eV, and near ties can change which site wins.

## Not calculated yet

- Reaction barriers and rates. A downhill step may still be slow.
- Solvent, electric potential and applied field.
- Free energies for steps built in the Step Editor.
- An accuracy ranking of the models.

## Limits on the public site

| Limit | Value |
|---|---|
| Model | Orb-v2, on a shared CPU |
| Slab size | 100 atoms with the adsorbate |
| Positions | 2 per position type, 24 starting structures in total |
| fmax | 0.05 eV/Å or larger |
| Relaxation steps | 300 |
| Guests | 1 run at a time, 10 a day, and 3 runs between all guests |
| Signed-in users | 2 runs at a time, 20 a day |

## Saved runs

Runs are private to you, or to this browser for a guest, unless shared by link. The site clears all runs when it restarts, so download anything worth keeping.
