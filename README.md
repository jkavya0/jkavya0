# Hi, I'm Kavya Jayaramaiah

### Signal Processing for Audio and Radio | 3GPP IVAS Codec @ Fraunhofer IIS | C | C++ | Python | DSP

I work on the 3GPP IVAS immersive audio codec at Fraunhofer IIS in Erlangen, and I'm writing my
Master's thesis there on binaural rendering for spatial audio. I study Computational Engineering
with a focus on Digital Signal Processing at FAU Erlangen-Nürnberg and graduate in March 2027.

Most of my work is real-time audio in C: codec signal processing, fixed-point implementation,
spatial rendering and testing. In my own projects I also work with C++, machine learning for
audio, and radio signals. At the moment I'm learning radar signal processing.

I'm looking for a full-time position from March 2027 in signal processing for audio, radar or
wireless systems, or in embedded software.

---

## Experience

**Student Research Assistant, Fraunhofer IIS, Erlangen** (08/2025 – present)

- Develop and maintain the 3GPP IVAS codec in C, in object-based and scene-based audio and the decoder rendering chain
- Implement and debug fixed-point signal processing code (BASOP, Q-format scaling, overflow and saturation handling) and verify it against the floating-point reference
- Work on spatial audio: Ambisonics encoding and binaural rendering with HRTF-based fast convolution
- Run AFL++ fuzz testing on the decoder and debug the failures with GDB
- Built a multi-agent pipeline with an LLM (Python, LangGraph) that flags porting bugs between the floating-point and fixed-point code

**Programmer Analyst, Cognizant, Bengaluru** (10/2021 – 08/2023)

- Built and supported production IVR and call-routing voice systems (Genesys) for banking clients, from requirements to deployment

---

## Master's Thesis

**Combine Object and Ambisonics Rendering in 3GPP IVAS**, Fraunhofer IIS (09/2026 – 03/2027)

- Extending the IVAS binaural renderer so that audio objects and Ambisonics scenes are rendered together in one spatial processing path, implemented in C
- Reduced the computational complexity by about 10 % (WMOPS) compared with the original object renderer
- Extended the rendering to higher Ambisonics orders with new HRTF tables
- Evaluating quality against complexity with MUSHRA listening tests

---

## Projects

**[Real-Time Neural Speech Denoising](https://github.com/jkavya0/neural-audio-denoising)**  
A small recurrent network that removes background noise from speech, running frame by frame in C++.
My first version used a CNN, which needed the whole recording and only matched a classical Wiener
filter. I redesigned it as a causal GRU, which improves PESQ from 1.97 to 2.68 and STOI from 0.921
to 0.935 on VoiceBank+DEMAND. The model is exported to ONNX and runs in C++ with ONNX Runtime at
about 0.5 % CPU and 32 ms latency.  
*Python, PyTorch, ONNX Runtime, C++*

**[Real-Time Audio DSP in C++](https://github.com/jkavya0/realtime-audio-dsp)**  
A library of classical audio algorithms written from scratch for block-based real-time processing:
biquad and FIR filters, Wiener noise reduction in the STFT domain, and acoustic echo cancellation
with an NLMS adaptive filter and double-talk detection. The echo canceller removes about 27 dB of
echo at around 1 % CPU. Tested on Linux, macOS and Windows.  
*C++17, CMake*

**[FMCW Radar Simulation with a Kalman Filter](https://github.com/jkavya0/fmcw-radar-simulation)**  
A small learning project to understand how a radar finds a drone and follows it. I simulate a
77 GHz FMCW radar, measure distance and speed with two FFTs (range-Doppler map) and track the drone
with a Kalman filter. In the simulation, the filter reduces the distance error from 0.28 m to
0.03 m.  
*Python, NumPy*

**[Digital RF Signal Simulation and Modulation Analysis](https://github.com/jkavya0/rf-signal-analysis)**  
BPSK, QPSK and 8-PSK over an AWGN channel in Python with bit-error-rate analysis, and QPSK and
16-QAM links in GNU Radio with root-raised-cosine pulse shaping, matched filtering and symbol
timing recovery.  
*Python, NumPy, GNU Radio*

**[DSPCore](https://github.com/jkavya0/DSPCore)**  
Signal processing fundamentals in Python: sampling, aliasing and quantization, LTI systems and
convolution, DFT, DTFT and STFT, spectral leakage and windows, and FIR and IIR filter design.  
*Python, NumPy, SciPy*

---

## Technical Skills

| Area | Skills |
|---|---|
| Programming | C, C++, Python, MATLAB / Octave |
| Audio and DSP | Audio codecs (3GPP IVAS), spatial audio, binaural rendering, fixed-point DSP, FFT/STFT, FIR/IIR filters, adaptive filters |
| Machine learning | PyTorch, recurrent and convolutional networks, ONNX Runtime |
| Testing and debugging | AFL++ fuzzing, GDB, reference-based validation, unit and regression testing |
| Radar and communications | FMCW radar basics, range-Doppler processing, Kalman filter, digital modulation (PSK, QAM), matched filtering, BER analysis, GNU Radio |
| Tools | Linux, Git, GitLab, CMake |

---

## Education

**M.Sc. Computational Engineering (Digital Signal Processing)**, FAU Erlangen-Nürnberg, 10/2023 – 03/2027  
**B.E. Electronics and Communication Engineering**, VTU, India, 2017 – 2021

---

## Contact

Portfolio: [jkavya0.github.io](https://jkavya0.github.io)  
LinkedIn: [Kavya Jayaramaiah](https://www.linkedin.com/in/kavya-jayaramaiah-b91aa4196/)
