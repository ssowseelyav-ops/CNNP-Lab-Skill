# CNNP – Skill 3: Queueing Curve, Little's Law and Buffer Analysis

## 📌 Overview
This experiment studies network queueing behavior, identifies the queueing threshold (knee point), examines buffer behavior under different traffic loads, and experimentally validates Little's Law.

## 🎯 Aim
To analyze network congestion, queueing delay, buffer utilization, packet loss, and the relationship between arrival rate, waiting time, and average queue length.

## 🛠️ Tools Used
- Ubuntu Linux
- Wireshark
- iPerf3
- Linux Traffic Control (tc)
- Terminal

## ⚙️ Experiment Setup
A sender and receiver are connected through a Linux router.

| Device | IP Address |
|---|---|
| Sender | 192.168.10.2 |
| Router (Sender Side) | 192.168.10.1 |
| Router (Receiver Side) | 192.168.20.1 |
| Receiver | 192.168.20.2 |

The router bandwidth is limited to 5 Mbps to create a network bottleneck.

## 🚀 Execution

### 1. Install Required Tools

```bash
sudo apt update
sudo apt install iperf3 iproute2 wireshark
```

Check installations:

```bash
iperf3 --version
tc -V
```

### 2. Configure Network Routing

Enable IP forwarding:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Add routes on sender and receiver:

```bash
sudo ip route add 192.168.20.0/24 via 192.168.10.1
sudo ip route add 192.168.10.0/24 via 192.168.20.1
```

### 3. Configure Network Bottleneck

Limit router bandwidth to 5 Mbps:

```bash
sudo tc qdisc replace dev eth1 root tbf rate 5mbit burst 32kb limit 64kb
```

Check queue statistics:

```bash
sudo tc -s qdisc show dev eth1
```

### 4. Start iPerf3 Server

On the receiver:

```bash
iperf3 -s
```

### 5. Generate Network Traffic

On the sender, execute tests at different bandwidths:

```bash
iperf3 -c 192.168.20.2 -u -b 1M -l 1200 -t 30 -i 1
iperf3 -c 192.168.20.2 -u -b 2M -l 1200 -t 30 -i 1
iperf3 -c 192.168.20.2 -u -b 4M -l 1200 -t 30 -i 1
iperf3 -c 192.168.20.2 -u -b 5M -l 1200 -t 30 -i 1
iperf3 -c 192.168.20.2 -u -b 7M -l 1200 -t 30 -i 1
iperf3 -c 192.168.20.2 -u -b 10M -l 1200 -t 30 -i 1
```

### 6. Packet Capture Using Wireshark

- Open Wireshark.
- Select the router's outgoing interface (eth1).
- Start packet capture.
- Execute the iPerf3 traffic tests.
- Stop the capture after completion.
- Save the file as:

`Queueing_Little_Law_Buffer_Analysis.pcapng`

### 7. Queueing Curve Analysis

Use Wireshark I/O Graphs to analyze traffic patterns.

Identify the knee point by plotting:

- X-axis: Offered Traffic (Mbps)
- Y-axis: Average Queueing Delay (ms)

The knee point represents the approximate traffic level at which queueing delay begins increasing sharply.

### 8. Buffer Analysis

Compare different buffer
