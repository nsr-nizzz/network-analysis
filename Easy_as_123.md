# Malware Traffic Analysis - Easy as 123 Writeup

This is my write-up for the **Easy as 123** traffic analysis exercise from Malware-Traffic-Analysis.net. Here is how I investigated the PCAP file using Wireshark to locate the infected host and identify the victim's details.

Link:
https://malware-traffic-analysis.net/2026/02/28/index.html

---

## Environment Details
* **LAN Segment:** 10.2.28.0/24
* **Domain:** easyas123.tech
* **AD Environment Name:** EASYAS123
* **Domain Controller:** 10.2.28.2 (EASYAS123-DC)
* **Gateway:** 10.2.28.1

---

## Background & Incident Alert
Security alerts in the SIEM flagged several signature hits for **NetSupport Manager RAT** originating from external IP `45.131.214.85` over TCP port 443. The suspicious activity started on 2026-02-28 at 19:55 UTC.

---

## Incident Report Questions & Answers

### 1. What is the IP address of the infected Windows client?
* **Answer:** `10.2.28.88`
* **How I found it:** I filtered the traffic targeting the alert IP using `(http.request or tls.handshake.type eq 1) and ip.addr eq 45.131.214.85`. Pivoting on the connections showed internal IP `10.2.28.88` sending continuous HTTP POST requests to the malicious IP on port 443.
<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/12db9baa-cfc4-4d46-b05c-5c52a724c176" />

### 2. What is the host name and MAC address of the infected client?
* **Host Name:** `DESKTOP-TEYQ2NR`
* **MAC Address:** `00:19:d1:b2:4d:ad`
* **How I found it:** I applied the display filter `nbns` (NetBIOS Name Service). The packet list showed NetBIOS registration traffic from `10.2.28.88` broadcasting the hostname `DESKTOP-TEYQ2NR`. Inspecting the Ethernet II header frame details revealed the Source MAC address as `00:19:d1:b2:4d:ad`.
<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/df2d2477-4b13-45fe-ab01-1ebbf8322240" />

### 3. What is the user account name and full name of the infected user?
* **User Account Name:** `brolf`
* **Full Name:** `Becka Rolf`
* **How I found it:**
  1. I used the display filter `kerberos.CNameString` to inspect Active Directory authentication. Adding `CNameString` as a column displayed the username `brolf` associated with IP `10.2.28.88`.
     <img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/dceb41de-3cc8-4099-8480-890479e3002f" />

  2. To get the full name, I used the **Find Packet** function (`Ctrl + F`), set it to search for the case-sensitive string **"Rolf"** in Packet Details. This brought up SAMR (Security Account Manager Remote) query responses, where the packet details explicitly showed `Full Name: Becka Rolf`.
     <img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/9edab444-cf52-4778-be25-ec88fef58ea6" />


---

## Conclusion & Mitigation
The host `10.2.28.88` (`DESKTOP-TEYQ2NR`) used by **Becka Rolf** (`brolf`) was infected with NetSupport Manager RAT, establishing active Command & Control (C2) communications with `45.131.214.85:443`.

**Recommended Actions:**
* Immediately isolate host `10.2.28.88` from the network.
* Block the C2 IP address `45.131.214.85` on the perimeter firewall.
* Revoke Active Directory session tokens for user `brolf` and perform credential resets.
