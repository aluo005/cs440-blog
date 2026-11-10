---
layout: post
title: "LeoCC: Making Internet Congestion Control Robust to LEO Satellite Dynamics"
date: 2026-11-09
paper_authors: "Z. Lai, Z. Li, Q. Wu, H. Li, J. Li, X. Xie, Y. Li, J. Liu, J. Wu"
paper_venue: "ACM SIGCOMM 2025"
paper_url: "https://dl.acm.org/doi/pdf/10.1145/3718958.3750491"
week: 7
tags: [congestion-control, leo-satellites, satellite-networks, routing, network-performance]
---

## Key Idea

The key problem is that traditional congestion control algorithms struggle in LEO satellite networks because frequent satellite movements cause sudden changes in bandwidth, latency, and packet loss that can be mistaken for congestion. The paper's core contribution is LeoCC, a congestion control algorithm that detects satellite connection reconfigurations and uses a reconfiguration-aware network model to adjust sending rates, achieving higher throughput and lower latency than existing congestion control algorithms.

## Critique

The paper convincingly demonstrates that LeoCC can adapt to rapidly changing satellite network conditions, as shown by achieving up to 85% throughput than BBRv3 in its real-world evaluations. However, the limitation is that the evaluation heavily focuses on Starlink networks, so its effectiveness across other LEO satellites remain uncertain. Also, LeoCC relies on accurately detecting connection reconfigurations, meaning missed detections could lead to inaccurate network estimates and suboptimal congestion control decisions.

## Connections

This paper connects to DCTCP and R+ congestion control algorithm. DCTCP uses ECN markings to adjust sending rates while R+ evaluates additional in-network signals can improve congestion control. LeoCC demonstrates that changes in RTT and packet loss do not necessarily indicate congestion, suggesting that congestion control could benefit from distinguishing actual congestion from changes in network conditions. Thus, systems such as R+ and DCTCP can potentially complement well with LeoCC to enable more precise congestion feedback. 