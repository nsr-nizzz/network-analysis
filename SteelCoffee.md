# Malware Traffic Analysis - SteelCoffee Writeup

This is my write-up for the **SteelCoffee** traffic analysis exercise from Malware-Traffic-Analysis.net. Here is how I investigated the PCAP file using Wireshark to find the infected host and identify the malware.

Link:
https://malware-traffic-analysis.net/2020/04/24/index.html

---

## Environment Details
* **LAN Segment:** 10.0.0.0/24
* **Domain:** steelcoffee.net
* **Domain Controller:** 10.0.0.10 (SteelCoffee-DC)
* **Gateway:** 10.0.0.1

---

## Questions & Answers

### 1. Identify the two Windows clients and associated user account names.
By looking at the network traffic and authentication logs, I found three active clients in this network:
* **10.0.0.149** - DESKTOP-C10SKPY (User: alyssa.fitzgerald)
* **10.0.0.167** - DESKTOP-GRIONXA (User: elmer.obrien)
* *(Note: The host on 10.0.0.202 is just a regular Ubuntu Linux machine)*

**How I found it:**
1. I used the display filter `kerberos` in Wireshark to isolate Active Directory authentication traffic.
2. I added **CNameString** as a column to easily map the network IPs to their domain usernames.
3. For IP **10.0.0.149**, the Kerberos `AS-REQ` packet showed the `CNameString` value as `alyssa.fitzgerald` under the `req-body -> cname -> cname-string` details.
4. For IP **10.0.0.167**, the Kerberos `AS-REQ` packet showed the `CNameString` value as `elmer.obrien`.
<img width="960" height="504" alt="Screenshot 2026-07-20 191853" src="https://github.com/user-attachments/assets/9c53b060-8472-4763-8758-1ef31c852411" />


### 2. Which one of these two Windows clients was infected?
The infected Windows client is **10.0.0.167** (elmer.obrien).

**How I found it:**
Security alerts showed a malware warning: `ET MALWARE Windows executable sent when remote host claims to send an image M3`. 
<img width="2878" height="1318" alt="2020-04-24-traffic-analysis-exercise-alerts" src="https://github.com/user-attachments/assets/bc44a69f-90aa-4997-bdc3-85d25632527f" />


This alert was triggered by traffic coming from external IP **119.31.234.40** (port 80) straight to our victim **10.0.0.167** over TCP port **51132**.

### 3. What type of malware was that Windows client infected with?
The client was infected with **Qakbot (Qbot)** malware.

**How I investigated it:**
1. I opened Wireshark and used the display filter: `tcp.port eq 51132`
2. I right-clicked the packet and selected **Follow -> TCP Stream** (Stream 136).
<img width="960" height="504" alt="Screenshot 2026-07-20 192706" src="https://github.com/user-attachments/assets/b17c96e0-57a7-4627-8db5-564194f1d5e8" />

3. The stream showed a web request (`GET /spool/8888.png?`) to the host **alphapioneer.com**. 
<img width="642" height="511" alt="image" src="https://github.com/user-attachments/assets/b32dbac3-d27f-4104-bf4f-fd0d69548421" />

4. Even though the server response said `Content-Type: image/png`, the actual file payload started with **MZ** and the text `This program cannot be run in DOS mode.`. This proves it was a hidden Windows executable (.exe) file, not a real picture!
5. I went to **File -> Export Objects -> HTTP** and saved the 1,950 kB file from `alphapioneer.com`.
<img width="565" height="413" alt="image" src="https://github.com/user-attachments/assets/36746b4b-51a6-4676-bf95-8bba5c8e60b5" />

6. I checked the file signature and got this **SHA256 Hash**: `f6210da7865e00351c0e79464a1ba14a8ecc59dd79f650f2ff76f1697f6807b1`
<img width="960" height="504" alt="image" src="https://github.com/user-attachments/assets/b90bad2f-638f-4809-95a6-a0a911809636" />

7. Finally, I searched this hash on **Any.Run** sandbox, and it was officially flagged as **Qbot / Qakbot** and **Trojan**.

---

## Conclusion & Mitigation
The user `elmer.obrien` was tricked into downloading a fake image file that was actually a Qakbot Trojan. To secure the network, we must:
* Isolate the infected machine (10.0.0.167) immediately.
* Block the malicious domain `alphapioneer.com` and IP `119.31.234.40` on the firewall.
