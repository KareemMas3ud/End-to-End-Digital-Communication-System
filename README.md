# End-to-End Digital Communication System

**Adaptive Baseband PCM Audio Transmission System in MATLAB**

[![MATLAB](https://img.shields.io/badge/MATLAB-R2020a%2B-0076A8?style=flat-square&logo=mathworks&logoColor=white)](https://www.mathworks.com/products/matlab.html)
[![Domain](https://img.shields.io/badge/Domain-Digital%20Communications-0EA5E9?style=flat-square)]()
[![Modulation](https://img.shields.io/badge/Baseband-Adaptive%20PCM%20%7C%20Polar%20NRZ-10B981?style=flat-square)]()
[![Companding](https://img.shields.io/badge/Companding-A--Law%20%28A%3D87.6%29-F59E0B?style=flat-square)]()
[![Channel](https://img.shields.io/badge/Channel-AWGN-8B5CF6?style=flat-square)]()

<p align="center">
  <img src="docs/assets/digital-comm-system-showcase-16x9.png" alt="End-to-End Digital Communication System — Adaptive PCM, Companding & AWGN Recovery Showcase" width="100%" />
</p>

An end-to-end baseband **Adaptive Pulse Code Modulation (PCM)** audio transmission chain implemented in MATLAB ([`Code/Kareem238253.m`](Code/Kareem238253.m)). Given an input `.wav` speech recording (`recording.wav`, 44.1 kHz, 900,000 samples / 20.41 s) and channel constraints (**available bandwidth `BW`** and **channel `SNR`**), the transmitter dynamically allocates the maximum Nyquist-compliant bit resolution `l = floor(2 · BW / fs)`, compresses dynamic range via A-law companding (`A = 87.6`), quantizes and encodes samples into a Polar NRZ (`±1 V`) pulse train, transmits over an AWGN channel, and recovers the audio at the receiver using an adaptive mean-tracking detection threshold and inverse A-law expansion.

---

## Table of Contents

- [System Architecture & Signal Flow](#system-architecture--signal-flow)
- [Mathematical Formulation](#mathematical-formulation)
- [Design Parameters & Verified Scenario Metrics](#design-parameters--verified-scenario-metrics)
- [Results & Visual Analysis](#results--visual-analysis)
- [Getting Started](#getting-started)
- [Repository Structure](#repository-structure)
- [Credits & References](#credits--references)

---

## System Architecture & Signal Flow

The MATLAB pipeline implements an 8-stage baseband transceiver coupled to a Nyquist bandwidth-adaptation controller:

```mermaid
flowchart LR
    IN["Input Audio<br/>recording.wav (44.1 kHz)"] --> NORM["Mono Mix &amp;<br/>Peak Normalization"]
    NORM --> COMP["1. A-Law Compressor<br/>K = 1 + ln(A), A = 87.6"]
    ADAPT["Bandwidth Adaptation<br/>l = floor(2·BW / fs)<br/>L = 2^l, Rb = l·fs"] -. "l, L" .-> QUANT
    ADAPT -. "l" .-> ENC
    ADAPT -. "l, L" .-> DEC

    subgraph TX ["Transmitter (Tx)"]
        COMP --> QUANT["2. Uniform Quantizer<br/>L levels on [-1, 1]"]
        QUANT --> ENC["3. Binary Encoder<br/>MSB-first (l bits/sample)"]
        ENC --> NRZ["4. Polar NRZ Modulator<br/>0 → -1 V, 1 → +1 V"]
    end

    NRZ --> AWGN["5. AWGN Channel<br/>awgn(s, SNR_dB, 'measured')"]

    subgraph RX ["Receiver (Rx)"]
        AWGN --> DET["6. Adaptive Threshold Detector<br/>τ = mean(rx_signal_noisy)"]
        DET --> DEC["7. Binary Decoder<br/>Codebook Index Recovery"]
        DEC --> EXP["8. A-Law Expander<br/>Inverse Logarithmic Law"]
    end

    EXP --> OUT["Reconstructed Audio (.wav)<br/>&amp; Metrics (SQNR, NMSE, η)"]
```

*For the original schematic included in the project report, see [`Report/System Architecture.png`](Report/System%20Architecture.png) and [`Report/Digital Communications (1) Project Report.pdf`](Report/Digital%20Communications%20%281%29%20Project%20Report.pdf).*

### Processing Stage Summary

| Stage | MATLAB Implementation (`Code/Kareem238253.m`) | Engineering Function |
| :--- | :--- | :--- |
| **Input Conditioning** | `audioread`, stereo-to-mono average, `x / max(abs(x))` | Normalizes peak speech amplitude to `[-1, 1]` prior to companding |
| **Bandwidth Adaptation** | `l = floor((2 * BW_Hz) / fs)`, `Rb = l * fs`, `L = 2^l` | Enforces Nyquist zero-ISI limit ($R_b \le 2 \cdot BW$) |
| **1. A-Law Compressor** | `K = 1 + log(A_val); x_comp = sign(x) .* log(1 + A_val * abs(x)) / K` | Compresses speech crest factor (`8.27 → 2.56`), lifting weak amplitudes |
| **2. Uniform Quantizer** | `quantiz(x_comp, partition, codebook)` (`L` levels on `[-1, 1]`) | Discretizes compressed samples into `L = 2^l` uniform reconstruction levels |
| **3. Binary Encoder** | `dec2bin(index, l)` reshaped MSB-first | Serializes sample indices into an $N \cdot l$ bit stream |
| **4. Polar NRZ Modulator** | `signal_tx = 2 * tx_bits - 1` | Maps logical `{0, 1}` to unit-power bipolar `{−1 V, +1 V}` pulses |
| **5. AWGN Channel** | `awgn(signal_tx, SNR_dB, 'measured')` | Adds zero-mean Gaussian noise scaled to measured Tx power ($P_s = 1$) |
| **6. Adaptive Detector** | `adaptive_threshold = mean(rx_signal_noisy)` | Tracks DC drift and slices received samples into binary decisions |
| **7. Binary Decoder** | Bit-grouping matrix multiply `rx_bits_matrix * weights'` + codebook lookup | Reconstructs quantized compressed voltages `x_quant_rx` |
| **8. A-Law Expander** | `sign(x_quant_rx) .* (exp(abs(x_quant_rx) * K) - 1) / A_val` | Exact analytical inverse restoring original speech dynamic range |

---

## Mathematical Formulation

All formulas below match the exact code implemented in [`Code/Kareem238253.m`](Code/Kareem238253.m):

- **Nyquist Zero-ISI Bit Allocation & Spectral Efficiency:**
  $$l = \left\lfloor \frac{2 \cdot BW}{f_s} \right\rfloor, \qquad R_b = l \cdot f_s \le 2 \cdot BW, \qquad \eta = \frac{R_b}{BW} \;\; (\text{bps/Hz}), \qquad \text{Utilization} = \frac{\eta}{2} \times 100\%$$

- **Logarithmic A-Law Compander Pair** (with $K = 1 + \ln A$, default $A = 87.6$):
  $$x_{\text{comp}} = \operatorname{sgn}(x)\,\frac{\ln(1 + A|x|)}{1 + \ln A}, \qquad \hat{x} = \operatorname{sgn}(x_{q,\text{rx}})\,\frac{\exp\!\left(|x_{q,\text{rx}}|\,K\right) - 1}{A}$$

- **Quantization Fidelity (SQNR), End-to-End NMSE & Quality Score:**
  $$\text{SQNR}_{\text{dB}} = 10\log_{10}\!\left(\frac{\mathbb{E}[x_{\text{comp}}^2]}{\mathbb{E}[(x_{\text{comp}} - x_q)^2]}\right), \qquad \text{NMSE} = \frac{\sum_{i=1}^{N}(x_i - \hat{x}_i)^2}{\sum_{i=1}^{N} x_i^2}, \qquad \text{Quality} = \operatorname{clip}\!\left(\frac{\text{SQNR}_{\text{dB}}}{50}\times 100\%,\; 0,\; 100\right)$$

- **Theoretical Polar NRZ Bit Error Probability in AWGN:**
  $$P_e = Q\!\left(\sqrt{\text{SNR}_{\text{lin}}}\right) = \frac{1}{2}\operatorname{erfc}\!\left(\sqrt{\frac{\text{SNR}_{\text{lin}}}{2}}\right), \qquad \text{SNR}_{\text{lin}} = 10^{\text{SNR}_{\text{dB}}/10}$$

---

## Design Parameters & Verified Scenario Metrics

All values below are verified directly against [`Code/Kareem238253.m`](Code/Kareem238253.m) on [`Code/recording.wav`](Code/recording.wav) ($f_s = 44{,}100\text{ Hz}$, $N = 900{,}000$ samples, duration $20.41\text{ s}$, normalized RMS $= 0.1210$, $A = 87.6$) and match **Table 1** of the project report:

| Parameter / Metric | Scenario A: High Quality | Default Interactive Case | Scenario B: Low Quality |
| :--- | :---: | :---: | :---: |
| **Available Bandwidth (`BW`)** | `270 kHz` | `100 kHz` | `70 kHz` |
| **Channel SNR (`SNR_dB`)** | `40 dB` | `20 dB` | `15 dB` |
| **Companding Parameter (`A`)** | `87.6` | `87.6` | `87.6` |
| **Adaptive Bit Depth (`l`)** | **12 bits/sample** | **4 bits/sample** | **3 bits/sample** |
| **Quantization Levels (`L = 2^l`)** | `4,096` | `16` | `8` |
| **Transmission Bit Rate (`Rb`)** | `529.20 kbps` | `176.40 kbps` | `132.30 kbps` |
| **Bandwidth Efficiency (`η`)** | `1.96 bps/Hz` | `1.76 bps/Hz` | `1.89 bps/Hz` |
| **Nyquist BW Utilization** | `98.00 %` | `88.20 %` | `94.50 %` |
| **Quantization SQNR** | **65.58 dB** | **16.79 dB** | **9.73 dB** |
| **End-to-End NMSE** | **0.000001** | **0.159602** | **1.099130** |
| **Audio Quality Score (50 dB ref.)** | **100.00 %** | **33.57 %** | **19.47 %** |
| **Channel Bit Errors (Observed)** | `0` ($P_e \approx 0$) | `0` ($P_e \approx 0$) | `0` ($P_e \approx 9.4 \times 10^{-9}$) |
| **Reconstructed Audio Artifact** | [`Received_Audio_12bits_SNR40.wav`](Code/Received_Audio_12bits_SNR40.wav) | `Received_Audio_4bits_SNR20.wav` | `Received_Audio_3bits_SNR15.wav` |

### Key Engineering Findings from Code Verification

1. **A-Law Companding Gain (`+7.4` to `+10.0 dB`):** Because normalized speech in `recording.wav` is strongly peaked near zero (RMS `0.1210`, crest factor `8.27`), applying A-law compression ($A = 87.6$) reduces the crest factor to `2.56` (`−10.2 dB`), yielding **`+7.51 dB` SQNR gain at `l = 12`** (`65.58 dB` vs. `58.06 dB` linear PCM) and **`+9.03 dB` at `l = 3`** (`9.73 dB` vs. `0.70 dB` linear PCM).
2. **Efficiency vs. Quality Decoupling:** Scenario B achieves **94.50% Nyquist channel utilization** (`1.89 bps/Hz`), yet audio quality drops to **19.47%** (`SQNR = 9.73 dB`) because tight bandwidth limits bit depth to `l = 3` (`8` levels). High spectral utilization does not guarantee high fidelity when channel capacity is constrained.
3. **Outer-Codebook Expansion Behavior at Low Bit Depth:** Under `K = 1 + ln(A)`, the compressed signal spans `|x_comp| ≤ ln(1 + A) / (1 + ln A) = 0.8194`, while `codebook = linspace(-1, 1, L)` places the outermost quantization levels at `±1.0`. At coarse `l = 3` (`L = 8`), samples with `|x_comp| > 0.75` snap to `±1.0`, which the inverse expander maps to `(exp(K) − 1) / A = ±2.707`, accounting for the transient peaks and `NMSE = 1.099130` observed in Scenario B.

---

## Results & Visual Analysis

All figures below were generated at `300 DPI` directly from [`Code/recording.wav`](Code/recording.wav) using the exact equations in [`Code/Kareem238253.m`](Code/Kareem238253.m).

### 1. A-Law Companding & Speech Amplitude Density
![A-Law Companding Characteristic and Empirical Amplitude Density](docs/figures/alaw-companding-and-quantization.png)
*Exact compressor transfer curves ($A \in \{10, 87.6, 255\}$) overlaid with the 3-bit uniform quantizer staircase (`L = 8`), alongside the measured amplitude density of `recording.wav` before (`CF = 8.27`) and after (`CF = 2.56`) A-law compression.*

### 2. Nyquist Bandwidth Adaptation & Companded SQNR Scaling
![Nyquist Bandwidth Adaptation, Spectral Efficiency Sawtooth, and SQNR Scaling](docs/figures/bandwidth-adaptation-tradeoff.png)
*Bandwidth sweep (`23–320 kHz` at `fs = 44.1 kHz`) showing integer bit-depth allocation `l(BW)`, the Nyquist spectral-efficiency sawtooth bounded by `2.0 bps/Hz`, and measured A-law vs. linear PCM SQNR across `l = 1..14` bits (crossing the `50 dB` quality target at `l = 10` bits).*

### 3. Polar NRZ Modulation, AWGN Impairment & Error Performance
![Polar NRZ Pulses, Symbol Distributions, BER, and NMSE Waterfall](docs/figures/polar-nrz-awgn-channel.png)
*Active speech Polar NRZ pulse train under `15 dB` and `5 dB` AWGN with adaptive threshold detection (`τ = mean(rx_signal_noisy)`), full-clip bimodal received symbol distributions (`τ = −0.0033 V`), simulated vs. theoretical Polar NRZ BER (`½ erfc(√(SNR/2))`), and end-to-end NMSE waterfall curves transitioning from channel bit errors into each bit depth's quantization floor (`SNR ≥ 14 dB`).*

### 4. Time-Domain Speech Recovery & Spectral Noise Floor
![Zoomed Speech Waveform Recovery and Welch Power Spectral Density](docs/figures/tx-channel-rx-time-spectrum.png)
*Matched-scale `25 ms` active speech window (`t = 2.100–2.125 s`) and full-clip Welch Power Spectral Density (`0–22.05 kHz`) comparing Scenario A (`12-bit`, error floor near `−123 dB/Hz`), the Default case (`4-bit`, `−79 dB/Hz`), and Scenario B (`3-bit`, `−72 dB/Hz`).*

### 5. Full-Duration Reconstruction, Residual Error & Scenario Benchmark
![Full-Duration Waveform Recovery, Residual Error, and Metric Benchmark](docs/figures/scenario-comparison-recovery.png)
*Complete `20.41 s` waveform comparison and residual error `e(t) = x(t) − x̂(t)` for Scenario A (`peak |e| = 2.38 × 10⁻³`) vs. Scenario B (`peak |e| = 2.03`), paired with verified metric comparisons matching Report Table 1.*

---

## Getting Started

### Prerequisites

- **MATLAB** R2020a or later (core `audioread`, `audiowrite`, `sound`)
- **Communications Toolbox** (required for `quantiz` and `awgn`)

### Running the Simulation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/KareemMas3ud/End-to-End-Digital-Communication-System.git
   cd End-to-End-Digital-Communication-System/Code
   ```

2. **Launch MATLAB** with `Code/` as your current working directory and run the script:
   ```matlab
   Kareem238253
   ```

3. **Enter simulation parameters** when prompted (press `Enter` to accept defaults: `recording.wav`, `BW = 100 kHz`, `SNR = 20 dB`, `A = 87.6`):
   ```text
   Enter Audio file name (Default: recording.wav): recording.wav
   Enter Available Transmission BW (in kHz) [Ex: 100]: 270
   Enter Channel SNR (in dB) [Ex: 20]: 40
   Enter A-law Parameter A [Standard is 87.6]: 87.6
   ```

4. **Verified Console Output (Scenario A: `270 kHz`, `40 dB`, `A = 87.6`):**
   ```text
   --- System Adaptation Parameters ---
   Sampling Freq (fs) : 44100 Hz
   Available BW       : 270000 Hz
   Adaptive Bits (l)  : 12 bits/sample
   Transmission Rate  : 529200 bps
   ------------------------------------
   ========================================
          >_< FINAL RESULTS REPORT >_<       
   ========================================
   1. Bit Resolution (l)   : 12 bits
   2. Transmission Rate    : 529.20 kbps
   3. BW Efficiency        : 1.96 bps/Hz
      > BW Utilization     : 98.00 %
   4. SQNR                 : 65.58 dB
   5. NMSE                 : 0.000001
   6. Audio Quality        : 100.00 % (Based on SQNR)
   ========================================
   -> Success! Received audio saved as: Received_Audio_12bits_SNR40.wav
   ```

The script automatically plots a 3-panel MATLAB summary figure (waveform comparison, first 100 Polar NRZ bits, residual error), plays back the recovered audio, and writes the normalized `.wav` clip to `Code/Received_Audio_<l>bits_SNR<SNR>.wav`.

---

## Repository Structure

```text
End-to-End-Digital-Communication-System/
├── Code/
│   ├── Kareem238253.m                                  # Main interactive MATLAB transceiver simulation
│   ├── recording.wav                                   # Source mono speech recording (44.1 kHz, 20.41 s)
│   └── Received_Audio_12bits_SNR40.wav                 # Exported Scenario A reconstructed audio
├── Report/
│   ├── Digital Communications (1) Project Report.pdf   # Complete academic project report
│   └── System Architecture.png                         # Original transceiver block diagram
├── docs/
│   ├── assets/
│   │   └── digital-comm-system-showcase-16x9.png       # 1920x1080 (16:9) portfolio & social showcase cover
│   └── figures/
│       ├── alaw-companding-and-quantization.png        # A-law transfer curves, 3-bit staircase & speech PDF
│       ├── bandwidth-adaptation-tradeoff.png           # Nyquist bit allocation, efficiency sawtooth & SQNR
│       ├── polar-nrz-awgn-channel.png                  # Polar NRZ waveforms, symbol PDFs, BER & NMSE curves
│       ├── tx-channel-rx-time-spectrum.png             # 25 ms active speech recovery & Welch PSD noise floors
│       └── scenario-comparison-recovery.png            # Full-duration recovery, residual error & benchmarks
├── .gitignore
└── README.md
```

---

## Credits & References

### Academic Project Information

- **Author:** Kareem Mohammed (`238253`)
- **Course:** Digital Communications (1)
- **Course Instructor:** Dr. Mohammad Abdellatif
- **Teaching Assistant:** Eng. Mohamed Tameem
- **Institution:** The British University in Egypt (2025–2026)

### References

1. ITU-T Recommendation G.711, *Pulse code modulation (PCM) of voice frequencies*.
2. J. G. Proakis & M. Salehi, *Digital Communications*, 5th ed., McGraw-Hill, 2008.
3. S. Haykin, *Communication Systems*, 5th ed., Wiley, 2013.
