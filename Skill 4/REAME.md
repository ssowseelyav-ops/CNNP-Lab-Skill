# CNNP – Skill 4: Percentiles, Bandwidth-Delay Product (BDP) and Buffer Analysis

## 📌 Overview

This experiment focuses on establishing network performance baselines, introducing network impairments, and analyzing latency percentiles to identify misleading performance measurements.

It uses iPerf3, Wireshark, and ping to observe network traffic and measure round-trip time (RTT).

## 🎯 Aim

To establish network performance baselines, introduce network impairments, and analyze latency percentiles to identify misleading performance measurements.

## 🛠️ Tools Used

- macOS Terminal
- iPerf3
- Wireshark
- Ping utility
- CSV file for RTT measurements

## 🌐 Network Setup

Two computers connected to the same Wi-Fi network are required.

| Device | Role | Example IP |
|---|---|---|
| Computer 1 | Server + Wireshark | 192.168.1.10 |
| Computer 2 | Client | 192.168.1.20 |

Both computers must be connected to the same Wi-Fi network.

## ⚙️ Execution Steps

### Step 1: Establish Network Connection

On Computer 1, identify the IP address:

```bash
ipconfig getifaddr en0
```

If en0 does not return an address:

```bash
networksetup -listallhardwareports
```

Identify the Wi-Fi device and use its interface name with `ipconfig getifaddr`.

### Step 2: Start iPerf3 Server

On Computer 1:

```bash
iperf3 -s
```

Expected output:

```text
-------------------------------------
Server listening on 5201
-------------------------------------
```

Keep this terminal window open.

### Step 3: Start Wireshark Packet Capture

1. Open Wireshark.
2. Select the active Wi-Fi interface.
3. Double-click the interface to start capturing.
4. Keep Wireshark running.

Apply the following display filter:

```text
icmp or tcp.port == 5201 or udp.port == 5201
```

This displays ICMP and iPerf3 traffic.

### Step 4: Measure Baseline Network Latency

Before introducing network impairments, measure normal network latency.

On Computer 1:

```bash
ping -c 200 -i 0.2 192.168.1.20
```

Replace `192.168.1.20` with Computer 2's actual IP address.

This command sends 200 ping packets.

### Step 5: Save RTT Measurements

Execute:

```bash
ping -c 200 -i 0.2 192.168.1.20 | sed -n 's/.*time[=<]\([0-9.]*\) ms.*/\1/p' > baseline_rtt_ms.csv
```

The generated file:

`baseline_rtt_ms.csv`

contains individual RTT measurements in milliseconds.

### Step 6: Analyze Packets in Wireshark

Apply the display filter:

```text
icmp
```

Observe:

- ICMP Echo Request packets.
- ICMP Echo Reply packets.
- Time differences between requests and replies.

## 📊 Observation Parameters

| Parameter | Description |
|---|---|
| RTT | Round-trip time |
| Packet Count | Number of ping packets sent |
| Packet Loss | Percentage of packets lost |
| Latency | Network response time |
|
