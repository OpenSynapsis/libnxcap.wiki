## Abstract

This document summarizes the efficiency gains of NFCap's flow-based lookup compared to PCAP, emphasizing reduced computational overhead and improved scalability.

## Table of Contents

1. [Introduction](#introduction)
2. [PCAP vs. NFCap Lookup Complexity](#pcap-vs-nfcap-lookup-complexity)
3. [Efficiency Benefits of NFCap](#efficiency-benefits-of-nfcap)
4. [Conclusion](#conclusion)

## Introduction

Efficient flow lookup is essential for real-time network analysis or any analysis tool that works with flow-level format. This page compares the complexity of flow lookups in PCAP and NFCap and highlights the advantages of NFCap.
PCAP is a capture format that contains a raw capture of traffic in a link as they are seen. To facilitate flow analysis we propose NFCap, a capture file flow-oriented to improve network traffic analysis.

## PCAP vs. NFCap Lookup Complexity

- **PCAP**:
  - **Complexity**: $O(n)$, for $n$ the number of packets in the capture
  - Requires scanning all packets to identify flows, leading to high computational overhead, especially in large datasets.
  - Requires field retrieval on each packet to identify the flow to which it belongs to.

- **NFCap**:
  - **Complexity**: $O(m)$, for $m$ the number of flows in the capture
  - Organizes packets into flows, allowing quick retrieval of all packets within a flow. This reduces the need for on-the-fly flow identification.

> Note: Elephant flows efficiency (storage and lookup) -> See REX

## Efficiency Benefits of NFCap

1. **Reduced Computational Overhead**:
   - Pre-grouped flows minimize the processing required to identify packets belonging to a specific flow.

2. **Improved Scalability**:
   - Scales better with the number of flows (\(m\)) compared to the number of packets (\(n\)), making it suitable for high-traffic networks or large datasets.

3. **Storage Efficiency**:
   - Avoids repetition of header information, contributing to overall performance gains.

## Conclusion

NFCap's flow-based organization offers significant efficiency benefits over PCAP, particularly in terms of reduced computational overhead and improved scalability. This makes NFCap a superior choice for real-time network analysis and large-scale traffic monitoring.