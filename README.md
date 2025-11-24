Spatio-Temporal Proxy Learning for Air Quality Estimation

Inferring PM2.5 from CO₂, Temperature, Humidity, and Spatial Networks

📌 Overview

This repository contains a full experimental framework for forecasting particulate matter concentration (PM2.5) using proxy environmental sensors (CO₂, humidity, temperature). We design and evaluate multiple deep learning architectures ranging from pure temporal models to explicit spatio-temporal neural frameworks.

Our central objective is to enable accurate PM2.5 estimation without requiring a PM2.5 sensor, allowing air-quality inference at unseen locations, lowering hardware cost, and enabling scalable monitoring networks.

🧠 Research Motivation

Direct PM2.5 sensing is expensive, maintenance-heavy, and sparse in real-world deployments. However, environmental dimensions such as humidity and CO₂ are strongly correlated with air-quality dynamics.

We explore whether PM2.5 can be accurately reconstructed using:

cross-sensor dependencies,

spatio-temporal correlations,

temporal lag patterns,

spatial geometric weighting.

Our research direction aligns with sensor networks, environmental ML modeling, and proxy inference frameworks.

📂 Repository Structure
.
├── 01_Baseline/               # basic temporal LSTM forecasting
│   ├── SP_Learner_Basic.ipynb
│   └── Basic_SP.ipynb
│
├── 02_SensorDependency/       # leave-one-sensor-out experiments
│   ├── Latest_SPATIAL(Sensor_Prediction).ipynb
│   └── NewTrain_Latest_SPATIAL(Sensor_Prediction).ipynb
│
├── 03_SpatioTemporalProxy/    # full spatio-temporal proxy architecture
│   ├── Spatial_Temporal_BiLSTM.ipynb
│   ├── SpatialModel_IMB(With_Weight_Func).ipynb
│   ├── Without_weight_function(latest).ipynb
│   ├── SPATIAL_Temp_Spat.ipynb
│   └── spatial(proxy_learner).py
│
└── README.md

🔬 Experimental Dataset

sensor deployment: 4 distributed IoT sensor nodes

variables:

CO₂ (ppm)

Humidity (%RH)

Temperature (°C)

PM2.5 (µg/m³)

time resolution: 1-minute granularity

duration: multiple weeks continuous data stream

All sensors are aligned on a common temporal index.

🏛️ Model Architectures
1) Baseline BiLSTM (temporal-only)

Purpose: establish a lower-bound performance

learns only time-based patterns

no spatial modeling

no proxy inference

multivariate → multivariate forecasting

2) Leave-One-Sensor-Out Modeling (dependency analysis)

Purpose: quantify redundancy & dependency between sensors

For each experiment:

remove 1 sensor

train model on remaining N-1 sensors

reconstruct the missing sensor

record reconstruction error

This produces a cross-sensor dependency map.

3) Spatio-Temporal Proxy Learner (full model)

Purpose: infer PM2.5 at sensor-absent locations

Model components:

BiLSTM (temporal dynamics)

Permutation (feature/channel transposition)

BiLSTM (spatial dependencies)

Spatial weighting matrix W_norm

Virtual sensor estimation at target position

Spatial reasoning:

nearby sensors exert stronger influence

distant sensors contribute less

target position acts as implicit latent sensor

This architecture enables:

virtual PM2.5 sensing at arbitrary coordinates

🧪 Evaluation Metrics

Measured for each sensor & experimental setting:

Mean Absolute Error (MAE)

Root Mean Squared Error (RMSE)

R² Coefficient

MAPE (%)

🔍 Key Findings

✔ Baseline temporal-only models capture general trends but lack spatial sensitivity.
✔ Leaving out a single sensor often yields <10–20% performance degradation → indicates cross-sensor redundancy.
✔ Spatial weighting significantly improves accuracy, especially when predicting at target locations without real sensors.
✔ The final proxy model demonstrates strong inference performance even without direct PM2.5 inputs.

📜 Scientific Contribution

This research demonstrates that:

PM2.5 can be estimated from cheaper sensors

cross-sensor relationships can be learned via spatial LSTMs

virtual sensing at unobserved locations is feasible

this enables scalable low-cost air quality networks

Our approach is generalizable to:

smart city sensing

building ventilation & HVAC

greenhouse & agricultural monitoring

industrial sensor networks

IoT predictive systems

🧑‍💻 Implementation Notes

All models implemented in TensorFlow/Keras

Training performed on GPU

Random seeds fixed for reproducibility

Missing values handled via:

masking

linear interpolation

🧭 Future Directions

Graph Neural Networks (GNN) over sensor topology

Transformers for temporal modeling

Dynamic weighting based on wind direction

Adaptive sensor placement optimization

Uncertainty quantification (Bayesian deep learning)

👤 Author

Nguyen Hoang Nam
Data Science, VinUniversity
Lead Researcher — Environmental ML & Spatio-Temporal Forecasting

📨 Contact / Collaboration

If you are a researcher, supervisor, or lab exploring ML for sensor networks, spatial modeling, or multimodal inference — I would be glad to collaborate or discuss further.

⚠️ Final Note

This repository reflects ongoing research bridging environmental science and machine learning — with emphasis on model architecture design, inference robustness, and real-world sensor deployment constraints.