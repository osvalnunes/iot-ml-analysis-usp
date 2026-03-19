# IoT/IIoT Data Analysis and Anomaly Detection

This repository presents a compact but research-oriented workflow for analyzing IoT sensor-network data using Python. The project was designed to showcase competencies relevant to graduate-level work in data analysis, machine learning, Linux-based experimentation, and computational research.

## Research motivation

Reliable monitoring in IoT and IIoT environments depends on the joint analysis of network and environmental variables. Beyond simple visualization, this project proposes a small analytical pipeline that integrates:

- exploratory analysis of sensor-network indicators;
- construction of derived performance metrics;
- anomaly detection with an unsupervised machine learning model;
- reproducible outputs suitable for technical reports and academic discussion.

## Repository structure

```text
.iot-ml-analysis-usp/
├── README.md
├── requirements.txt
├── data/
│   └── sensor_data.csv
├── src/
│   └── analyze_iot_data.py
├── analysis/
│   └── README_NOTEBOOK.md
└── docs/
    └── generated outputs
```

## Dataset

The dataset is synthetic and represents a time series of sensor and network conditions. Variables include:

- temperature
- humidity
- packet loss
- latency
- throughput
- residual energy
- anomaly label for reference

Although small, the dataset is structured to support a research-style demonstration of analysis and anomaly detection in constrained networks.

## Methodology

The workflow follows four stages:

### 1. Data validation
The script verifies column integrity and ensures the dataset can be processed safely.

### 2. Metric engineering
Two derived indicators are computed:

- **Efficiency Index** = throughput / energy
- **Network Stress Index** = combined score based on packet loss and latency

These metrics help summarize communication degradation and energy-performance tradeoffs.

### 3. Unsupervised machine learning
An **Isolation Forest** model is applied after feature standardization to identify anomalous operational periods without relying on supervised labels.

### 4. Reproducible outputs
The pipeline exports:

- processed dataset
- summary statistics
- throughput plot
- energy trend plot
- network stress plot
- anomaly visualization

## How to run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python src/analyze_iot_data.py
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python src\analyze_iot_data.py
```

## Main contributions

- Demonstrates a reproducible Python workflow for IoT/IIoT data analysis.
- Connects network performance and resource consumption in a single pipeline.
- Includes unsupervised anomaly detection for research-oriented experimentation.
- Produces figures and tables ready for reports, presentations, or portfolio review.

## Possible extensions

- apply supervised classifiers to labeled attack datasets;
- integrate real WSN or IIoT traces;
- compare different anomaly detection models;
- add statistical hypothesis testing;
- connect the workflow to simulated data from OMNeT++ or Cooja.

## Author

**Osvaldo Nunes**  
M.Sc. student in Computer Engineering, Polytechnic School of the University of São Paulo (USP).
