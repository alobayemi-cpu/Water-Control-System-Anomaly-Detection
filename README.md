# Detecting Anomalous Pump-Control Commands in Water Treatment Control Systems

## A Setpoint-Aware Monitoring Framework

**Author:** Olayemi V. Aloba  
**Institution:** Georgia Southern University

## Research Overview

This research develops and evaluates a lightweight, explainable cybersecurity monitoring framework for detecting anomalous pump-control commands in industrial water-control systems.

The framework combines setpoint-specific statistical thresholds with physical-state operating rules to improve anomaly monitoring coverage and support operational safety.

## Technologies and Methods

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib
- Statistical anomaly detection
- Percentile-based threshold development
- Rule-based monitoring
- Industrial Control Systems (ICS)
- Operational Technology (OT) cybersecurity

## Experimental Dataset

The research utilizes an experimental two-tank water-control system dataset containing:

- 30,600 observations
- 17 operating setpoints ranging from 10% to 90%
- 21,420 training observations
- 9,180 testing observations

## Research Methodology

1. Baseline data analysis
2. Training and testing data preparation
3. Setpoint-specific 99th-percentile threshold development
4. Synthetic pump-command anomaly detection
5. Detection performance evaluation
6. Detection sensitivity analysis
7. Physical-state operating-rule development
8. Combined statistical and physical-state monitoring

## Key Findings

| Performance Metric | Result |
|---|---:|
| Recall | 100% |
| Precision | 66.23% |
| F1-score | 79.68% |
| False-positive rate | 0.562% |
| Relative increase in combined warning coverage | 33.33% |

The results demonstrate that combining statistical monitoring with physical-state information can provide broader warning coverage than either approach independently under the evaluated experimental conditions.

## Repository Contents

- `Water_Control_Anomaly_Detection.ipynb` — Complete Python implementation
- `Baseline_50pct.csv` — Baseline experimental dataset
- `trained_thresholds.csv` — Learned statistical thresholds
- `final_detection_metrics.csv` — Detection performance metrics
- `final_detection_results.csv` — Anomaly detection results
- `command_strength_results.csv` — Detection sensitivity analysis
- `physical_safety_scenarios.csv` — Constructed physical operating scenarios
- `physical_safety_summary.csv` — Physical-state monitoring summary
- `combined_detection_results.csv` — Combined monitoring results
- `research_summary.txt` — Research summary
- PNG files — Experimental graphs and visualizations

## Experimental Visualizations

### Confusion Matrix

![Confusion Matrix](confusion_matrix.png)

### Detection Sensitivity Analysis

![Detection Sensitivity](detection_strength.png)

### Combined Monitoring Comparison

![Physical Safety Comparison](physical_safety_comparison.png)

## Research Limitations

This study uses laboratory operating data, synthetic command modifications and hypothetical physical operating limits. The framework represents a proof of concept and requires further validation before real-world deployment.

## Research Areas

Industrial Cybersecurity | Operational Technology Security | Critical Infrastructure Protection | Data Analytics | Anomaly Detection | Physical Safety Monitoring
