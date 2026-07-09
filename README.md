# Traffic Congestion Compartmental Modeling

## Overview
This repository contains a Python-based compartment model designed to analyze and predict traffic flow monitoring data over a U.S. metropolis. By treating distinct city regions as model compartments, the project tracks how the "traffic population" dynamically moves between neighboring areas. 

The original dataset is sourced from the [Tabular Playground Series (March 2022) on Kaggle](https://kaggle.com/competitions/tabular-playground-series-mar-2022).

## Technologies Used
* **Python**
* **NumPy & Pandas:** For data ingestion, reshaping, and time-sequence preprocessing.
* **SciPy (`solve_ivp`, `optimize.minimize`):** For solving initial value problems and parameter optimization.
* **Matplotlib:** For visualizing predicted solutions versus measured traffic and mapping residuals.

## Mathematical Model
The core of the simulation relies on a system of ordinary differential equations (ODEs). The rate of transport accounts for the carrying capacity of neighboring regions to ensure traffic correctly slows down and halts as maximum capacity ($T_{max}$) is reached. 

The rate of change for traffic in region $i$ ($\dot{T}_i$) is given by:

$$\dot{T}_i = - \left( \sum_{n \in N_i} \alpha_{in} T_i (T_{max} - T_i)(T_{max} - T_n) \right) + \left( \sum_{n \in N_i} \alpha_{ni} T_n (T_{max} - T_n)(T_{max} - T_i) \right) + \phi(t) T_i$$

* **$T_i$**: Traffic levels in each city region (measured in cars).
* **$T_{max}$**: Maximum carrying capacity before traffic halts.
* **$\alpha_{in}$**: Proportionality factor for the connection efficiency between regions.
* **$\phi(t)$**: A time-dependent source/sink rate to account for traffic appearing and disappearing based on the time of day.

## Optimization
The model utilizes ordinary least squares optimization, minimizing the weighted residual sum of squares using the Nelder-Mead method to find the optimal parameters for $T_{max}$, $\alpha$, and $\phi(t)$.
