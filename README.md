# DIEP-Calc

DIEP-Calc estimates preoperative DIEP hemi-flap weight from two measurements on routine CT angiography (CTA):

- **H**: umbilicus–pubis distance on the midsagittal image (umbilicus to the superior border of the pubic symphysis)
- **T**: mean subcutaneous thickness at three points (medial, intermediate, lateral) on the axial image at the umbilicus, measured on each side

The flap outline is modeled as a vesica piscis (two circles of radius H centered at the umbilicus and the pubic symphysis).

```
Hemi-flap weight (g) = 1.1 × (1.2284 × H² × T) / 2 ≈ 0.676 × H² × T     (H and T in cm)
```

## Use

Open the calculator at the GitHub Pages address of this repository. It runs entirely in the browser. No data are sent or stored outside the user's own browser.

## Accuracy

In a retrospective single-institution cohort of 100 patients (200 hemi-flaps), the mean absolute percentage error was 6.3%, and 84.5% of predictions were within 10% of intraoperative weight. The calculator shows an approximate 95% range derived from the percentage limits of agreement in that cohort. The model has not been externally validated.

**For preoperative planning and patient counseling only. It does not replace clinical judgment, perforator assessment, or intraoperative decisions.**

## Citation

Buyuker C, Yu Z, Foppiani JA, et al. DIEP-Calc: a geometric model for preoperative DIEP flap weight estimation from routine computed tomographic angiography. Manuscript in preparation.
