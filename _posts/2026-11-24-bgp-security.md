---
layout: post
title: "Passive Data-Plane Telemetry to Mitigate Long-Distance BGP Hijacks"
date: 2026-11-24
paper_authors: "S. Sengupta, H. Kim, D. Jubas, M. Apostolaki, J. Rexford"
paper_venue: "NINeS 2026"
paper_url: "https://2026.nines-conference.org/papers/p014-Sengupta.pdf"
week: 9
tags: [bgp, routing-security, hijacking, data-plane-telemetry, network-security]
---

## Key Idea

The key problem is traditional BGP hijack detection methods rely primarily on control-plane monitoring, which allows attackers to redirect traffic through distant networks while avoiding detection. The paper's core contribudtion is HiDe, a system that passively monitors minimum round-trip time (RTT) changes to identify long-distance BGP interception attacks. By detecting sudden increases in propagation delay directly in programmable switches, HiDe enables fast detection and mitigation without requiring continuous active probing.

## Critique

The paper convincingly demonstrates that passive RTT monitoring can effectively detect long-distance BGP hijacks, achieving detection within 0.5 seconds in real-world experiments and a false-positive rate below 0.012% in trace-based evaluation. However, its effectiveness heavily depends on geogrphical distance, meaning hijacks involving nearby countries/shorter detours may not produce large enough RTT changes to detect reliably. Additionally, false positives can happen from legitimate routing changes, which can cause HiDe to temporarily block legitimate traffic.

## Connections

This paper connects to Baltra's work on partial Internet reachability since they both demonstrate overlooked network measurements. Baltra's work in Taitao and Chiloe use distributed vantages points to identify partial connectivity, which I think can be used to detect near by link failures/isolated nodes that results in longer routing changes, allowing HiDe to better distinguish malicious BGP hijakcs vs. routing failures.