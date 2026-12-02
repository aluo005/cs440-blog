---
layout: post
title: "Who Holds the Steering Wheel? Opacity and Consolidation in CDN Replica Selection"
date: 2026-12-01
paper_authors: "R. Kumar, F. E. Bustamante, M. Flores"
paper_venue: "NINeS 2026"
paper_url: "https://2026.nines-conference.org/papers/p023-Kumar.pdf"
week: 10
tags: [cdn, replica-selection, dns, anycast, network-measurement]
---

## Key Idea

The key problem is CDN replica selection strategies are largely hidden from users and operators, making it difficult to understand how traffic is routed and how centralized DNS resolvers influence these decisions. The paper's core contribution is a measurement methodlogy that uses RIPE Atlas probes and geographically distributed DNS resolvers to infer whether CDNs use DNS-based routing, global anycast, or regional anycast. By evaluating 17 CDNs across 19 countires, the authors found that DNS-based selection remains dominant, accounting for over 70% of the CDNs studied.

## Critique

The paper convincingly demonstrates that CDN replica selection strategies can be inferred through external latency measurements without requiring access to providers' internal infrastructure. However, its methodology relies on latency differences between replicas, which may be influenced by factors such as congestion, routing changes, and uneven geographic distribution of CDN servers. The evaluation uses only one RIPE Atlas vantage point per country, potentially missing variations in replica selection within individual countries.

## Connections

This paper also connects to Baltra's work on partial Internet reachability. Both uses vantage points to measure network behavior, demonstrate vantage points as an effective approach. Taitao and Chiloe can also be used to not only measure, but also explain some of causes of CDN replica selection decisions.