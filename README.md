# Detecting a LISA-like Signal in White Gaussian Noise
Course final project, Digital Signal Processing (EE 401/501), Clarkson University
Authors: Ankit Thapa, Shreelesh Shirke | Instructor: Prof. Mahesh Banavar

## Goal
Detect a 3 mHz sine wave (amplitude 1) buried in white Gaussian noise 10× stronger (σ = 10).

## Methods
Periodogram, Bartlett, Welch (Hann window), Daniell, and a 1% false-alarm detection threshold.

## Results
| Method      | Relative spread of noise |
|-------------|--------------------------|
| Periodogram | 1.00                     |
| Bartlett    | 0.14                     |
| Welch       | 0.11                     |

The signal is detected at about 30× the noise level.

## How to run
pip install numpy matplotlib, then open `lisa-signal-detection.ipynb` and run all cells.
