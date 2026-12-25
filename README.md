# Hi, I'm Birkan 👋

I am a PhD candidate at the [Institute for Networked Cyber-Physical Systems](https://www.tuhh.de/ncps/team) at Hamburg University of Technology (TUHH), working at the intersection of applied machine learning and wireless communication protocols. I build measurement systems, collect data from real networks, and turn it into temporal models that run on the device.

## 📡 Research

My PhD is on adaptive communication for teleoperated and autonomous vessels in the [CAPTN Fjord Area](https://captn.sh/en/news-englisch/) projects. It has led to 6 first-author papers and a [Best Paper Award](https://www.ieeelcn.org/Annals_Awards.html) at IEEE LCN 2025.

- **Measurement:** 5G and Starlink measurement systems on two vessels, NB-NTN measurements over Skylo GEO and Iridium LEO satellites, and three open datasets (Fjord5G, FjordLink, and CanalLink)
- **L1 and L3 data:** a cellular radio environment map that combines L1 signal metrics with L3 handover information
- **Efficient on-device models:** resource-efficient temporal models (GRU, LSTM, and Transformer) designed for on-device prediction of cellular bandwidth and handovers (BandSeer and CapAware)
- **Video streaming:** FrameTrace, a frame-level telemetry framework for Media over QUIC

## 📱 Industry

I was a Cellular Protocol AI/ML Engineer intern at Apple in Munich (April to September 2026), where I brought applied machine learning to cellular communication protocols. I worked end-to-end:

- Rebuilt the data-processing pipeline that turns raw L1 and L2 modem data into inputs for temporal models, making it significantly faster
- Designed, trained, and benchmarked temporal ML models (GRU, LSTM, and Transformer) on this data; the best model significantly outperformed the baselines
- Implemented the best temporal model on-device in the RRC layer of Apple's cellular modem and profiled its live performance on a test device
- Built offline ML pipelines from scratch that classify network behavior and turn the results into generalizable, lightweight decision rules for the device

## 📄 Publications, code, and open datasets

| Date | Project | What it is | Published at |
|---|---|---|---|
| Oct&nbsp;2026 | [CanalLink](https://github.com/ds-kiel/CanalLink) | 5G and LEO satellite measurements on inland waterways | IEEE LCN (MarCaS) |
| Oct&nbsp;2025 | [CapAware](https://github.com/ds-kiel/CapAware) | Capacity-aware uplink bandwidth prediction with integrated handover prediction | IEEE LCN, 🏆 **Best Paper Award** |
| Sep&nbsp;2025 | [FrameTrace](https://doi.org/10.1145/3746441.3748231) (paper) | Frame-level telemetry for Media over QUIC video streaming | ACM SIGCOMM (EMS workshop) |
| Sep&nbsp;2025 | [FjordLink](https://github.com/ds-kiel/FjordLink) | Combined Starlink and 5G dataset from a research vessel | ACM SIGCOMM (LEO-NET workshop) |
| Jun&nbsp;2025 | [Fjord5G](https://github.com/ds-kiel/Fjord5G) | 5G dataset for coastal maritime connectivity ([Zenodo](https://doi.org/10.5281/zenodo.14627352)) | IEEE VTC-Spring |
| Oct&nbsp;2024 | [BandSeer](https://github.com/ds-kiel/BandSeer) | Bandwidth prediction for cellular networks with a stacked Bi-LSTM | IEEE LCN |

## 🛠️ What I work with

- **Machine learning:** PyTorch, temporal models, time series analysis, efficient on-device inference, model optimization
- **Wireless and protocols:** LTE/5G NR (L1-L3), NTN (Starlink LEO, Skylo GEO, Iridium LEO), QUIC, MASQUE
- **Hardware:** cellular modems (Quectel/Qualcomm, Apple, Nordic), NVIDIA Jetson
- **Systems:** Python, C, large-scale data analysis pipelines, edge AI deployment

[Google Scholar](https://scholar.google.com/citations?user=QLvm5EAAAAAJ&hl=en) | [LinkedIn](https://www.linkedin.com/in/birkandenizer/)
