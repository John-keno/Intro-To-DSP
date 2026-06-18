# 🎧 Python Digital Signal Processing Workshop

A beginner-friendly, hands-on workshop covering the fundamentals of Digital Signal Processing (DSP) using Python. Learn the theory and practice of working with signals through six progressive sessions using Jupyter notebooks.

**Subtitle:** *Sounds, Signals & Python — A Beginner One-Day Workshop*

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [What You'll Learn](#what-youll-learn)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [VS Code Setup](#vs-code-setup)
- [Usage](#usage)
- [Session Details](#session-details)
- [Technologies Used](#technologies-used)
- [Files Included](#files-included)

---

## 🎯 Project Overview

This project is a comprehensive Python DSP workshop designed for beginners with **no engineering background required**. Through 6 interactive Jupyter notebooks, you'll learn how digital signals work and master essential DSP techniques used in audio processing, music analysis, and signal visualization.

Each session builds on the previous one, taking you from creating your first sound wave to building real-world applications like noise filters and heartbeat analyzers.

---

## 📚 What You'll Learn

### Core Concepts
- **What is a digital signal?** — Understanding sampling, amplitude, and frequency
- **Signal generation** — Creating sine waves, mixing signals, and adding noise
- **Frequency analysis** — Using FFT (Fast Fourier Transform) to decompose signals
- **Signal filtering** — Removing unwanted frequencies and cleaning data
- **Time-frequency analysis** — Visualizing spectrograms and signal dynamics

### Practical Skills
- Create and manipulate signals using NumPy
- Visualize signals and their frequency spectra with Matplotlib
- Apply FFT for frequency domain analysis
- Design and implement digital filters
- Analyze real-world audio files and scientific data
- Extract meaningful features from signals

### Real-World Applications
- Audio noise removal
- Musical note detection
- Heart rate monitoring from ECG signals

---

## 📁 Project Structure

```
digital_Signal_project/
├── README.md                                  # This file
├── requirements.txt                           # Python dependencies
├── Python_DSP_Student_Cheatsheet.docx         # Quick reference guide
│
├── session1_2_signals.ipynb                   # Signals & Wave Fundamentals
│
├── session3_fft.ipynb                         # FFT & Frequency Analysis
│
├── session4_5_filter_spectrogram.ipynb        # Filtering & Spectrograms
│
└── session6_miniprojects.ipynb                # Hands-On Mini-Projects
```

---

## 🛠️ Prerequisites

- **Python 3.8+**
- Basic familiarity with Python (variables, lists, functions)
- Jupyter Notebook or JupyterLab
- No DSP background required — we start from the fundamentals!

---

## 📦 Installation

### 1. Clone or Download the Repository

```bash
git clone https://github.com/John-keno/Intro-To-DSP.git
cd digital_Signal_project
```

### 2. Create a Virtual Environment (Recommended)

```bash
python -m venv dsp_env
source dsp_env/bin/activate  # On Windows: dsp_env\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

This installs:
- **NumPy** — Numerical computing and array operations
- **SciPy** — Scientific algorithms and signal processing
- **Matplotlib** — Data visualization and plotting
- **librosa** — Audio analysis library
- **sounddevice** — Audio playback (optional)
- **ipykernel** — Jupyter notebook support

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Then open any of the session notebooks to begin.

---

## 💻 VS Code Setup

### Recommended Extensions

When you open this project in VS Code, you'll be prompted to install recommended extensions that enhance your experience with Jupyter notebooks and Python development.

**Automatically Recommended:**
- **Jupyter** — Full Jupyter notebook support with interactive cells
- **Python** — Python language support, debugging, and intellisense
- **Jupyter Keymap** — Familiar keyboard shortcuts for Jupyter users
- **Jupyter Cell Tags** — Organize and tag cells for better navigation
- **Jupyter Slideshow** — Convert notebooks to presentations
- **Pylance** — Advanced Python language server with type checking
- **Ruff** — Fast Python linter for code quality

### Install Recommendations

When you open the project, VS Code will show a notification at the bottom right:

> ✨ "Recommended extensions for this workspace" [View] [Install All]

Click **Install All** to install them all at once, or **View** to select specific ones.

Alternatively, open the Extensions panel (`Ctrl+Shift+X` / `Cmd+Shift+X`) and search for extensions from the "@recommended" category.

---

## 🚀 Usage

### Getting Started

1. **Start with Session 1 & 2** — `session1_2_signals.ipynb`
   - This introduces the fundamental concepts of signals
   - No prior knowledge needed

2. **Follow the sessions in order**
   - Each notebook builds on the previous one
   - Run cells top-to-bottom and read the comments
   - Modify code and experiment!

3. **Complete the mini-projects** in Session 6
   - Apply everything you've learned
   - Work in groups of 2–3
   - Choose one project or try them all

### Tips for Best Results

- 📖 **Read the markdown cells** — They explain the concepts
- ⚙️ **Run code cells top-to-bottom** — Don't skip any
- 🔧 **Modify the code** — Change parameters and see what happens
- 💾 **Save your work** — Jupyter will auto-save, but good to be safe

---

## 📖 Session Details

### 🎧 Session 1 & 2 — What is a Signal? Building Signals in Python

**Duration:** ~90 minutes  
**Notebook:** `session1_2_signals.ipynb`

Learn the fundamentals of digital signals and create your first sound wave.

**Topics Covered:**
- What is a digital signal?
- Sampling rate and Nyquist theorem (intro)
- Creating sine waves in Python
- Mixing multiple frequencies
- Adding noise to signals
- Plotting signals in time domain
- Audio playback (bonus)

**You'll Build:**
- A 440 Hz sine wave (musical note A)
- A complex signal mixing multiple frequencies
- A noisy version of your signal

---

### 🔬 Session 3 — Seeing Sound: FFT for Beginners

**Duration:** ~60 minutes  
**Notebook:** `session3_fft.ipynb`

Understand how FFT reveals the "ingredients" hiding inside complex signals.

**Topics Covered:**
- What is FFT (Fast Fourier Transform)?
- The frequency domain vs. time domain
- Interpreting frequency spectra
- Applying FFT to known signals
- Analyzing real audio files
- Frequency bins and resolution
- Magnitude spectrum and phase

**Key Insight:**
> FFT is like a recipe reader for signals — give it a complex sound, and it tells you exactly which frequencies are inside.

---

### 🧹 Session 4 & 5 — Cleaning Signals & Spectrograms

**Duration:** ~120 minutes  
**Notebook:** `session4_5_filter_spectrogram.ipynb`

Learn to filter signals and visualize how frequencies change over time.

**Session 4 — Filtering:**
- What are digital filters?
- Low-pass, high-pass, and band-pass filters
- Butterworth filter design
- Frequency response of filters
- Applying filters to signals

**Session 5 — Spectrograms:**
- What is a spectrogram?
- Time-frequency analysis
- Creating spectrograms from signals
- Interpreting spectrograms
- Applications in music and speech

**Analogy:**
- Filters are like **sunglasses** — they block certain frequencies while letting others pass
- Spectrograms are **photos of sound** — showing which frequencies are present at each moment in time

---

### 🚀 Session 6 — Mini-Projects

**Duration:** ~90 minutes  
**Notebook:** `session6_miniprojects.ipynb`

Apply everything you've learned to real-world problems. Choose one or try all three!

#### 🎵 Project A — The Noise Doctor

**Goal:** Remove noise from an audio recording

- Load a noisy audio file
- Use FFT to identify where noise is hiding
- Design and apply a filter to remove it
- Compare before and after
- **Present:** Side-by-side plots showing the noise removal

#### 🎸 Project B — Chord Detective

**Goal:** Identify musical notes from a sound

- Analyze a chord (multiple notes played together)
- Use FFT to find the dominant frequencies
- Map frequencies to musical note names
- Create a display showing which notes are present
- **Present:** The identified notes and frequency spectrum plot

#### 💓 Project C — Heartbeat Analyser

**Goal:** Count heartbeats from an ECG signal

- Load an ECG (electrocardiogram) signal
- Filter out noise and artifacts
- Detect heart rate peaks using signal processing
- Calculate beats per minute (BPM)
- **Present:** Signal with detected peaks and calculated heart rate

---

## 🛠️ Technologies Used

| Technology      | Purpose                                | Version  |
| --------------- | -------------------------------------- | -------- |
| **NumPy**       | Array operations & numerical computing | ≥ 1.24.0 |
| **SciPy**       | Signal processing algorithms           | ≥ 1.10.0 |
| **Matplotlib**  | Data visualization & plotting          | ≥ 3.7.0  |
| **librosa**     | Audio analysis (Sessions 5 & 6)        | ≥ 0.10.0 |
| **sounddevice** | Audio playback (optional, Session 1)   | ≥ 0.4.6  |
| **Jupyter**     | Interactive notebooks                  | Latest   |

---

## 📄 Files Included

### Notebooks
- **session1_2_signals.ipynb** — Signals and wave fundamentals
- **session3_fft.ipynb** — FFT and frequency domain analysis
- **session4_5_filter_spectrogram.ipynb** — Digital filtering and spectrograms
- **session6_miniprojects.ipynb** — Real-world mini-projects (3 choices)


### Reference
- **Python_DSP_Student_Cheatsheet.docx** — Quick reference guide for key concepts and code snippets

### Configuration
- **requirements.txt** — Python package dependencies
- **.gitignore** — Git configuration
- **README.md** — This documentation file

---

## 🎓 Learning Outcomes

After completing this workshop, you will be able to:

✅ **Understand Signals**
- Explain what a digital signal is
- Understand sampling, frequency, and amplitude
- Create signals programmatically in Python

✅ **Analyze Signals**
- Apply FFT to decompose signals into frequencies
- Interpret frequency spectra
- Identify dominant frequencies in real data

✅ **Process Signals**
- Design and implement digital filters
- Remove noise from signals
- Apply time-frequency analysis using spectrograms

✅ **Build Applications**
- Solve real-world problems using DSP techniques
- Extract features from signals
- Visualize and present signal data effectively

---

## 💡 Tips & Tricks

### Common Issues

**Q: I get an import error for librosa**
> `librosa` is only needed for Session 5 & 6. If you're just starting with Sessions 1-3, you can skip it initially.

**Q: Audio playback isn't working**
> `sounddevice` requires PortAudio on some systems. See the optional installation in `requirements.txt`.

**Q: My plots look small or hard to read**
> Try adding this at the start of each notebook:
> ```python
> plt.rcParams['figure.figsize'] = (14, 6)
> ```

### Experimentation Ideas

- 🎵 Create a chord by mixing three sine waves (e.g., C major: 262 Hz, 330 Hz, 392 Hz)
- 📊 Analyze your own voice or instrument
- 🔊 Design a custom filter to remove a specific frequency
- 🎨 Create beautiful spectrograms of different sounds

---

## 📞 Support & Resources

### If You Get Stuck
1. **Re-read the markdown cells** in the notebook — they often explain the concept
2. **Modify and experiment** — Change parameters and observe the output
3. **Check the cheatsheet** — `Python_DSP_Student_Cheatsheet.docx` has quick reference material
4. **Google the error** — Most Python/NumPy errors have community solutions

### Additional Learning Resources
- [NumPy Documentation](https://numpy.org/doc/)
- [SciPy Signal Processing](https://docs.scipy.org/doc/scipy/reference/signal.html)
- [Matplotlib Tutorials](https://matplotlib.org/stable/tutorials/)
- [Real Python: FFT in Python](https://realpython.com/python-scipy-fft/)

---

## 📝 License

This workshop material is provided for educational purposes.

---

## 🙌 About This Workshop

This is a beginner-friendly introduction to Digital Signal Processing, designed to be:
- ✅ **Hands-on** — You code, you learn
- ✅ **Progressive** — Each session builds on the last
- ✅ **Practical** — Real-world applications, not just theory
- ✅ **Accessible** — No engineering background needed
- ✅ **Fun** — Discover the math behind sound, music, and more!

---

**Happy signal processing! 🎉**

---
**Don't forget to give me a star for motivation ❤️**
