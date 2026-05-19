# Week-1-SOC-Network-Traffic-Analysis-Report
🛡️ WEEK 1 SOC ANALYST NETWORK TRAFFIC REPORT

⸻

🎯 1. Objective

The objective of this lab is to understand and analyze fundamental network traffic using a SOC analyst approach. The focus was on identifying and interpreting common network protocols including ICMP, DNS, TCP, HTTP, and HTTPS.

⸻

🧰 2. Tools Used
	•	Wireshark
	•	Kali Linux
	•	Firefox Browser
	•	Command Line Tools (ping, nslookup, dig)
	•	VMware Workstation Player

⸻

🌐 3. Scope of Analysis

This report covers analysis of:
	•	ICMP (Network reachability testing)
	•	DNS (Domain name resolution)
	•	TCP (Connection establishment and termination)
	•	HTTP (Unencrypted web traffic)
	•	HTTPS/TLS (Encrypted web traffic)

⸻

📡 4. Key Observations

🔹 ICMP Traffic
	•	Echo requests and replies observed
	•	Used for testing network connectivity (ping)
	•	Confirmed reachability of external hosts

⸻

🔹 DNS Traffic
	•	Domain names resolved to IP addresses
	•	Observed query and response packets
	•	Multiple DNS lookups were captured during browsing activity

⸻

🔹 TCP Traffic
	•	Observed 3-way handshake:
	•	SYN
	•	SYN-ACK
	•	ACK
	•	Confirmed reliable connection establishment
	•	FIN/ACK observed during session termination

⸻

🔹 HTTP Traffic
	•	Readable traffic observed
	•	Exposed headers such as:
	•	Host
	•	User-Agent
	•	Accept-Language
	•	Confirmed lack of encryption

⸻

🔹 HTTPS / TLS Traffic
	•	Encrypted application data observed
	•	TLS handshake packets visible
	•	No readable content inside encrypted sessions

⸻

🧠 5. SOC Analyst Interpretation

From a SOC perspective, normal network behavior includes:
	•	DNS resolving domains before connections
	•	TCP handshake before data transfer
	•	Encrypted HTTPS sessions for secure communication
	•	ICMP used for basic connectivity checks

🚨 Potentially Suspicious Indicators (Theoretical Awareness)
	•	Excessive DNS requests in short time
	•	Repeated SYN packets without ACK
	•	Unusual external domains
	•	High volume encrypted traffic to unknown IPs

⸻

📸 6. Evidence (Screenshots)

Include screenshots of:
	•	ICMP ping results
	•	DNS queries and responses
	•	TCP handshake (SYN, SYN-ACK, ACK)
	•	HTTP GET request (readable data)
	•	HTTPS TLS encrypted traffic
	•	Wireshark full capture view

⸻

📊 7. Conclusion

Week 1 provided foundational understanding of network traffic behavior from a SOC analyst perspective. The analysis demonstrated how different protocols work together to establish, maintain, and secure communication between systems. This knowledge is essential for detecting abnormal or malicious network activity in real-world SOC environments.
