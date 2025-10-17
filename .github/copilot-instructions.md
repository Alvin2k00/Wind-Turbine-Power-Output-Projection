# Wind Turbine Data Analysis Project - AI Agent Instructions

## Project Overview
This is a wind turbine performance analysis project using machine learning to analyze turbine operational data. The project focuses on correlating wind conditions with power output and comparing actual vs theoretical performance.

## Data Architecture & Key Files

### Core Data Structure
- **Primary Dataset**: `archive (1)/T1.csv` (50,532 rows)
  - Time-series data with 10-minute intervals from 2018
  - Columns: `Date/Time`, `LV ActivePower (kW)`, `Wind Speed (m/s)`, `Theoretical_Power_Curve (KWh)`, `Wind Direction (°)`
  - Real vs theoretical power comparison is central to the analysis

### Analysis Notebook
- **`main.ipynb`**: Primary analysis notebook using scikit-learn ML pipeline
  - Standard imports: numpy, matplotlib, pandas, sklearn (LinearRegression, train_test_split, mean_squared_error)
  - Currently minimal but set up for regression analysis

## Development Patterns & Conventions

### Data Analysis Workflow
1. Load wind turbine operational data from CSV
2. Focus on power prediction using wind speed/direction features
3. Compare actual power output (`LV ActivePower`) vs theoretical curves (`Theoretical_Power_Curve`)
4. Use linear regression as baseline model for performance prediction

### Key Analysis Areas
- **Power Curve Analysis**: Relationship between wind speed and power output
- **Efficiency Analysis**: Actual vs theoretical power generation gaps
- **Temporal Patterns**: Time-series analysis of turbine performance
- **Environmental Factors**: Wind direction impact on power generation

## Project-Specific Guidelines

### Data Handling
- Time data is in `DD MM YYYY HH:MM` format
- Power measurements in kW (actual) vs KWh (theoretical) - watch units!
- Wind speed in m/s, direction in degrees (0-360°)
- Missing data handling should preserve time-series continuity

### ML Model Considerations
- Primary target: `LV ActivePower (kW)` prediction
- Key features: Wind speed, wind direction, time-based features
- Baseline model: Linear regression (already imported)
- Performance metrics: Focus on RMSE for power prediction accuracy

### Visualization Priorities
- Power curves (wind speed vs power output)
- Actual vs predicted power scatter plots
- Time-series plots showing operational patterns
- Wind rose diagrams for directional analysis

## Development Environment
- Jupyter notebook environment for iterative analysis
- Standard scientific Python stack (numpy, pandas, matplotlib, sklearn)
- CSV data source (compressed archive format)
- Focus on renewable energy domain knowledge

## Critical Domain Knowledge
- Wind turbines have cut-in speeds (~3-4 m/s) and cut-out speeds (~25 m/s)
- Power output follows cubic relationship with wind speed (below rated speed)
- Wind direction affects power due to turbulence and wake effects
- Theoretical power curves represent manufacturer specifications under ideal conditions