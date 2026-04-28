# TapTempo CLI 🎵

A lightweight, cross-platform command-line tool written in C to determine the Beats Per Minute (BPM) of any song through manual tapping. It also features a built-in visual metronome synchronized to the calculated tempo.

## 🚀 Features
- **Live BPM Detection**: Uses high-precision system time to calculate tempo based on user input.
- **Cross-Platform**: Intelligent header switching for compatibility with both **Windows** (`windows.h`) and **Unix/Linux/macOS** (`unistd.h`).
- **Visual Metronome**: Includes a real-time metronome that uses the system bell (`\a`) to provide feedback.
- **Averaging Algorithm**: Filters out human tapping variance by averaging intervals over multiple taps.

## 🧮 The Logic
The program captures the epoch time of each keystroke and stores them in an array. The BPM is calculated using the average time delta between taps:

$$BPM = \frac{60}{\text{Average Interval in Seconds}}$$

By calculating the delta across $n - 1$ intervals for $n$ taps, the tool ensures a more stable reading than a single-interval measurement.

## 🛠️ Installation & Usage

### Prerequisites
- A C compiler (GCC, Clang, or MSVC)

### Compiling
Open your terminal and run:
```bash
gcc main.c -o taptempo# TapTempo-CLI
