# Bond Slip Analysis Toolkit

An open-source Python toolkit for analyzing reinforced concrete pull-out test data.

This project supports structural engineering researchers who need to process experimental bond performance data from monotonic and cyclic pull-out tests. The toolkit focuses on bond stress-slip behavior, cumulative energy dissipation, stiffness degradation, and reinforcement strain evaluation.

## Main Features

- Calculate bond stress from pull-out load data
- Plot bond stress-slip curves
- Identify peak bond stress and corresponding slip
- Calculate cumulative energy dissipation under cyclic loading
- Evaluate stiffness degradation by cycle
- Extract reinforcement tensile strain data
- Export processed results to Excel and CSV files

## Research Background

Bond performance between reinforcing bars and concrete is a key factor in reinforced concrete behavior. In pull-out tests, the bond stress-slip relationship is commonly used to evaluate bond strength, bond degradation, and failure mechanism.

This toolkit was developed to support experimental data processing for reinforced concrete, ultra-high-performance concrete, fiber-reinforced concrete, and nano-modified cementitious composites.

## Target Users

- Structural engineering researchers
- Graduate students working on reinforced concrete experiments
- Researchers analyzing pull-out test data
- Engineers studying bond stress-slip behavior

## Example Analysis Items

The toolkit can be used to analyze:

- Maximum bond stress
- Slip at maximum bond stress
- Cumulative energy dissipation up to peak bond stress
- Cumulative energy dissipation at half-cycle before peak bond stress
- Stiffness degradation under repeated loading
- Reinforcement strain response before yielding

## Planned Functions

- Automatic Excel data import
- Bond stress-slip curve generation
- Cycle-by-cycle energy dissipation calculation
- Reinforcement strain extraction
- Batch processing for multiple specimens
- Research-ready summary table export

## Folder Structure

```text
bond-slip-analysis-toolkit/
├── data/
│   └── sample_data.csv
├── src/
│   └── bond_slip_analysis.py
├── examples/
│   └── example_analysis.ipynb
├── results/
├── README.md
├── LICENSE
└── requirements.txt
