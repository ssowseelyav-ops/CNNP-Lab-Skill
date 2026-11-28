# CNNP – Skill 1: Ping Latency Test to Websites

## 📌 Overview
This experiment measures network reachability and Round-Trip Time (RTT) from a Linux terminal to different websites using the `ping` command. It compares network latency, packet loss, and response times across the selected websites.

## 🎯 Aim
To measure network reachability and round-trip time (RTT) to selected websites using the ping command and compare their latency and packet loss.

## 🛠️ Tools Used
- Linux Terminal
- `ping` command
- GitHub
- CSV for storing experimental data

## 🌐 Websites Tested
The following websites were tested:

1. telegram.com
2. snapchat.com
3. instagram.com
4. google.com

## ⚙️ Execution

The following commands were executed in the Linux terminal:

```bash
ping telegram.com
ping snapchat.com
ping instagram.com
ping google.com
```

Each command was stopped after receiving the required ping responses using `Ctrl + C`.

## 📊 Results Summary

| Website | IP Address | TTL | Packets Sent | Packets Received | Packet Loss |
|---|---|---:|---:|---:|---:|
| telegram.com | 151.101.210.62 | 55 | 6 | 6 | 0% |
| snapchat.com | 34.149.46.130 | 114 | 6 | 6 | 0% |
| instagram.com | 57.144.122.34 | 54 | 6 | 6 | 0% |
| google.com | 192.178.193.102 | 109 | 7 | 7 | 0% |

## 📈 Observations

- Instagram had the lowest average RTT of 6.243 ms.
- Telegram had an average RTT of 25.490 ms.
- Google had an average RTT of 31.927 ms.
- Snapchat had the highest average RTT of 39.535 ms.
- All four websites had 0% packet loss during the test.

## 📁 Project Structure

```text
Skill-1/
│
├── screenshots/
│   ├── telegram.png
│   ├── snapchat.png
│   ├── instagram.png
│   └── google.png
│
├── data/
│   └── ping_latency_data.csv
│
├── Skill-1_Ping_Latency_Test.docx
│
└── README.md
```

## 📂 Data

The `data/ping_latency_data.csv` file contains the experimental results, including:

- Website and IP address
- TTL values
- Packets sent and received
- Packet loss percentage
- Minimum, average and maximum RTT
- RTT standard deviation

## 📝 Conclusion

The experiment successfully measured network reachability and latency for four websites using the ping command. Instagram showed the lowest average response time, while Snapchat showed the highest average response time. All websites responded successfully without packet loss during the test.

This experiment demonstrates how the ping command can be used to analyse basic network connectivity and performance.
