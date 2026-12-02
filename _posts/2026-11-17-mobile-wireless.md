---
layout: post
title: "BISCAY: Practical Radio KPI Driven Congestion Control for Mobile Networks"
date: 2026-11-17
paper_authors: "J. Larrea, T. Shreedhar, A. Niemi, A. Sefiane, M. K. Marina"
paper_venue: "NINeS 2026"
paper_url: "https://2026.nines-conference.org/papers/p015-Larrea.pdf"
week: 8
tags: [congestion-control, mobile-networks, radio-kpi, bandwidth-estimation, 5g]
---

## Key Idea

The key problem is that traditional congestion control algorithms struggle to accurately estimate available bandwidth in cellular networks, as wireless conditions fluctuates rapidly. The paper's core contribution is BISCAY, which is a congestion control algorithm that directly uses radio KPI measurements to derive cellular bandwidth (rather than estimating) and dynamically adjust the congestion window. This allows BISCAY to sginificantly reduce average and tail latency while maintaining/improving throughput comapred to existing congestion control algorithms.

## Critique

The paper convincingly demonstrates that directly using radio KPIs can improve congestion controls, achieving over 90% reductions in delay in many evaluated scenarios while maintaining comparable throughput. The problem is that the evaluation heavily relied on prerecorded cellular traces replayed in an emulator, where same underlying wireless conditions influence both emulated link capacity and BISCAY's bandwidth estimates. This may favor BISCAY compared to the other traditional algorithms, but author attempted to justify by validating BISCAY on real cellular networks. BISCAY also relies on chipset-specific diagnostic interfaces which means it relies on specific hardware features.

## Connections

This paper connects well to LeoCC and R+ since they both tackle improvement on existing congestion control algorithnms. Much like BISCAY, LeoCC detects satellite reconfigurations to adapt to rapidly changing bandwidth, kind of like how BISCAY uses radio KPIs. BISCAY in a sense kind of contradicts R+ algorithm ,which finds additional in-network telemetry often provides limited benefits over modern e2e measurements, but BISCAY demonstrates they can be valuable. However, BISCAY operates on a wireless cellular environment, which behaves differently.