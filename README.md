# Hi, I'm Kavya Jayaramaiah 👋

### Audio Signal Processing | 3GPP IVAS Codec @ Fraunhofer IIS | C | Python | DSP

I work on the **3GPP IVAS immersive audio codec** at **Fraunhofer IIS** and I'm writing my Master's thesis there on binaural rendering for spatial audio.
M.Sc. Computational Engineering (Digital Signal Processing) at **FAU Erlangen-Nürnberg**, graduating 03/2027.

Looking for full-time roles from **March 2027** in audio signal processing, audio/embedded software and system integration.

---

## 💼 Experience

**Student Research Assistant – Fraunhofer IIS, Erlangen** (08/2025 – present)

- Develop and maintain the 3GPP IVAS codec in C, across object-based and scene-based audio and the decoder rendering chain
- Implement and debug fixed-point signal processing code (BASOP, Q-format scaling, overflow and saturation handling), verified against floating-point reference code
- Work on spatial audio: Ambisonics encoding and binaural rendering with HRTF-based fast convolution
- Run AFL++ fuzz testing on the decoder and debug failures with GDB
- Built an LLM-based multi-agent pipeline (Python, LangGraph) that flags floating-point vs. fixed-point porting bugs

**Programmer Analyst – Cognizant, Bengaluru** (10/2021 – 08/2023)

- Built and supported production IVR and call-routing voice systems (Genesys) for banking clients, from requirements through deployment

---

## 🎓 Master's Thesis

**Combine Object and Ambisonics Rendering in 3GPP IVAS** – Fraunhofer IIS (09/2026 – 03/2027)

- Extended the IVAS binaural renderer to render audio objects and Ambisonics scenes together in one spatial processing path, implemented in C
- Reduced computational complexity by about 10% (WMOPS) compared with the original object renderer
- Extended rendering to higher Ambisonics orders with new HRTF tables
- Evaluated quality vs. complexity with MUSHRA listening tests

---

## 🚀 Projects

**[Real-Time Audio DSP in C++](https://github.com/jkavya0/realtime-audio-dsp)**
Block-based real-time audio processing: STFT Wiener noise reduction, NLMS acoustic echo cancellation with double-talk detection, and biquad/FIR filter design. Unit tests and CI on Linux, macOS and Windows. C++17 · CMake · CTest

**[Real-Time Neural Speech Denoising](https://github.com/jkavya0/neural-audio-denoising)**
Causal GRU spectral mask model trained on VoiceBank+DEMAND (PESQ 1.97 → 2.68, STOI 0.921 → 0.935), exported to ONNX and run frame by frame in C++ with ONNX Runtime at 0.5 % CPU and 32 ms latency. Python · PyTorch · ONNX Runtime · C++

**[Digital RF Signal Simulation and Modulation Analysis](https://github.com/jkavya0/rf-signal-analysis)**
BPSK, QPSK, 8-PSK and 16-QAM simulation with AWGN channel, matched filtering and BER analysis, plus GNU Radio flowgraphs. Python · NumPy · GNU Radio · pytest

**[DSPCore](https://github.com/jkavya0/DSPCore)**
Core DSP concepts implemented from scratch: sampling and aliasing, convolution, DFT/FFT/STFT, FIR and IIR filter design. Python · NumPy · SciPy

---

## 🛠️ Technical Skills

| Category | Technologies |
|---|---|
| Programming | C, C++, Python, MATLAB / Octave |
| Audio & DSP | Audio codecs (3GPP IVAS), spatial audio, binaural rendering, fixed-point DSP, FFT, FIR/IIR filters |
| Testing & Debugging | AFL++ fuzzing, GDB, reference-based validation, unit and regression testing |
| Communications | Digital modulation (PSK, QAM), matched filtering, BER analysis, GNU Radio |
| Libraries | NumPy, SciPy, Matplotlib, PyTorch |
| Tools | Linux, Git / GitLab, CMake |

---

## 🎓 Education

**M.Sc. Computational Engineering (Digital Signal Processing)** – FAU Erlangen-Nürnberg, 10/2023 – 03/2027
**B.E. Electronics and Communication Engineering** – VTU, India, 2017 – 2021

---

## 📫 Contact

- LinkedIn: [Kavya Jayaramaiah](https://www.linkedin.com/in/kavya-jayaramaiah-b91aa4196/)
