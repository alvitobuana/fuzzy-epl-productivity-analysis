# Fuzzy EPL Productivity Analysis

This project implements a fuzzy inference system to analyze football team productivity based on English Premier League (EPL) match statistics. The system evaluates productivity using fuzzy logic approaches and compares the performance of Mamdani and Sugeno defuzzification methods.

## Overview

The analysis uses EPL match data with two primary variables:

* `HomeShotsOnTarget`
* `FullTimeHomeGoals`

These variables are transformed into fuzzy membership values to determine a productivity score.

## Features

* Fuzzy membership function visualization
* Fuzzy inference system implementation
* Mamdani defuzzification
* Sugeno defuzzification
* Productivity score generation
* Comparison between Mamdani and Sugeno outputs
* Difference analysis using Mean Absolute Difference (MAD)
* Data visualization using plots and histograms

## Technologies Used

* Python
* Jupyter Notebook
* NumPy
* Pandas
* Matplotlib
* Scikit-Fuzzy

## Files

* `fuzzy_epl_productivity_analysis.ipynb` – main notebook containing the analysis and fuzzy system implementation
* `epl_final.csv` – EPL dataset used for analysis

## Fuzzy Variables

### Input Variables

#### Shots on Target

* Low
* Medium
* High

#### Goals

* Low
* Medium
* High

### Output Variable

#### Productivity

* Low
* Medium
* High

## Methodology

1. Load and preprocess EPL match data
2. Define fuzzy membership functions
3. Create fuzzy inference rules
4. Apply Mamdani and Sugeno methods
5. Generate productivity scores
6. Compare both fuzzy approaches
7. Visualize and evaluate results

## Purpose

This project was created to explore fuzzy logic concepts and compare different fuzzy inference approaches in analyzing football productivity data.
