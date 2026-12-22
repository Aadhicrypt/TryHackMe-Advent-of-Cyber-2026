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

## Useful Wireshark display filters

Use these only with a capture you are authorised to inspect. They narrow the packet list so that patterns are easier to see.

```text
http
dns
ip.addr == 192.0.2.10
http.request
http.request.method == "GET"
```

| Filter | What it shows |
| --- | --- |
| `http` | HTTP traffic recognised by Wireshark. |
| `dns` | DNS queries and replies. |
| `ip.addr == …` | Packets sent to or from one IP address. |
| `http.request` | HTTP requests rather than every HTTP packet. |
| `http.request.method == "GET"` | Requests using the `GET` method. |

These are **display filters**, not capture filters: they change the view, not the original PCAP. Replace the example address with an authorised address from your own lab.

## Following a conversation safely

Packets are individual pieces of a larger exchange. When relevant, right-click a packet and choose **Follow** → **HTTP Stream** (or the appropriate protocol stream) to view the reconstructed conversation. This can reveal how requests and replies relate to each other.

Treat stream contents as sensitive. Captures can contain personal data, session information, or credentials. Do not publish or reuse anything sensitive that appears in a training capture.

## A beginner packet-analysis workflow

1. Define the question: for example, “Which device contacted this destination before the outage?”
2. Check the capture time range and identify the devices involved.
3. Filter one protocol or address at a time.
4. Inspect the packet details pane: source, destination, ports, protocol fields, and timestamps.
5. Follow only the conversations that answer the question.
6. Correlate the result with DNS requests, related connections, and expected network behaviour.
7. Record the observed facts separately from your interpretation.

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
