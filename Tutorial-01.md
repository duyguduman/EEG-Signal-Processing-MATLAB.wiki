# Tutorial 01 — Visualizing a Synthetic Multichannel EEG Recording

[← Wiki Home](Home) · [← Tutorial 00: Generate Synthetic EEG](Tutorial-00) · [View the complete MATLAB script](https://github.com/duyguduman/EEG-Signal-Processing-MATLAB/blob/main/matlab/01_visualize_raw_eeg.m)

> **Important:** Every waveform and result shown in this tutorial comes from a **synthetic EEG simulation**, not from human recordings. Differences between eyes-closed (EC) and eyes-open (EO) conditions were intentionally introduced in [Tutorial 00](Tutorial-00); they are not experimental findings.

## What will we learn?

An EEG recording can contain thousands of measurements from dozens of electrodes. Before filtering data or estimating spectral power, we need to understand **what the numbers present**, **how to select meaningful parts of the recording**, and **how to read the resulting plots**.

We will move from a simple question—*what does one EEG channel look like over time?*—to a second question—*what frequencies contribute to that signal?*

By the end of this tutorial, you should be able to: 

1. Load a MATLAB EEG structure and check its dimensions. 
2. Construct a time vector from the sampling frequency.
3. Identify channels by electrode label rather than by row number.
4. Display many channels together without modifying the stored data.
5. Read a full recording alongside known EC/EO block boundaries.
6. Zoom into a short segment to see the shape of individual fluctations.
7. Understand the basic idea of the FFT, a Hann window, and a single-sided amplitude spectrum.
8. Compare two equal-length segments without confusing an amplitude spectrum with a **power spectral density (PSD)**.

**Full working code:** [`matlab/01_visualize_raw_eeg.m`](https://github.com/duyguduman/EEG-Signal-Processing-MATLAB/blob/main/matlab/01_visualize_raw_eeg.m). This page explains the most instructive parts; it does not duplicate every line.

---

## 1. Before you begin: our dataset and project folders

In [Tutorial 00](Tutorial-00), we created a recording with the following properties:

| Property | Value | Meaning |
|---|---:|---|
| Channels | 64 | One row per simulated electrode |
| Sampling frequency | 256 Hz | 256 samples per second, **per channel** |
| Recording duration | 120 s | Two minutes |
| Samples per channel | 30,720 | 256 × 120 |
| Data dimensions | 64 × 30,720 | Channels × time samples |
| Signal units | `uV` | Simulated microvolts |
| Experimental blocks | EC → EO → EC → EO | Four 30-second intervals |


You need MATLAB R2024 or a compatible recent release. The tutorial uses built-in MATLAB functionality and does not require EEGLAB. The EEG file is already included in the repository, or you can regenerate it by running Tutorial 00.

Keep your MATLAB **Current Folder** set to the repository's `matlab` directory:

```text
EEG-Signal-Processing-MATLAB/
├── data/
│   ├── electrodes.tsv
│   └── synthetic_eeg_64ch.mat
├── figures/
└── matlab/
    ├── 00_generate_synthetic_eeg.m
    └── 01_visualize_raw_eeg.m
```

Run the complete tutorial:

```matlab
run('01_visualize_raw_eeg.m')
```

Or use **Run Section** in the MATLAB Editor. Sections are marked with `%%`; if a later section needs variables defined earlier, execute those earlier sections first.

### How does the script find the data?

```matlab
root = fileparts(pwd);
dataFile = fullfile(root, 'data', 'synthetic_eeg_64ch.mat');
figureFolder = fullfile(root, 'figures');
```

- `pwd` gives MATLAB's current folder—for example, `.../EEG-Signal-Processing-MATLAB/matlab`.
- `fileparts(pwd)` moves **one folder up**, to the repository root.
- `fullfile` combines the path components in a way that works on different operating systems.
- The script checks that the EEG file exists and creates `figures/` if needed.

**Why this matters:** A path error is not an EEG analysis error. If MATLAB reports that the file cannot be found, check the **Current Folder** before changing the analysis code.

---

## 2. What is stored inside an EEG file?

MATLAB can group related information using a **structure**. In our data file, the structure is called `eeg`.

```matlab
S = load(dataFile, 'eeg');
eeg = S.eeg;

X = double(eeg.data);
Fs = double(eeg.srate);
labels = string(eeg.chanlabels(:));

[nCh, nSamples] = size(X);
```

Here:

- `eeg.data` holds the signals themselves.
- `eeg.srate` tells us how fast they were sampled.
- `eeg.chanlabels` contains the names of the electrodes.
- `X` is the numerical matrix we will plot.
- `double` converts the stored signal values from single precision to double precision for numerical operations.

Imagine a spreadsheet with **64 rows** and **30,720 columns**. Row 1 contains the entire signal of one channel; column 1 contains the values of all channels at the first time point.

Mathematically, we can describe the data matrix as:

```math
X \in \mathbb{R}^{C\times N}
```

where $C$ is the number of channels and $N$ the number of samples. For this recording, $C=64$ and $N=30,720$.

The script also checks that channel names match the data rows, the sampling frequency is valid, and the data do not contain `NaN` or `Inf` values. These are **basic integrity checks**, not a complete EEG quality-control procedure.

**Try it:**

```matlab
size(X)
labels(1:8)
X(1,1:10)
```

The final command prints the first ten amplitude samples of the first channel. At this stage they are just numbers; plotting helps us understand how they change over time.

---

## 3. How do sample numbers become seconds?

A computer stores individual samples, not a continuous line. To plot EEG against time, we assign a time value to each sample. 

The interval between consecutive samples is:

```math
\Delta t = \frac{1}{F_s}
```

With $F_s=256$ Hz:

```math
\Delta t = \frac{1}{256} = 0.00390625\ \mathrm{s}
```

So two neighboring samples are separated by about **3.91 milliseconds**.

We create the time vector with: 

```matlab
t = (0:nSamples-1) / Fs;
recordingDuration = nSamples / Fs;
```

The first sample is at **0 s**, the second at **0.00390625 s**, and the last one at approximately **119.9961 s**. That is expected: the dataset contains exactly 30,720 samples at 256 samples/s, covering a **120-second acquisition interval**. We do not need an extra sample at exactly 120 s.

An important distinction

- **Sampling frequency** (`Fs`) describes how densely we sample in time.
- **Number of samples** (`N`) describes how many values were recorded.
- **Duration** (`N/Fs`) describes how long the recording interval is.

We will later use the same sampling frequency to construct the **frequency axis** for the FFT.

---

# 4. How do we choose EEG channels?

A 64-channel recording is often too crowded to inspect all at once. We first choose **16 representative scalp electrodes** from different regions:

```matlab
selected = ["Fp1","Fp2","F3","F4","Fz","C3","Cz","C4", ...
            "P3","Pz","P4","O1","Oz","O2","T7","T8"];
```

The labels broadly indicate scalp positions: `Fp` is frontopolar, `F` frontal, `C` central, `P` parietal, `O` occipital, and `T` temporal. These are **electrode locations**, not direct measurements from a single anatomical brain source.

Why not simply write `X(1:16,:)`? Because electrode order depends on the dataset. Instead, we search for each channel **by name**:

```matlab
idx = zeros(numel(selected),1);
for k = 1:numel(selected)
    channelIndex = find(labels == selected(k), 1);
    assert(~isempty(channelIndex), 'Electrode not found.');
    idx(k) = channelIndex;
end
```

Next, we extract only the **5-10 s** interval:

```matlab
startTime = 5;
endTime = 10;
mask = (t >= startTime) & (t < endTime);

segment = X(idx, mask);
segmentTime = t(mask);
```

The variable `mask` is a logical selection: it is true for samples between 5 s (included) and 10 s (excluded). Because the interval is 5 seconds long, `segment` has **16 rows × 1,280 samples**.

**Try it:**

```matlab
size(segment)
segmentTime(1)
segmentTime(end)
```

Notice that the last time point is just *before* 10 s. This is consistent with how we generated the time vector.

---

## 5. Reading a multichannel EEG plot

If we plot 16 traces directly on the same axes, they can overlap. One common display technique is to shift each trace vertically by a different **display offset**.

```matlab
spacing = 85;                       % Display-only offset in uV
offsets = (0:numel(idx)-1)' * spacing;
stacked = segment + offsets;

plot(segmentTime, stacked', 'LineWidth', 0.8);
yticks(offsets);
yticklabels(selected);
set(gca, 'YDir', 'reverse');
```

## What does the number 85 mean?

It is **not an EEG standard**, a biological threshold, or an amplitude measured from the data. We chose 85 simulated microvolts as a convenient distance between neighboring traces **on the figure**. Increasing it separates the lines; decreasing it brings them closer together. 

The offset for the $k$-th displayed channel is:

```math
o_k=(k-1)\,d
```

where $d$ is the chosen spacing. The displayed line is therefore:

```math
x_{k,\mathrm{display}}(t)=x_k(t)+o_k
```

The **original `X` matrix remains unchanged**. In other words, this is a visualization technique, not a preprocessing step.

The command `set(gca,'YDir','reverse)` makes the first selected electrode appear at the top of the graph. Because the vertical scale has been shifted, the Y-axis tick labels indicate **channel positions**, not absolute voltage values.

![Multichannel synthetic EEG traces from 5 to 10 seconds](https://raw.githubusercontent.com/duyguduman/EEG-Signal-Processing-MATLAB/main/figures/01_raw_traces.png)

*Figure 1. Sixteen selected channels, displayed with vertical offsets over a five-second interval. All traces are synthetic.*

### What should you look for?

Ask three questions: Do different channels have different waveforms? Are there large transient events? Does the apparent channel ordering agree with the names on the vertical axis?

**Specific to our simulation:** A synthetic eye-blink event was inserted at **7.2 s**, which falls inside this 5–10 s plot. It may be easier to see at frontal electrodes, although common-average referencing also changes how artifacts appear across channels.

**Do not conclude** that a larger vertical position means higher EEG amplitude. The channel traces have been deliberately shifted for display.

---

## 6. One channel over the entire recording: what are EC and EO blocks?

Short excerpts reveal waveform detail, but they hide how the recording changes over time. To see the full experiment, we select the **O2 occipital electrode** and display all 120 seconds.

```matlab
channelToShow = "O1";
ch = find(labels == channelToShow, 1);
y = X(ch,:);
```

In the generator, the recording was divided into four **artificially assigned** conditions:

| Time (s) | Condition |
|---|---|
| 0-30 | Eyes closed (EC) |
| 30-60 | Eyes open (EO) |
| 60-90 | Eyes closed (EC) |
| 90-120 | Eyes open (EO) |

These labels tell us **how the simulation was programmed**. They were not inferred from physiological measurements.

MATLAB uses `patch` to draw light-colored background rectangles for each block, and `xline` to mark boundaries. The actual 01 waveform is plotted on top.

![Full O1 synthetic EEG with alternating EC and EO blocks](https://raw.githubusercontent.com/duyguduman/EEG-Signal-Processing-MATLAB/main/figures/01_O1_full_recording.png)

*Figure 2. The synthetic 01 channel across the full recording, with alternating eyes-closed and eyes-open blocks.*

### Why did we choose O1?

Tutorial 00 intentionally made an **alpha-like component** stronger at posterior scalp locations during EC periods. O1 is a useful example for examining that simulated pattern.

However, a **120-second time-domain trace alone does not quantify alpha activity**. Fast oscillations become visually compressed at this scale. We will zoom in and then examine the frequency content. The apparent amplitude may also be affected by simulated noise and artifacts.

---

## 7. Zooming in: seeing individual fluctations

To inspect the waveform more closely, we extract **6-7 s** from O1: 

```matlab
zoomStart = 6;
zoomDuration = 1;
zoomEnd = zoomStart + zoomDuration;

zoomMask = (t >= zoomStart) & (t < zoomEnd);
zoomTime = t(zoomMask);
zoomSignal = X(ch, zoomMask);

plot(zoomTime, zoomSignal);
```

At 256 Hz, this one-second segment contains **256 amplitude measurements**. They are connected by lines to make the shape easier to visualize.

![One-second synthetic O1 EEG waveform](https://raw.githubusercontent.com/duyguduman/EEG-Signal-Processing-MATLAB/main/figures/01_O1_zoom.png)

*Figure 3. A one-second excerpt from the same synthetic O1 channel during an EC block.*

What does a rhythm's frequency mean? A **10 Hz** oscillation completes approximately  **10 cycles in one second**. Its period is: 

```math
T=\frac{1}{f}=\frac{1}{10}=0.1\ \mathrm{s}
```

A real-looking EEG trace is not a perfect sine wave: multiple components, random fluctations, and artifacts overlap. **Do not try to count the exact number of alpha cycles** in this unfiltered, mixed signal. We use this example to develop intuition about time scales.

Also note that zooming in changes **only the displayed interval**. It does not increase sampling frequency or recover information that was never sampled.

---

## 8. Two ways to look at one signal: time versus frequency

So far, each graph has shown **amplitude (µV)** versus **time(s)**. This is the *time domain*. It answers: *When does the signal become positive, negative, or suddenly change?*

A different question is: *Which oscillation frequencies contribute to this signal?* The *frequency domain* helps answer that question. 

Imagine adding a slowly fluctating wave to a faster oscillation. Their mixture may look complicated in the time domain, but a Fourier representation can help identify the frequencies present. 

The **Discrete Fourier Transform (DFFT)** decomposes a finite sequence into sinusoidal frequency components. MATLAB's `fft` function is an efficient way to compute it.

A commonly used DFT convention is: 

```math
X[k]=\sum_{n=0}^{M-1}x[n]\,e^{-j2\pi kn/M}
```

For beginners, the key interpretation is: 

- `x[n]` is the recorded amplitude at sample `n`.
- `X[k]` is a **complex Fourier coefficient** at frequency bin `k`.
- The coefficient contains amplitude and phase information.
- Taking `abs(X[k])` gives the coefficient's **magnitude**.

The frequency corresponding to bin $k$ is:

```math
f_k=\frac{kF_s}{M}
```

Here $M$ is the number of samples in the **selected segment**, which can be much smaller than the full recording's sample count.

---

## 9. Choosing a segment for the FFT

We select O1 during a **20-second EC interval**, from **5 to 25 s**:

```matlab
fftStart = 5;
fftEnd = 25;
fftMask = (t >= fftStart) & (t < fftEnd);

signalEC = X(ch, fftMask);
signalEC = signalEC - mean(signalEC);
M = numel(signalEC);
df = Fs / M;
```

Why these choices?

- The interval is entirely within the first EC block.
- It avoids comparing segments with different conditions within the same Fourier transform.
- Its 20-second duration gives **5,120 samples** and a frequency-bin spacing of **0.05 Hz (256 Hz/5,120)**.
- Subtracting `mean(signalEC)` removes the segment's average voltage (**DC component**) before the spectral analysis.

The FFT frequency-bin spacing is:

```math
\Delta f=\frac{F_s}{M}=\frac{256}{5120}=0.05\ \mathrm{Hz}
```

**Important:** A bin spacing of 0.05 Hz does *not* mean that every pair of oscillations separated by 0.05 Hz can be relaibly distinguished. The actual ability to separate components also depends on the segment duration, window, noise, and signal properties.

A longer segment gives more densely spaced FFT frequency bins, but one spectrum summarized the entire interval. It cannot show *when*, within those 20 seconds, a brief change happened. This motivates the time-frequency methods in later tutorials. 

---

## 10. Why apply a Hann window before the FFT? 

The fourier transform of a finite excerpt implicitly treats that exceprt as one period of a repeating signal. If its start and end do not meet smoothly, the artificial discontinuity can spread energy into neighboring frequencies. This is called **spectral leakage**.

A **Hann window** gradually reduces the signal toward zero at the segment boundaries, reducing sıme leakage caused by those edges.

For $M$ samples, the symmetric Hann window used in our code is:

```math
w[n]=\frac12-\frac12\cos\!\left(\frac{2\pi n}{M-1}\right),\quad n=0,\ldots,M-1
```

In MATLAB:

```matlab
n = 0:M-1;
window = 0.5 - 0.5*cos(2*pi*n/(M-1));
windowedEC = signalEC .* window;
Y = fft(windowedEC);
```

The multiplication `.*` applies the window **sample by sample**.

The window is not a band-pass filter. It does not choose an EEG frequency band. It changes how a **finite segment** contributes to the FFT, balancing leakage reduction against a broader spectral main lobe. Windowing does not eliminate leakage entirely.

---

## 11. From Fourier coefficients to a one-sided amplitude spectrum

The FFT returns complex coefficients for both positive and negative frequencies. For a **real-valued** signal, the negative-frequency part is related to the positive-frequency part by conjugate symmetry. We can therefore show how the nonnegative side alone.

Our code uses:

```matlab
A = abs(Y(1:floor(M/2)+1)) * 2 / sum(window);
A(1) = A(1)/2;

if mod(M,2) == 0
    A(end) = A(end)/2;
end

f = (0:floor(M/2))*Fs/M;
```

Let's unpack the lines: 

1. `abs(Y(...))` extracts the magnitudes of the Fourier coefficients for **0 Hz through the Nyquist frequency**.
2. The factor **2** accounts for the corresponding negative-frequency components for bins strictly between DC and Nyquist.
3. `sum(window)` compensates for the window's amplitude reduction (**coherent gain**) when examining a resolved sinusoidall component.
4. The **DC bin** (`A(1)`) and, for an even number of samples, the **Nyquist bin** (`A(end)`) are not doubled, because they do not have distinct negative-frequency partners in the same way.
5. `f` gives the corresponding frequencies, in hertz.

Since $F_s=256$ Hz, the Nyquist frequency is:

```math
f_{\mathrm{Nyquist}}=\frac{F_s}{2}=128\ \mathrm{Hz}
```

The figure deliberately displays only **0-40 Hz**  to focus on the simulated low-frequency EEG rhythms. The FFT was **not** limited to 40 Hz.

![O1 single-sided FFT amplitude spectrum for a synthetic EC segment](https://raw.githubusercontent.com/duyguduman/EEG-Signal-Processing-MATLAB/main/figures/01_O1_fft_spectrum.png)

*Figure 4. FFT amplitude spectrum calculated from a 20-second synthetic eyes-closed O1 segment.*

### What can we conclude from this figure?

Peaks suggest that some frequencies make stronger contributions to the selected excerpt. In this dataset, an alpha-like component around 10 Hz was intentionally generated, while lower-frequency and broadband components were also added.

But **this is not a PSD estimate**. The spectrum reports a particular scaling of FFT magnitudes; broadband components and sinusoidal peak amplitudes do not have identical interpretations. For rigorous band-power estimation and comparisons, we will introduce **power spectral density**, window normalization for power, and Welch's method in the future Tutorials.

---

## 12. Comparing eyes-closed and eyes-open segments

Now we repeat the same calculation for a **20-second EO segment (35-55 s)**. We compare it with our previous **20-second EC segment (5-25 s)**.

| Step | Eyes closed | Eyes open |
|---|---|---|
| Electrode | O1 | O1 |
| Segment | 5–25 s | 35–55 s |
| Duration | 20 s | 20 s |
| Samples | 5,120 | 5,120 |
| Pre-FFT steps | Remove mean, apply Hann window | Same |
| Spectral plot | Single-sided amplitude | Same |

```matlab
eoMask = (t >= 35) & (t < 55);
signalEO = X(ch, eoMask);
signalEO = signalEO - mean(signalEO);

assert(numel(signalEO) == M, ...
    'EC and EO segment lengths do not match.');

windowedEO = signalEO .* window;
Yeo = fft(windowedEO);
Aeo = abs(Yeo(1:floor(M/2)+1)) * 2 / sum(window);
Aeo(1) = Aeo(1)/2;
if mod(M,2) == 0
    Aeo(end) = Aeo(end)/2;
end
```

Both segments use the **same number of samples**, Hann-window construction, frequency axis, and amplitude scaling. This makes their spectra directly comparable as **descriptive visualizations** of equal-length excerpts.

The plot marks **8 Hz** and **13 Hz** with dashed vertical lines. These mark an approximate conventional alpha range; they do not filter or modify the data.

![Synthetic O1 EC versus EO FFT amplitude comparison](https://raw.githubusercontent.com/duyguduman/EEG-Signal-Processing-MATLAB/main/figures/01_EC_EO_fft_comparison.png)

*Figure 5. A comparison of equal-length EC and EO synthetic segments in the frequency domain.*

### How should we interpret the difference? 

Tutorial 00 explicitly made the posterior alpha-like signal **stronger during EC** than EO. Therefore, a stronger contribution near the alpha range in the EC spectrum is an **expected consequence of the simulation design**—not a newly discovered physiological effect.

Avoid these interpretations: 

- **“This proves that closing the eyes increased alpha in participants.”** There are no participants.
- **“The taller peak means the same amount of additional spectral power.”** We plotted amplitudes, not PSD or integrated band power.
- **“Everything between 8 and 13 Hz is a pure neural alpha rhythm.”** The signal also contains colored noise, overlapping simulated components, and artifacts.

A future analysis should also ask whether the result remains consistent across **multiple windows or simulated realizations**, rather than relying only on one pair of excerpts.

---

## 13. Saving figures reproducibility

The script saves each figure in three formats. The output images are stored in [`figures/`](https://github.com/duyguduman/EEG-Signal-Processing-MATLAB/tree/main/figures). The Wiki figures above link to those same generated images, so the explanatory page and the repository's code outputs remain consistent.

---

## 14. Try it yourself

These exercises require **no new toolbox**. Change parameters in a working copy of the script and regenerate the relevant figure.

**Exercise A: Choose another channel.** Change:

```matlab
channelToShow = "F3";
```

Does the full-recording waveform look different from O1? Why might the simulated posterior alpha weighting matter?

**Exercise B: Change the displayed duration.** Set `startTime = 5; endTime = 8;`. How many samples now appear in `segment`? Can you identify the inserted blink near 7.2 s more easily?

**Exercise C: Adjust the trace spacing.** Change `spacing` from `85` to `40` or `120`. Which graph is easier to read? Did the underlying `X` data change?

**Exercise D: Compare FFT durations.** Try a clean 10-second EC interval instead of a 20-second interval and calculate `df = Fs/M`. What happens to the frequency-bin spacing? Keep the shorter interval inside one EC block.

**Exercise E: Zoom the frequency axis.** Change `xlim([0 40])` to `xlim([5 20])`. Did this change the FFT, or only the display?

**Exercise F: Inspect windowing.** Plot `window` and examine its values at the first and last samples. Why might tapering the edges affect the FFT?

### Check your understanding

1. Why is an EEG data matrix often organized as **channels × samples**?
2. What is the difference between selecting a shorter time segment and changing the sampling frequency?
3. Why do we search for `"O1"` by name instead of assuming a particular row number?
4. Why does a trace offset not represent the channel's original voltage?
5. What does FFT **bin spacing** tell us, and what does it *not* guarantee?
6. Why do we use the same analysis procedure for EC and EO?
7. Why is an FFT amplitude spectrum **not interchangeable** with a PSD?

---


## 15. Limitations and next steps

This tutorial deliberately uses a simple, interpretable simulation. Its main limitations are worth remembering:

- **Not physiological evidence:** The EC/EO differences and spatial patterns were imposed by the generator.
- **Simplified signal model:** The channels share synthetic latent components and do not represent validated brain sources or neural connectivity.
- **Artifacts remain relevant:** The waveform contains deliberately inserted blink, muscle-like, and channel-noise events. Common-average referencing may redistribute some artifact contributions.
- **FFT is a first look:** A single amplitude spectrum does not measure time-varying frequencies, provide a rigorous PSD estimate, or establish statistical significance.
- **Scalp location is not source location:** An electrode labeled `O1` is a scalp recording position, not a direct measurement of one isolated occipital neural generator.

**Coming next:** Tutorial 02 will cover **power spectral density (PSD)** and **Welch's method**. A separate tutorial will introduce **scalp topographic maps**, followed by time-frequency methods and, eventually, appropriately controlled connectivity examples.

---


### Source files

- [Tutorial 01 MATLAB script](https://github.com/duyguduman/EEG-Signal-Processing-MATLAB/blob/main/matlab/01_visualize_raw_eeg.m)
- [Tutorial 00 MATLAB generator](https://github.com/duyguduman/EEG-Signal-Processing-MATLAB/blob/main/matlab/00_generate_synthetic_eeg.m)
- [Synthetic EEG dataset](https://github.com/duyguduman/EEG-Signal-Processing-MATLAB/blob/main/data/synthetic_eeg_64ch.mat)
- [Generated figures](https://github.com/duyguduman/EEG-Signal-Processing-MATLAB/tree/main/figures)

**Author:** Duygu Duman  
**Project:** [EEG Signal Processing with MATLAB](https://github.com/duyguduman/EEG-Signal-Processing-MATLAB)

