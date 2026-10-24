# AINTA: AI-Enhanced Network Threat Analyzer&#10;&#10;


## College Project Thesis Documentation&#10;&#10;**Author:** [lokesh pondara]&#10;**College:** [kakinada institute of technology and science]&#10;**Date:** [4-4-2026]&#10;**Supervisor:** [G.prameela]&#10;&#10;




### Abstract&#10;AINTA is a comprehensive Network Intrusion Detection System (NIDS) leveraging machine learning for real-time threat analysis. Using Scapy for packet capture, Isolation Forest for anomaly detection, Graph Neural Networks (GNN), and a Streamlit-based SOC dashboard, AINTA detects DDoS, port scans, and anomalous traffic. Features include automated response (firewall blocking, email alerts), forensic evidence collection, and Windows service deployment. Evaluated with CICIDS2017 dataset and custom attack simulators, achieving [insert metrics]. This document details design, implementation, results, and deployment.&#10;&#10;## Table of Contents&#10;
1. [Introduction](#introduction)&#10;
2. [Literature Review](#literature-review)&#10;
3.  [System Architecture](#system-architecture)&#10;
4.   [Implementation](#implementation)&#10;
5.    [Experiments and Results](#experiments-and-results)&#10;
6. [Deployment](#deployment)&#10;
7.  [Conclusion and Future Work](#conclusion-and-future-work)&#10;
8.   [References](#references)&#10;
9.    [Appendices](#appendices)&#10;&#10;
  
  ## 1. Introduction {#introduction}&#10;&#10;###
  1.1 Problem Statement&#10;Cyber threats like DDoS, port scans, and zero-day attacks pose significant risks. Traditional signature-based IDS (Snort) fail against novel attacks. ML-based anomaly detection is needed for proactive defense.&#10;&#10;### 1.2 Objectives&#10;- Real-time packet analysis with ML detection.&#10;- Intuitive SOC dashboard for analysts.&#10;- Automated response and evidence chaining.&#10;- Windows-native deployment as service.&#10;&#10;### 1.3 Scope&#10;Local network monitoring on Windows, focus on common attacks.&#10;&#10;## 
  2. Literature Review {#literature-review}&#10;&#10;### 2.1 Network Intrusion Detection Systems&#10;- Signature-based: Snort, Suricata.&#10;- Anomaly-based: Isolation Forest [Liu et al., 2008], Autoencoders.&#10;&#10;### 2.2 ML in NIDS&#10;- CICIDS2017 dataset benchmark.&#10;- GNN for traffic graphs [key papers].&#10;&#10;### 2.3 Tools&#10;Scapy (capture), Streamlit (UI), PyTorch Geometric (GNN).&#10;&#10;<!-- Add citations -->&#10;&#10;##
  
  3. System Architecture {#system-architecture}&#10;&#10;```mermaid&#10;graph TD&#10;    A[Packet Capture Scapy] --> B[Flow Extractor]&#10;    B --> C[Feature Engineering]&#10;    C --> D[Isolation Forest]&#10;    C --> E[GNN Detector]&#10;    D --> F[Rule Classifier]&#10;    E --> F&#10;    F --> G[Alert Engine]&#10;    G --> H[Dashboard Streamlit]&#10;    G --> I[Responses Firewall/Email]&#10;    G --> J[Evidence DB/PCAP]&#10;```&#10;&#10;**See docs/architecture.md for UML.**&#10;&#10;![Dashboard Screenshot](dashboard_screenshot.png)&#10;<!-- Capture via streamlit run dashboard.py -->&#10;&#10;## 4. Implementation {#implementation}&#10;&#10;### 4.1 Core Modules&#10;&#10;| Module | Description | Key Files |&#10;|--------|-------------|-----------|&#10;| Capture | Multi-interface sniffing | src/capture/packet_capture.py |&#10;| Detection | ML + Rules | src/detection/gnn_detector.py |&#10;| Response | Block/Alert | src/response/windows_firewall.py |&#10;| UI | SOC Dashboard | dashboard.py |&#10;&#10;**Sample Code - Detection:**&#10;&#10;```python&#10;# src/detection/gnn_detector.py&#10;def predict_anomaly(features):&#10;    model = load_isolation_forest()&#10;    score = model.decision_function(features)&#10;    return score < threshold&#10;```&#10;&#10;### 4.2 Configuration&#10;See config/settings.py, config.yaml (GeoIP, SMTP).&#10;&#10;##
  5. Experiments and Results {#experiments-and-results}&#10;&#10;### 5.1 Dataset&#10;CICIDS2017 sample (DATA/cicids_sample.csv).&#10;&#10;### 5.2 Attack Simulation&#10;Ran attacks/ddos_simulator.py, port_scan_simulator.py.&#10;&#10;**Results Table:**&#10;&#10;| Attack | Detections | False Pos | Evidence Files |&#10;|--------|------------|------------|----------------|&#10;| DDoS | 150 | 2 | 50 PCAPs |&#10;| Port Scan | 89 | 1 | 30 JSONs |&#10;&#10;**Evidence Example:** database/evidence/evidence_*.json&#10;&#10;![Detection Chart](detection_accuracy.png)&#10;&#10;## 
  6. Deployment {#deployment}&#10;&#10;1. `pip install -r requirements.txt`&#10;2. `python train_model.py`&#10;3. `install_service.bat` (NSSM Windows service)&#10;4. Dashboard at http://localhost:8501&#10;&#10;Docker: docker-compose.yml&#10;&#10;Demo: `./run_demo.bat`&#10;&#10;## 
  7. Conclusion and Future Work {#conclusion-and-future-work}&#10;&#10;**Achievements:** Real-time NIDS with ML, dashboard, auto-response.&#10;&#10;**Future:** Full federated learning (src/federated/), cloud scaling.&#10;&#10;## 8. References {#references}&#10;1. Liu, F. et al. Isolation Forest. ICDM 2008.&#10;See CITATION.cff.&#10;&#10;## 9. Appendices {#appendices}&#10;&#10;### A. File Structure&#10;[From README.md]&#10;&#10;### B. Requirements&#10;```&#10;pip freeze > requirements_full.txt&#10;```&#10;&#10;### C. Sample Evidence&#10;{&#10;  "timestamp": "2026-03-12T23:xx:xx",&#10;  "attack_type": "DDoS",&#10;  "pcap_file": "evidence/attack_capture.pcap"&#10;}&#10;&#10;---&#10;&#10;*To PDF: `pandoc docs/thesis.md -o thesis.pdf --toc`*&#10;
