# Fitter inputs

Instructions and agreed conventions across all relevant working groups for the input files consumed by fitters.

## Input files/format

Fitters should read *FitNtuple* files, produced by **[script name to be added]**. This script takes full, hierarchical, spill-level Standard Record files and produces flat, event-level RNTuple files. It serves two purposes:

- For ND files, it matches true and reconstructed events at the spill level and produces matched event-level entries.
- For both ND and FD files, it applies selection cuts and removes unnecessary information (minimal required truth and reco info). 

FitNtuples also contain variation histograms to be used for fitter validation. Contains a histogram per knot, per systematic, per sample. 

## Selections

Selections are applied to hierarchical, spill-level files using [duneanasel](https://github.com/DUNE/duneanasel/tree/ana/MaCh3Winter26). Selection pass/fail results are stored as integers in the `reco.sample` field. The mapping from integer values to samples can be found in **[mapping location to be added]**.

## Systematic weights

For each dial, the FitNtuple provides two arrays of identical length:

- **Knot values**, stored once in the metadata per dial rather than repeated for every event. These use the units natural to the dial.
- **Event weights**, stored for each event. Each weight corresponds to the knot value at the same position in the knot-values array.

The NuSystematics configuration YAML specifies the central value and prior width for each knot, in the same units as the knot array. Analysis code is expected to read that configuration and check that the knot values are in the expected order. Central values and prior widths are analysis choices, so they are not stored in the FitNtuple.

### Central-value corrections

Corrections may need to be applied to obtain the central-value prediction. The `SRTrueInteraction::xsec_cvwgt` field in the hierarchical files should contain the product of all necessary correction weights provided by NIUWG. This value is added to the **[FitNtuple field name to be added]** field in the FitNtuple.

To let fitters study the effect of these corrections, `SRDialWeights` may contain dials named `disable_CVWgt_XYZ`, which disable a relevant central-value correction contribution. At pull 0, the dial's weight is 1 (the correction is applied); at pull 1, its weight is the inverse of that contribution (the correction is removed). Dials whose names begin with `disable` are assumed to be outside the systematic uncertainty budget and should not be treated as systematic parameters by fitters.

