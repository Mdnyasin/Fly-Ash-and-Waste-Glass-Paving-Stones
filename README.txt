Dataset: Fly-ash and waste-glass paving stones (13-run experiment)

Files
1. paving_stone_data_13_runs.csv
   The 13 experimental rows transcribed from Table 2 (page 7) of the submitted manuscript.
2. paving_stone_unique_compositions.csv
   Nine unique compositions calculated from the 13 rows. Response means and sample
   standard deviations are calculated by grouping runs with identical FA and FG settings.
3. README.txt
   This description.

Variables and units
- FA: fly-ash addition, percent of the fixed cement mass
- FG: fine waste-glass addition, percent of the fixed cement mass
- FA_kg and FG_kg: addition masses in kg
- Water absorption: 28-day value, percent
- Dry density: 28-day value, kg/m^3
- Compressive strength: 28-day value, MPa

Source and provenance
Values in the 13-run CSV are transcribed from Table 2, "Experimental 13-run dataset",
on page 7 of the supplied manuscript. They are not independently re-measured or
reconstructed from laboratory records. The manuscript reports that the 13 runs comprise
nine unique compositions, including five centre runs at FA=20%, FG=20%.

Important data-quality note
The manuscript discusses discrepancies between some values in the primary response
table and later prediction tables. This package preserves the Table 2 values exactly
as printed in the manuscript (including density 2123.4 for Run 3 and 2052.8 for Run 6).
Please use the manuscript's stated data-verification decisions consistently in any
re-analysis and do not silently substitute values from other tables.

Availability note
This is a convenience export of the experimental response table printed in the manuscript.
It is not the complete reproducibility archive described in Appendix A.3: the manuscript
lists additional provenance, code, validation outputs, and optimization results, but those
separate files were not included in the supplied PDF. Do not describe this ZIP as the
complete original archive or as a publicly hosted repository with a DOI.
