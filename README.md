# Quantum Transformer Architecture for Sequence Classification and Context-Aware Learning (QTSC)

## Project Overview

This research proposes QTSC, a hybrid Quantum Transformer architecture for sequence classification and context-aware learning.

The proposed framework combines a classical Transformer encoder with a small Variational Quantum Circuit (VQC). The Transformer extracts contextual features from input sequences, while the quantum circuit processes projected features to generate quantum representations. These features are combined with classical features for the final classification.

The research aims to investigate whether quantum feature transformation can provide useful representations beyond classical alternatives.

## Research Objectives

- Design a hybrid quantum-classical architecture for sequence classification.
- Combine Transformer-based contextual learning with variational quantum circuits.
- Explore quantum feature encoding and measurement.
- Study the effect of different qubit configurations and circuit depths.
- Compare the proposed architecture with classical machine learning baselines.
- Evaluate predictive performance alongside computational cost.

## Proposed Architecture

The QTSC framework consists of the following components:

1. Input embedding and positional representation.
2. Classical Transformer encoder.
3. Classical feature projection and dimensionality reduction.
4. Quantum angle encoding.
5. Parameterized variational quantum circuit.
6. Quantum measurement using expectation values.
7. Classical and quantum feature fusion.
8. Final classification layer.

## Proposed Datasets

The research plans to evaluate the architecture using three sequence-classification datasets:

- **UCI Human Activity Recognition (UCI HAR):** Sensor-based human activity recognition.
- **ECG200:** Electrocardiogram time-series classification.
- **AG News:** News text classification.

## Quantum Circuit Configurations

The proposed experiments consider quantum circuits with:

- 2 qubits
- 4 qubits
- 6 qubits

Different circuit depths and measurement settings will also be investigated.

## Baseline Models

The proposed QTSC architecture will be compared against:

- Long Short-Term Memory (LSTM)
- Classical Transformer
- Capacity-matched classical projection model

## Evaluation Metrics

The planned evaluation includes:

- Accuracy
- Macro Precision
- Macro Recall
- Macro F1-Score
- Training time
- Inference latency
- Circuit resource requirements

Ablation experiments will also examine the contribution of individual architecture components.

## Research Status

**Current status: Research proposal and implementation pending.**

The paper defines the proposed architecture and experimental methodology. The experiments have not yet been conducted, so no benchmark results or quantum advantage claims are reported.

## Future Work

- Implement the complete QTSC framework on a quantum simulator.
- Validate the classical and quantum components.
- Conduct experiments using the proposed datasets.
- Compare QTSC with the selected baseline models.
- Perform ablation studies and computational cost analysis.
- Explore possible experiments on physical quantum hardware.


## Authors

- Dr. Anand Prakash
- B S Vanisha Babu
- Aswin K

Department of Computer Science and Engineering  
Presidency University, Bengaluru, India

---
