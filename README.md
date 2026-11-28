# greenhouse-dflca-footprint
Reproducible data and code for the first empirical DF-LCA study on a tomato greenhouse IoT system: sampling interval and sensor redundancy trade-offs, 180 fixed-seed GRU runs, measured carbon footprint and Pareto decision rules.
# tomato-dflca

Reproducibility package for the paper *"Accuracy–Digitization Footprint
Trade-off of Sampling Intervals and Sensor Redundancy in an IoT-Equipped
Tomato Greenhouse: A DF-LCA Empirical Case Study"* (Liao, Yu, Chen, Huang
and Marinello).

Using 110 days of minute-level sensor data from a 192 m² commercial tomato
greenhouse, this repository reproduces a controlled factor experiment over
three sampling intervals (1/5/10 min) and three sensor configurations
(single, corrected and raw dual-sensor fusion). It contains 15 seed-fixed
analysis scripts covering 180 GRU training runs, CodeCarbon energy
measurement, DF-LCA carbon accounting, paired non-inferiority statistics,
real-outage resilience analysis and Pareto optimization. Key finding:
10-min sampling is statistically non-inferior to 1-min for temperature
forecasting while reducing annual operational carbon footprint up to
~600-fold.
