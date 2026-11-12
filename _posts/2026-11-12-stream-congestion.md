---
layout: post
title: "Tight Loops, Smooth Streams: Responsive Congestion Control for Real-Time Video"
date: 2026-11-12
paper_authors: "P. Karimi, S. Fouladi, V. Sivaraman, M. Alizadeh"
paper_venue: "NINeS 2026"
paper_url: "https://2026.nines-conference.org/papers/p009-Karimi.pdf"
week: 8
tags: [congestion-control, real-time-video, video-streaming, webrtc, latency]
---

## Key Idea

The key problem is that existing real-time video congestion controllers adapt too slowly to changing network conditions, which results in poor video quality and high latency. The paper thus introduces Vidaptive, a frame which decouples video encoding from transmission by using modern congestion control algorithms and injecting dummy packets to maintain continuous network feedback. This allows faster adaptation to bandwidth changes without modifying existing video codecs.

## Critique

The paper convincingly demonstrates that Vidaptive improves real-time video performance as it achieves 1.5x higher bitrate and reducing 95th-percentile frame latency by 57% compared to GCC. However, by continuously injecting dummy packets, it introduces additional bandwidth overhead, which could be problematic in heavily congested networks. Also, the evaluation primarily uses cellular network traces, so its effectiveness acorss other network environments remains uncertain.

## Connections

This paper connects to dcSim and R+ because they all investigate how additional network feedback can improve transmission decisions. It's especially similar to dcSim as dcSim uses simulation packets to probe network paths before sending actual data, while Vidaptive injects dummy packets to maintain continuous congestion feedback, thus also kind similar to simulation. R+ algorithm demonstrated that modern end-to-end congestion signals can be highly effective, which supports Vidaptive's approach of improving existing congestion control rather than requiring specialized network hardware.