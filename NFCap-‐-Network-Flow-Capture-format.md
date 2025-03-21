## Abstract

NFCap is a network flow capture format designed to efficiently group packets within flow entities, provide faster flow-lookup, and avoid repetition of header information across multiple packets. This document outlines the structure and records used in the NFCap format, including its applications in machine learning tasks.

## Table of Contents

1. [Introduction](#introduction)
2. [NFCap Format Overview](#nfcap-format-overview)
3. [Records](#records)
    - [Packet Record](#packet-record)
    - [Flow Record](#flow-record)
    - [Header Record](#header-record)
4. [Flow Lookup Mechanism](#flow-lookup-mechanism)
5. [Use Cases](#use-cases)
6. [Conclusion](#conclusion)
7. [References](#references)

## Introduction

NFCap aims to optimize network traffic analysis by organizing packets into flows and reducing redundant header information. This format is particularly useful for analysis tasks, especially machine learning applications.

## NFCap Format Overview

NFCap is structured to enhance the efficiency of flow-based network analysis. It consists of several key records that define the structure and content of captured network data.

## Records

### Packet Record

- **Description**: Contains a reduced set of feature for a network packet
- **Fields**:
  - `Inter-Arrival Time`: It defines the time spent since the last packet in the flow.
  - `Direction`: It indicates whether the packet is client to server or reverse in the flow.
  - `Payload Size`: Total size in bytes of the carried payload
  - `Flags`: Categorical field that can store additional information about the packet (e.g. TCP Flags). This field type and usage should be define at flow-level (i.e. in [Flow Record](#flow-record)).

### Flow Record

- **Description**: Defines a flow entity that groups related packets.
- **Fields**:
  - `Flow ID`: Unique identifier for the flow (e.g. suricata community_id).
  - `Flow Index`: Index of the flow in .nfcap file.
  - `Src_IP`: IP address of the flow's source.
  - `Dst_IP`: IP address of the flow's destination.
  - `Protocol`: Network protocol used (e.g., TCP, UDP).
  - `Src_Port`: Source port of the flow's TCP/UDP layer.
  - `Dst_Port`: Destination port of the flow's TCP/UDP layer.
  - `Packet_Flags_Type`: Define the flagging mechanism used in packets' `Flags` field.
  - `Start Time`: Timestamp of the first packet in the flow (relative to start date of capture?).
  - `Duration`: Total duration of the flow.

## Flow Lookup Mechanism

NFCap employs an efficient flow-lookup mechanism to quickly identify and retrieve packets associated with a specific flow. This is achieved through indexing and optimized data structures.

## Use Cases

- **Security Analysis**: Detect and investigate security incidents by examining flow-based data.
- **Machine Learning based Applications**: Use this data with models to detect anomalies of attack patterns
- **Network traffic Generation**: Use GenAI techniques to generate new instances of network flows.

## Conclusion

NFCap provides a structured and efficient format for capturing and analyzing network flows. Its design reduces redundancy and enhances lookup performance, making it suitable for various network analysis tasks.

## References

- [RFC 791](https://tools.ietf.org/html/rfc791) - Internet Protocol
- [RFC 793](https://tools.ietf.org/html/rfc793) - Transmission Control Protocol