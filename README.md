# Extending the Coverage of a 60 GHz FMCW Radar Using a Fixed-State RIS for Gesture Recognition

This repository contains tutorial-style code for the signal-processing and gesture-classification pipeline used in the paper **“Extending the Coverage of a 60 GHz FMCW Radar Using a Fixed-State RIS for Gesture Recognition.”**

The work investigates whether a compact reconfigurable intelligent surface (RIS), positioned approximately 2 cm from a 60 GHz FMCW radar, can redirect the sensing path into the rear half-space while preserving the micro-Doppler information required for gesture recognition. The proof-of-concept application is a two-sided touchless smart-door interface in which a single active radar node provides direct sensing on one side of a doorway and RIS-assisted sensing on the other.

---

## Overview

Conventional radar gesture interfaces are normally restricted to the native field of view of the radar. The proposed platform uses a fixed-state RIS to create an additional sensing path behind the forward-looking radar.

The compact system consists of:

- an **Infineon BGT60TR13C** 60 GHz FMCW radar,
- a **112-element fixed printed 1-bit RIS**,
- approximately **2 cm radar-to-RIS spacing**,
- a RIS phase distribution designed for a reflected direction of approximately **40°**, and
- a two-way sensing path of

```text
Radar → RIS → User → RIS → Radar
```

The study asks two separate questions:

1. **RIS attribution:** Does the engineered RIS improve the rear-region response compared with radar back-lobe radiation or a generic metal reflector?
2. **Gesture preservation:** Does the RIS-assisted propagation path retain enough fine-motion information to distinguish gestures?

---

### RIS attribution

Matched measurements were also performed using:

1. the engineered RIS,
2. no RIS, and
3. a same-size metal sheet.

The reported target-visibility metrics were:

| Condition | Range-peak prominence | Persistent detection | P99 contrast |
|---|---:|---:|---:|
| No RIS | 1.56 dB | 0.0% | 1.13 dB |
| Metal sheet | 3.27 dB | 12.8% | 1.55 dB |
| RIS | **5.50 dB** | **31.5%** | **1.76 dB** |

These measurements indicate that the RIS produces a more prominent and temporally persistent rear-region gesture response than either the radar-only configuration or a generic conductive reflector.

---

## Radar Configuration

The tutorial code uses the FMCW acquisition parameters reported in the paper.

| Parameter | Value |
|---|---|
| Radar | Infineon BGT60TR13C |
| TX / RX | 1 TX / 3 RX |
| Start frequency | 58.00 GHz |
| End frequency | 63.50 GHz |
| Bandwidth | 5.50 GHz |
| Samples per chirp | 184 |
| Chirps per frame | 64 |
| ADC sample rate | 2.00 MHz |
| Frame rate | 12.94 Hz |
| Chirp repetition time | 591.1 µs |
| Chirp acquisition time | 92.0 µs |
| Doppler FFT length | 64 |
| Range resolution | ≈ 2.73 cm |
| Maximum sampled range | ≈ 2.51 m |
| Maximum unambiguous radial velocity | ≈ 2.09 m/s |
| Radial-velocity resolution | ≈ 0.065 m/s |

---

## Signal-Processing Pipeline

The tutorial notebook follows the processing sequence used in the paper:

```text
Raw FMCW ADC data
        │
        ▼
Per-chirp mean removal
        │
        ▼
Hann window in fast time
        │
        ▼
Range FFT
        │
        ▼
Variance-based active range-bin selection
        │
        ▼
Selected range bin ± 2 neighboring bins
        │
        ▼
Doppler FFT across chirps
        │
        ▼
Nonzero-Doppler motion response
        │
        ▼
Four interpretable motion features
        │
        ▼
Feature standardization
        │
        ▼
K-nearest-neighbor classification
```

### 1. Range processing

For each chirp, the mean is removed to suppress the DC component. A Hann window is then applied along fast time before computing the range FFT.

### 2. Motion-based range selection

The target range is not selected using the strongest average reflector, because static clutter can dominate that criterion.

Instead, each candidate range bin is assigned a motion score based on the variance of the range-FFT magnitude over frames, receive channels, and chirps:

```text
S_motion(k) = Var{|X(k)|}
```

The range bin with the largest motion variance is selected. The selected bin and the two adjacent bins on either side are retained for Doppler processing.

This provides a five-bin range gate centered on the strongest motion-dependent range location.

### 3. Doppler processing

A 64-point Doppler FFT is performed across the 64 chirps in each frame. The motion features are computed from the nonzero-Doppler response so that static clutter does not dominate the representation.

---

## Gesture Features

Each trial is represented using four physically interpretable features.

### Peak Motion Power

The maximum nonzero-Doppler power observed across the gesture interval, expressed relative to a common dataset reference.

This captures the overall strength of the measured motion response.

### Action Repetition Frequency

The repetition rate estimated from the spacing between peaks in the motion-power time series.

This helps identify repeated activities such as waving.

### Periodicity

A measure of how consistently the motion-power time series repeats over time.

Wave gestures tend to exhibit stronger temporal periodicity than isolated swipe motions or still periods.

### Motion Peak Count

The number of distinct motion-energy peaks detected during the gesture interval.

This provides a simple measure of the number of discrete or repeated motion events.

The resulting feature vector is

```text
x = [
    peak_motion_power,
    action_repetition_frequency,
    periodicity,
    motion_peak_count
]
```

---

## Classifier

The paper uses a **K-nearest-neighbor (KNN)** classifier with:

```text
k = 3
distance = Euclidean
voting = uniform
```

Features are standardized before classification.

The purpose of the classifier is intentionally modest: the paper does not attempt to optimize gesture-recognition performance using a deep neural network. Instead, the low-dimensional classifier tests whether the RIS-assisted measurements preserve physically meaningful and separable gesture information.

---

## Dataset Organization

The tutorial notebook supports a **folder-per-gesture, file-per-trial** structure.

For example:

```text
GestureDataset/
└── P01_Rear/
    ├── HorizontalSwipe/
    │   ├── P01_Rear_HorizontalSwipe_Trial01.npy
    │   ├── P01_Rear_HorizontalSwipe_Trial02.npy
    │   └── ...
    ├── Pull/
    ├── Push/
    ├── Still/
    └── Wave/
```

Each `.npy` file is treated as one complete radar trial.

### Matching the paper's three-class experiment

The paper reports only:

```text
Still
Wave
Swipe
```

and combines horizontal and vertical swipes into the single `Swipe` class.

If the repository contains additional gesture folders such as `Pull` and `Push`, these can be used for exploratory experiments but should be excluded when reproducing the three-class results reported in the paper.

A paper-compatible class mapping would therefore be conceptually:

```python
CLASS_LABEL_MAP = {
    "HorizontalSwipe": "Swipe",
    "VerticalSwipe": "Swipe",
    "Still": "Still",
    "Wave": "Wave",
}
```

If only horizontal swipes are available in the current dataset, the notebook can still be run, but it does **not** exactly reproduce the 95-sample combined Swipe class reported in the paper.

---

## Tutorial Notebook

The main tutorial notebook is:

```text
FMCW_Gesture_Classification_Tutorial_DatasetStructure.ipynb
```

It demonstrates:

1. loading the raw `.npy` radar trials,
2. converting recordings to a consistent `[frame, RX, chirp, sample]` representation,
3. range processing,
4. motion-based range selection,
5. Doppler processing,
6. extraction of the four gesture features,
7. construction of a feature table,
8. feature standardization,
9. KNN classification, and
10. visualization and evaluation of the resulting gesture feature space.

---

## Python Requirements

The tutorial uses standard scientific Python packages:

```bash
pip install numpy pandas scipy matplotlib scikit-learn jupyter
```

Recommended:

```text
Python >= 3.10
NumPy
Pandas
SciPy
Matplotlib
scikit-learn
Jupyter
```

---

## Running the Tutorial

### 1. Clone or download the repository

Place the notebook and dataset in your working directory.

### 2. Configure the dataset location

In the notebook, update:

```python
DATA_DIR = Path(
    r"C:\Users\your_username\Documents\RIS\GestureDataset\P01_Rear"
)
```

to point to the participant directory on your system.

### 3. Configure the gesture folders

For the paper's three-class experiment, use only the relevant classes. For example:

```python
GESTURE_DIRS = {
    "HorizontalSwipe": DATA_DIR / "HorizontalSwipe",
    "Still": DATA_DIR / "Still",
    "Wave": DATA_DIR / "Wave",
}

CLASS_LABEL_MAP = {
    "HorizontalSwipe": "Swipe",
    "Still": "Still",
    "Wave": "Wave",
}
```

If a `VerticalSwipe` folder is available, it should also map to `Swipe`.

### 4. Run the notebook

Start Jupyter:

```bash
jupyter notebook
```

and open:

```text
FMCW_Gesture_Classification_Tutorial_DatasetStructure.ipynb
```

Run the cells sequentially.

---

## Expected Raw Data Shape

The loader converts each NumPy array into the canonical representation

```text
[frames, receive_channels, chirps, ADC_samples]
```

For the reported radar configuration, the final three dimensions are expected to be approximately

```text
[..., 3, 64, 184]
```

The number of frames depends on the duration of each recorded trial.

If your collection script stores the dimensions in a different order, the notebook attempts to identify and transpose common layouts automatically.

---

## Reproducing the Paper Versus Extending the Dataset

This repository can be used in two ways.

### Paper reproduction

Use:

```text
Still
Wave
Swipe
```

with the acquisition and classifier settings described above.

### Extended gesture experiments

Additional folders such as:

```text
Pull
Push
HorizontalSwipe
```

may be retained as separate classes to explore a larger gesture vocabulary.

Results from those experiments should be reported separately from the three-class results in the paper.

---

## Experimental Limitations

The paper is a proof-of-concept study rather than a population-level gesture-recognition benchmark.

Important limitations include:

- data were collected from a **single participant**,
- measurements used a **fixed experimental geometry**,
- only one fixed RIS state was evaluated,
- the classifier uses only four low-dimensional features,
- performance across participants, ranges, gesture styles, and environments remains to be established, and
- the compact radar placement partially blocks the RIS aperture.

Future work described in the paper includes larger multi-participant datasets, additional sensing geometries, richer classifiers, and electronically reconfigurable RIS operation.

---

## Smart-Door Interpretation

The proof-of-concept paper maps the three gesture classes to a two-sided touchless door interface:

| Gesture | Example door action |
|---|---|
| Still | Maintain current door state |
| Wave | Toggle open / closed |
| Swipe | Open and remain open |

The purpose of this example is to illustrate how a single compact radar–RIS sensing module could provide interaction regions on both sides of a doorway without requiring a second active radar node.

---

## Citation

If you use this code or build on this work, please cite the associated paper:

```bibtex
@article{mansoori_ris_gesture,
  title   = {Extending the Coverage of a 60 GHz FMCW Radar Using a Fixed-State RIS for Gesture Recognition},
  author  = {Mansoori, Amirbahador and Visser, Josh and Shaker, George and Mansour, Raafat R.},
  note    = {Manuscript},
}
```

Update the BibTeX entry with the final venue, year, volume, pages, and DOI once the paper is published.

---

## Authors

- Amirbahador Mansoori
- Josh Visser
- George Shaker
- Raafat R. Mansour

Department of Electrical and Computer Engineering  
University of Waterloo  
Waterloo, Ontario, Canada

---

## Research Scope

This code is intended to illustrate the signal-processing and classification methodology used to test whether RIS-redirected 60 GHz radar measurements retain fine-motion information.

It should not be interpreted as a production-ready smart-door controller or as evidence of population-level gesture-recognition performance.
