# Reflectarray-Assisted Radar Gesture Sensing for Touchless Access: Principles, Design, and Demonstration

This repository contains tutorial-style code for the signal-processing and gesture-classification pipeline used in the paper **“Reflectarray-Assisted Radar Gesture Sensing for Touchless Access: Principles, Design, and Demonstration.”**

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
| Doppler FFT length | 128 (64 chirps, zero-padded) |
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
Selected range bin ± 4 neighboring bins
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

The range bin with the largest motion variance is selected. The selected bin and the four adjacent bins on either side are retained for Doppler processing.

This provides a range gate of up to nine bins (about 18 cm) centered on the strongest motion-dependent range location.

The search is restricted to an apparent-range interval set by `RANGE_MIN_M` and `RANGE_MAX_M`. Apparent range is half the radar-RIS-hand-RIS-radar path. The notebook searches 1.4 m to 2.0 m for the case-study instances, where the hand is near 1.5 m. An interval that misses the hand pins the gate to the edge of the interval and degrades the features, so set it from the geometry of your own recordings.

### 3. Doppler processing

Within the range gate, the chirp-wise mean is removed, a Hann window is applied across the 64 chirps of each frame, and a 128-point (zero-padded) Doppler FFT is computed. Power is summed over the gated range bins and averaged over the three receive channels. The motion features are computed from the nonzero-Doppler response so that static clutter does not dominate the representation.

---

## Gesture Features

Each instance is represented using four physically interpretable features.

### Peak Motion Power

The maximum nonzero-Doppler power observed across the gesture interval, expressed relative to a common dataset reference.

This captures the overall strength of the measured motion response.

### Repetition Frequency

The dominant frequency of the motion-power time series, taken from a Hann-windowed periodogram between about 0.2 Hz and 2.5 Hz.

This helps identify repeated activities such as waving. Because the motion power ignores the sign of the velocity, one back-and-forth cycle can produce two power peaks, so this frequency need not equal the repetition rate of the hand.

### Periodicity

The fraction of the in-band periodogram power that lies in the dominant frequency bin and its two neighbours.

A steadily repeating motion concentrates its power around one frequency and scores high. A short isolated event can also score high, so this feature is read together with the others.

### Motion Peak Count

The number of distinct motion-energy peaks detected during the gesture interval.

This provides a simple measure of the number of discrete or repeated motion events.

The resulting feature vector is

```text
x = [
    peak_motion_power,
    repetition_frequency,
    periodicity,
    motion_peak_count
]
```

---

## Classifier

The notebook uses a **K-nearest-neighbor (KNN)** classifier with:

```text
k = 3
distance = Euclidean
voting = inverse-distance weighted
```

Features are standardized before classification, with the scaling fitted on the training portion of each cross-validation fold. The main evaluation is leave-one-instance-out.

The purpose of the classifier is intentionally modest: the paper does not attempt to optimize gesture-recognition performance using a deep neural network. Instead, the low-dimensional classifier tests whether the RIS-assisted measurements preserve physically meaningful and separable gesture information.

---

## Dataset Organization

The dataset is arranged as **one folder per gesture, one `.npy` file per instance**.

```text
GestureDataset/
├── CaseStudy/              the instances reported in the paper
│   ├── Still/              33 instances
│   ├── Wave/               34 instances
│   ├── Swipe/              67 instances
│   └── instances.csv       frame interval of each instance within its recording
└── Archive/
    └── P01_Rear/           earlier separately recorded trials (not used by the notebook)
```

### Case-study instances (`CaseStudy`)

These are the 134 instances behind the three-class results in the paper. They were cut from three continuous recordings, one per activity, after discarding the first 5 s of each:

- **Still** and **Wave**: consecutive 5 s instances of 65 frames.
- **Swipe** (vertical swipes): one instance per swipe, cut at the midpoints between detected swipe events, so the length varies from 13 to 63 frames.

The files hold 16-bit ADC counts with the mid-scale value removed. The loader divides them by the ADC full scale (4095).

The hand is near 1.5 m, and the notebook searches for the range gate from 1.4 m to 2.0 m.

### Archived trials (`Archive/P01_Rear`)

This folder holds 100 earlier trials of about 5 s each (20 each of still, wave, horizontal swipe, push, and pull) from a different session, with the hand closer to the module. The notebook does not use them. They remain available for exploration; a gate search interval of about 1.0 m to 1.6 m suits them.

### Results to expect

Leave-one-instance-out cross-validation on the 134 case-study instances gives an accuracy of **96.3%** and reproduces the confusion matrix in the paper:

| Actual | Still | Wave | Swipe |
|---|---:|---:|---:|
| Still | 33 | 0 | 0 |
| Wave | 0 | 32 | 2 |
| Swipe | 1 | 2 | 64 |

The instances of each class come from one continuous recording, so every held-out instance has neighbours from the same recording in the training set. The figure should therefore not be read as the accuracy in a new session or geometry.

---

## Tutorial Notebook

The main tutorial notebook is:

```text
FMCW_Gesture_Classification_Tutorial.ipynb
```

It demonstrates:

1. loading the raw `.npy` radar instances,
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

### 2. Check the dataset location

The notebook reads the supplied data through a path relative to the repository root:

```python
DATA_DIR = Path("GestureDataset") / "CaseStudy"
```

Start Jupyter from the repository root, or change this path.

### 3. Classes

The exercise uses `Still`, `Wave`, and `Swipe`.

### 4. Run the notebook

Start Jupyter:

```bash
jupyter notebook
```

and open:

```text
FMCW_Gesture_Classification_Tutorial.ipynb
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

The number of frames depends on the duration of each instance. Files may hold floating-point samples or integer ADC counts.

If your collection script stores the dimensions in a different order, the notebook attempts to identify and transpose common layouts automatically.

---

## Using Your Own Recordings

To process another dataset:

1. arrange it as one folder per gesture with one `.npy` file per instance,
2. update `GESTURE_DIRS` and `CLASS_LABEL_MAP`,
3. set the FMCW timing and frequency parameters to match the radar configuration, and
4. set `RANGE_MIN_M` and `RANGE_MAX_M` from the recording geometry.

If several instances are cut from one continuous recording, hold out whole recordings during evaluation instead of single instances.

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
  title   = {Reflectarray-Assisted Radar Gesture Sensing for Touchless Access: Principles, Design, and Demonstration},
  author  = {Mansoori, Amirbahador and Visser, Joshua and Mansour, Raafat R. and Shaker, George},
  note    = {Manuscript},
}
```

Update the BibTeX entry with the final venue, year, volume, pages, and DOI once the paper is published.

---

## Authors

- Amirbahador Mansoori
- Joshua Visser
- Raafat R. Mansour
- George Shaker

Department of Electrical and Computer Engineering  
University of Waterloo  
Waterloo, Ontario, Canada

---

## Research Scope

This code is intended to illustrate the signal-processing and classification methodology used to test whether RIS-redirected 60 GHz radar measurements retain fine-motion information.

It should not be interpreted as a production-ready smart-door controller or as evidence of population-level gesture-recognition performance.
