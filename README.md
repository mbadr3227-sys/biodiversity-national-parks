# Biodiversity in National Parks

Analysis of endangered species data from the US National Parks Service,
covering 5,541 species across four national parks.

## Key findings

- **Mammals (17.0%) and birds (15.4%) have the highest conservation
  protection rates**; vascular plants the lowest (1.1%)
- Chi-square testing shows mammals and birds do not differ
  significantly from each other (p = 0.688), but mammals are
  significantly more protected than reptiles (p = 0.038)
- **The least-observed protected species** include the whooping crane,
  red wolf, and California condor — the populations where a decline
  would be hardest to detect
- Yellowstone recorded the most observations (1.44M), roughly three
  times Great Smoky Mountains (432K)

## Limitations

The data records *conservation designation*, not ecological risk.
Plants may be under-protected because they are under-studied rather
than because they are safer.

## Tools

Python · pandas · matplotlib · seaborn · scipy

## Files

- `biodiversity.ipynb` — full analysis
- `species_info.csv`, `observations.csv` — source data
