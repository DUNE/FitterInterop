# Fitter validations

Instructions and agreed conventions for validation across fitters.

## Validation philosophy

Fitters must validate that their internal prediction machinery produces the expected spectra at dial knot values. Predictions at dial values between knots do not need to agree, because they depend on each fitter's interpolation method. Likelihood scans and other fitter outputs are also not required to agree.

This validation checks that fitters consume and interpret systematic weights as expected, while allowing different analysis choices.

Fitters are encouraged to compare outputs further downstream of the spectra variations at knot values. These comparisons can show how different analysis choices affect oscillation parameter inference, but agreement is not required.

## Comparison Against FitNTuple Hist

Each fitter must compare its prediction against the validation histograms included in the FitNtuple. This is the required baseline check.

## Fitter-to-fitter comparison

The repository contains a validation script, **[script name to be added]**, that can compare outputs from different fitters and compare fitter outputs with the validation histograms in the FitNtuple.

Fitters should also compare their outputs with one another where needed. For example, FitNtuple histograms cannot validate oscillation weighting, so fitter-to-fitter comparisons may be needed for that stage. These comparisons support downstream checks; they are not required to agree where fitters make different analysis choices.

## Validation output structure

Validation output files should organize the central-value prediction and systematic variations as follows:

```text
<projname>/cv_pred
<projname>/<systname>/var_pred_k0
<projname>/<systname>/...
<projname>/<systname>/var_pred_kN
```

Here, `<projname>` identifies the projection, `<systname>` identifies the systematic, and `k0` through `kN` identify the variation at each knot. **[Confirm the exact ROOT directory and histogram naming convention, if this outline is not already definitive.]**

