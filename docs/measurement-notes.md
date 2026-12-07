# Measurement limitations and next steps

The original record includes timing, power, noise margin and AC gain measurements. These numerical results are intentionally not presented as validated conclusions in the README.

- Recheck delay edge selection, crossing order and reference thresholds; the original record contains negative delay values.
- Verify the input pulse amplitude and source configuration against the actual testbench.
- Recalculate noise margins from consistent voltage units and slope = -1 crossings.
- Confirm the power measurement scope and averaging interval; the unloaded ADE screenshot and summary table need reconciliation.
- Verify rise/fall time edge selection and thresholds, and distinguish diode-connected loading from inverter fanout.
- Interpret gain and phase margin only with a suitable loop-gain setup; AC magnitude and phase alone do not establish feedback stability margins.

The DC sweep values are transcribed from printed record pages 15 and 17. Images are extracted from PDF pages 12, 14, 18, 20, 22, 24, 26 and 28. The original simulations have not been rerun.
