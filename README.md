# Smart City Environmental Monitoring Dashboard

A MATLAB App Designer GUI that lets anyone load a sensor dataset, explore it through automatically generated visualizations, run statistical analysis, and export a formatted PowerPoint report — all with a single click, no coding required.

![MATLAB](https://img.shields.io/badge/MATLAB-App%20Designer-orange)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

---

## Overview

Cities increasingly rely on sensor networks to monitor air quality, energy use, traffic, and other environmental parameters in real time. This project was built as a practical tool for exactly that: load a dataset, get instant visual and statistical insight, and produce a shareable report — without writing a single line of code.

The dashboard was validated end-to-end on a simulated 500-record smart city dataset (`SmartCityData.csv`) covering seven parameters: Temperature, Humidity, AQI, Noise Level, Traffic Density, Energy Consumption, and Rainfall. It also intentionally includes missing values and outliers so the tool's data-integrity and anomaly-detection features can be demonstrated on realistic, imperfect data.

Because it works with any structured tabular file, the same tool applies well beyond smart cities — industrial sensor logs, scientific measurements, financial time series, or any CSV/Excel dataset.

## Features

- **Universal data loading** — CSV, XLSX, XLS, TXT, DAT, and MAT files via a file-browser dialog, with automatic type detection.
- **One-click visualization** — Primary trend plot, comparative analysis plot, and a Pearson correlation heatmap, auto-generated and exported as PNGs.
- **Automated statistical analysis** — Mean, standard deviation, min/max, missing-value counts, outlier detection (median absolute deviation method), and trend direction (increasing/decreasing/stable) for every numeric column.
- **Data integrity feedback** — Color-coded status lamps (green/yellow/red) flag missing values and outliers at a glance.
- **Automated PowerPoint reporting** — Generates an 8-slide `.pptx` report (title, dataset overview, all three charts, statistical summary, automated insights, conclusion) using MATLAB Report Generator — no manual copy-pasting.
- **Live monitoring window** — A secondary window simulates a real-time operator display for a chosen data stream.
- **Data quality scoring** — An overall completeness score computed from missing-cell counts.

## Screenshots

**Trend analysis** (Temperature vs. Time)
![alt text](TrendPlot.png)

**Comparative analysis**

![alt text](ComparisonPlot.png)

**Correlation matrix**

![alt text](CorrelationPlot.png)

## Tech Stack

| Component | Tool |
|---|---|
| GUI framework | MATLAB App Designer |
| Statistics | MATLAB Statistics and Machine Learning Toolbox (`isoutlier`, `corrcoef`, `polyfit`) |
| Reporting | MATLAB Report Generator (`mlreportgen.ppt`) |
| Data I/O | `readtable`, MATLAB Tables |

## How It Works

1. **Load** — `Browse File` opens a file dialog, reads the data with `readtable`, and checks for missing values via `ismissing`. The integrity lamp updates immediately.
2. **Visualize** — `Generate Graphs` plots the primary trend and comparative charts and renders a correlation heatmap, exporting each as a PNG.
3. **Analyze** — `Analyze Trends` computes descriptive statistics, flags outliers and missing data, fits a linear trend per column, and calculates an overall data quality score.
4. **Report** — `Generate PPT Report` assembles everything — charts, stats, and insights — into a formatted 8-slide PowerPoint file.
5. **Monitor** — `Open Monitor` opens a live-style secondary window for focused, real-time-style observation of a chosen parameter.

## Getting Started

**Requirements**
- MATLAB R2021b
- Statistics and Machine Learning Toolbox
- Report Generator Toolbox

**Run it**
```
1. Clone this repo
2. Open UniversalDataMonitoring.mlapp in MATLAB App Designer
3. Click Run
4. Click "Browse File" and select SmartCityData.csv (included) — or any dataset of your own
```

**Generate the sample dataset yourself (optional)**
```matlab
% Regenerates SmartCityData.csv with fresh synthetic values,
% including injected missing values and outliers
GenerateSmartCityDataset
```

## Repository Contents

```
UniversalDataMonitoring.mlapp   MATLAB App Designer application (main GUI)
GenerateSmartCityDataset.m      Script to generate the sample dataset
SmartCityData.csv               Sample dataset (500 records, 7 parameters)
TrendPlot.png                   Sample output — trend chart
ComparisonPlot.png              Sample output — comparative chart
CorrelationPlot.png             Sample output — correlation heatmap
```

## Key Findings (Sample Dataset)

- Temperature and Humidity both show mild cyclical patterns across the 500-step window.
- AQI contains sharp, correctly-flagged anomalies (values of 300 and 350 against a normal range of ~73–130).
- Energy Consumption shows the strongest trend of all parameters, rising steadily — consistent with growing urban energy demand.
- Correlation analysis found a moderate positive relationship between AQI and Temperature, and a strong positive relationship between Energy Consumption and Time.
- Overall data quality score: **>99%** despite intentionally injected missing values.

## Team

Built as a vocational training project by 
```
Pratyush Tarania(myself)
Arpita Priyadarshini Sahoo(https://github.com/arpita99-ssy/arpita99-ssy)
Tadvab Pradhan
Abhipsa Khatwa
```
## License

This project is licensed under the MIT License — see the LICENSE file for details.
