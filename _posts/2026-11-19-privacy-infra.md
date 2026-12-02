---
layout: post
title: "Don't Get Caught, Keep Your Onions in a Vault"
date: 2026-11-19
paper_authors: "H. Ikram, R. Habib, M. Ali, Z. A. Uzmi"
paper_venue: "NINeS 2026"
paper_url: "https://2026.nines-conference.org/papers/p017-Ikram.pdf"
week: 9
tags: [tor, anonymity, privacy, trusted-execution-environments, security]
---

## Key Idea

The key problem is that Tor Hidden Service providers remain vulnerable to deanonymization attacks because they must stay online to continuously serve context, which exposes themselves to long-term monitoring. The paper's core contribution is VaulTor, an architecture that allows providers to offload their services to volunteer vault nodes running Trusted Execution Environments (TEEs). This reduces provider's required uptime while protecting hosted content from malicious vault operators, improving anonymity without significantly affecting performance.

## Critique

The paper convincingly demonstrates that VaulTor can improve Hidden Service anonymity while introducing minimal performance overhead, with only 5.7% increase in time to first byte in its evaluation. However, its security  heavily depends on the guarantees provided by TEEs, and paper excludes some side-channel attacks that could compromise sensitive information. Also, relying on volunteer vault operators can introduce concerns on availability, incentives, and reliability of independently managed infrastructure.

## Connections

This paper connects to OpenFLAME a lot as they both investigate different aspects of distributed network infrastructure. OpenFLAME enables organizations to independently host mapping services while maintaining control over their data, much like VaulTor's distributed system allowing anonymouse provides to delegate hosting to untrusted volunteers using TEEs. Perhaps OpenFLAME can be used to allow independently managed services to be hosted securely on third-party infrastructure.