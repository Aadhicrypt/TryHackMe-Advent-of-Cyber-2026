# Day 15 — Who Turned Out the Lights?

> **Note:** Room-specific clues, answers, flags, and captured credentials are intentionally not published in this repository in accordance with TryHackMe policy.

## Story

Wareville is dark, but McSkidy's SOC recorded the network traffic from the final minutes before the blackout. Those recordings may reveal how the GET Bandits communicated and where they operated from.

This room introduces packet captures and Wireshark: tools defenders use to investigate network evidence.

## Core concepts

- A **packet** is a small unit of data sent across a network.
- A **packet capture (PCAP)** records packets observed during a period of time.
- Every packet includes a source, destination, protocol, and related details.
- A **protocol** is a shared set of rules for communication, such as DNS, TCP, or HTTP.

## Reading a capture in Wireshark

Wireshark presents a capture in three useful areas:

| Area | Purpose |
| --- | --- |
| Packet list | Shows one row for each packet. |
| Packet details | Breaks down the selected packet by protocol layer. |
| Packet bytes | Shows the raw bytes of the packet. |

Start with a clear question, then use display filters to reduce noise. A filter changes what is displayed; it does not change the original capture file.

## Analyst habits

- Check the time window and source/destination addresses.
- Identify the protocol before drawing conclusions.
- Follow a conversation only when it is relevant to the case.
- Compare suspicious traffic with expected destinations and normal activity.
- Treat captured content as sensitive evidence and handle it according to policy.

## Try it yourself: Packet checklist

In an authorised training capture, select one packet and record:

1. Its timestamp.
2. Its source and destination.
3. Its protocol.
4. Whether the destination is expected for that device.
5. One follow-up question an analyst should investigate.

## Key takeaways

- PCAP files are raw network evidence, similar to CCTV for network traffic.
- Wireshark helps analysts filter, inspect, and connect packet-level events.
- Context determines whether a connection is expected or suspicious.
- Never inspect or share captured credentials or private data outside an authorised investigation.

## References

- [TryHackMe — Who Turned Out the Lights?](https://tryhackme.com/room/networktrafficanalysis-aoc2026-f9nsphgbrg)
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
