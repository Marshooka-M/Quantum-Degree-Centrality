Quantum Degree Centrality

Overview

This repository contains Python implementations of quantum-inspired degree centrality measures for network analysis. The experiments include synthetic networks, protein–protein interaction networks, and complex-weighted EEG functional brain networks.

Centrality Measures

Degree Centrality (DC)

Quantum Degree Centrality (QDC)

CDC — normalized magnitude-based centrality

Complex Quantum Degree Centrality (CQDC)

Böttcher–Porter Equation (18) (BP18)

The applicable centrality measures are evaluated in each experimental setting.

Repository Structure

Directory

Description

01_Synthetic_Networks

Synthetic complex-weighted network experiments

02_PPI_Network

Protein–protein interaction network analysis

03_EEG_Network

EEG functional connectivity and centrality analysis

Data Availability

Synthetic Networks

The synthetic networks are generated using predefined graph topologies and edge weights specified in the notebook.

Protein–Protein Interaction Network

Protein–protein interaction data for Mycobacterium tuberculosis H37Rv.

Dataset source: STRING

EEG Functional Networks

Preprocessed EEG data in CLN3 disease and NIH healthy volunteers.

Dataset: OpenNeuro ds008896

Version: 1.0.1

DOI: https://doi.org/10.18112/openneuro.ds008896.v1.0.1

Installation


Reproducibility

The notebooks contain the data-processing, network-construction, centrality-computation and analysis procedures used in the study.

Download the corresponding datasets from their original sources, configure the dataset paths and execute the relevant notebooks sequentially.

Citation

Please cite the associated manuscript and archived software release when using this repository.
