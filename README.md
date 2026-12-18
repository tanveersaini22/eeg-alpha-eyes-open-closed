# EEG alpha rhythm: eyes open vs. eyes closed

Python analysis of public resting-state EEG (PhysioNet EEG Motor Movement/Imagery dataset, subjects 1-5) comparing alpha-band (8-12 Hz) power at occipital channels (O1, Oz, O2) between eyes-open and eyes-closed conditions.

## Methods
- Loaded runs 1 (eyes open) and 2 (eyes closed) with MNE-Python
- Standardized channel names and applied the standard 10-05 montage
- Band-pass filtered at 1-40 Hz
- Estimated power spectral density with Welch's method
- Averaged alpha power (8-12 Hz) over O1, Oz, and O2 for each condition
- Compared conditions across subjects with a paired t-test on log-transformed alpha power

## Result
Alpha power was higher with eyes closed in 5 subjects (t = 4.7, p =0.009). With only 5 subjects, this is an exploratory analysis and not a firm conclusion.

## Tools
Python, MNE-Python, NumPy, Matplotlib, SciPy, Jupyter Notebook

## Files
- `eeg-alpha-analysis.ipynb`: the full analysis notebook
