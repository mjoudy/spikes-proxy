# Calcium Signal Analysis

## Overview
This project simulates and analyzes calcium fluorescence signals from neuronal spike trains to evaluate robust estimation methods for the calcium decay time constant ($\tau$). The analysis is primarily driven by the `preprocessing.ipynb` notebook and the function library in `funcs/signals.py`.

## Core Functions (`funcs/signals.py`)
The library provides tools for simulation, reconstruction, and parameter estimation:

*   **`simulate_calcium`**: Simulates calcium fluorescence traces from binary spike trains. It uses a linear convolution model (autoregressive) and adds both intra-neuronal and recording noise.
*   **`reconstruct_spikes`**: Estimates spike trains from calcium fluorescence data using Savitzky-Golay filtering (inverse filtering approach) to devolve the signal.
*   **`estimate_tau`**: Estimates the decay time constant $\tau$ from the phase space ($C$ vs $\dot{C}$) of the calcium signal. It supports two modes:
    *   **`method='cut'`**: Uses the ground truth spike times to identify and remove spike events, fitting the decay only on the "clean" segments.
    *   **`method='robust'`**: A blind estimation method using **RANSAC** regression. It automatically detects and ignores outliers (spikes) in the phase space to robustly fit the linear decay relationship, without needing ground truth spike times.
*   **`analyze_binned_performance`**: Evaluates the accuracy of spike reconstruction by calculating the Pearson correlation between binned ground truth and reconstructed spike counts.
*   **`cumsum_analysis`**: Compares the cumulative sum of ground truth and reconstructed spikes to assess long-term drift or scaling issues.

## Analysis Workflow (`preprocessing.ipynb`)
The notebook performs a step-by-step validation of the methods:

1.  **Configuration & Data Loading**:
    *   Loads spike train data (e.g., `spikes-10e4-ms_7.npy`).
    *   Sets simulation parameters (`tau = 100` ms).

2.  **Simulation**:
    *   Generates systematic calcium traces for a population of neurons based on the loaded spikes.

3.  **Spike Reconstruction**:
    *   Attempts to recover the original spike trains from the noisy calcium signals using the inverse filter.

4.  **Population Analysis**:
    *   Calculates statistics like the coefficient of variation (CV2) of inter-spike intervals.
    *   Compares the cumulative activity of true vs. reconstructed spikes.

5.  **Validation Plotting**:
    *   Visualizes original vs. reconstructed traces.
    *   Plots histograms of correlation performance across the population.

6.  **Tau Estimation**:
    *   **Cut Method**: Estimates $\tau$ using known spike times to clean the data (Baseline/Ideal case).
    *   **Robust Method**: Estimates $\tau$ using the RANSAC approach (Proposed/Practical case) to demonstrate its effectiveness in blind recovery.
