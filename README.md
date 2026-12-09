
# Home Network Analysis Lab

## Objective

I wanted to build a portable cybersecurity lab that would allow me to gain more hands-on experience with Linux, networking, and cybersecurity tools.

For this project, I used Kali Linux to assess my own home network, discover active hosts, identify services, capture and analyze network traffic, research potential vulnerabilities, and verify the integrity of my saved files.

This project also gave me the opportunity to apply some of the knowledge I gained through my Navy IT training, Cisco networking courses, and CompTIA Security+ studies.

## Disclaimer

For privacy and security reasons, I have removed sensitive information about my home network. Some terminal screenshots have been reconstructed using the original commands with sensitive network information replaced by placeholders.

All testing was performed on my own network for educational purposes.

### Skills Learned

- Creating and configuring a persistent Kali Linux Live USB.
- Troubleshooting USB boot and Secure Boot issues.
- Understanding Linux partitions, filesystems, and persistent storage.
- Navigating Linux through the command line.
- Managing Linux packages and updates.
- Troubleshooting system clock discrepancies between Windows and Linux.
- Configuring Network Time Protocol (NTP) synchronization.
- Identifying network interfaces, subnets, and default gateways.
- Performing network discovery using Nmap.
- Understanding the difference between responding IP addresses and physical devices.
- Identifying open, closed, and filtered ports.
- Identifying network services through version detection.
- Capturing, saving, and analyzing network traffic.
- Understanding DNS queries and responses.
- Identifying the TCP three-way handshake.
- Understanding the security risks of unencrypted HTTP traffic.
- Researching potential vulnerabilities using SearchSploit.
- Generating and verifying SHA-256 file hashes.
- Documenting security findings and recommended improvements.
- Independently troubleshooting technical issues.

### Tools Used

| Tool | Purpose |
| --- | --- |
| Kali Linux | Operating system used for the cybersecurity lab. |
| Rufus | Creating the bootable Kali Linux USB. |
| Nmap | Discovering hosts, scanning ports, and identifying services. |
| tcpdump | Capturing and analyzing network traffic. |
| nslookup | Generating DNS requests. |
| curl | Generating web requests for traffic analysis. |
| SearchSploit | Researching known vulnerabilities. |
| sha256sum | Generating and verifying file hashes. |
| APT | Managing Linux packages and updates. |
| timedatectl | Checking system time and managing time synchronization. |
| Linux Networking Utilities | Reviewing network interfaces, routes, and neighboring devices. |

## Steps

### 1. Creating and Configuring a Persistent Kali Linux Live USB

I dive a bit deeper into this process and provide a step-by-step tutorial on how to replicate it in my [Kali-Linux-Persistent-Live-USB-Deployment](https://github.com/Isaiah-Withers/Kali-Linux-Persistent-Live-USB-Deployment) project/repository.

I started by creating a bootable Kali Linux USB using Rufus.

I chose to use the Live USB option with persistence because I wanted to avoid installing Kali on my computer's internal storage while still being able to save my files, settings, and progress between sessions.

This also allows me to use the same cybersecurity lab on other compatible computers.

During the setup process, I encountered some issues getting the USB to boot properly. This required me to troubleshoot my BIOS settings and investigate whether Secure Boot was preventing Kali from starting.

I also learned how persistence works in Kali Linux and how a dedicated persistence partition allows changes to be saved between sessions.

After working through the setup and boot issues, I was able to successfully reach the Kali Linux desktop.

<img width="346" height="253" alt="Cropped photo of Kali Linux running on the lab computer" src="https://github.com/user-attachments/assets/c60bd2f0-7cec-49a8-9d51-6a564c3f691c" />

*Figure 1. The Kali Linux desktop after successfully booting from the USB.*

I also experienced an issue where Kali froze after attempting to shut down through the desktop. While troubleshooting, I learned that I can still use the console to continue working when the graphical interface decides it wants a break from me.

### 2. Preparing the Lab Environment

Once Kali was running, I wanted to refresh the package lists and see what would change during a full system upgrade.

However, I ran into an issue where APT was rejecting repository information because the system clock was incorrect.

#### Troubleshooting the System Clock

After investigating the issue, I learned that Windows and Linux typically interpret the computer's hardware clock differently.

Windows normally treats the hardware clock as local time, while Linux normally treats it as Coordinated Universal Time (UTC).

Because I had been switching between Windows and Kali, this caused Kali's system time to be five hours behind.

APT was returning a `Not live until` error because the repository information appeared to be dated in the future.

I checked the system time and enabled network time synchronization using the following commands:

```bash
date -u
sudo timedatectl set-ntp true
timedatectl status
```

Once the system clock was synchronized, I was able to continue preparing the lab.

#### Updating Package Lists and Simulating an Upgrade

I refreshed the package lists and simulated a full system upgrade.

```bash
sudo apt update
sudo apt full-upgrade --simulate
```

The simulation returned the following results:

| Package Changes | Count |
| --- | ---: |
| Packages to be upgraded | 1,329 |
| Packages to be installed | 61 |
| Packages to be removed | 8 |
| Packages held back | 3 |

I decided not to perform the full upgrade during this session and instead checked that the tools I needed were available.

This part of the project taught me how Windows and Linux handle the hardware clock differently, how network time synchronization works, and how an incorrect system clock can interfere with package management.

I also learned the difference between refreshing package lists and actually upgrading installed software.

### 3. Network Discovery and Service Identification

Before scanning the network, I needed to identify my active network interface, local subnet, and default gateway.

I used the following commands:

```bash
ip -br addr
ip route
ip neigh show
```

| Command | Purpose |
| --- | --- |
| `ip -br addr` | Displays network interfaces and their assigned IP addresses in a shortened format. |
| `ip route` | Displays the routing table, including the default gateway. |
| `ip neigh show` | Displays known neighboring IP and MAC address information. |

After identifying the network, I used Nmap to discover responding hosts.

```bash
sudo nmap -sn XXX.XXX.XXX.XXX/24
```

The scan returned 16 responding IP addresses in approximately 10 seconds.

However, I noticed that some of the addresses shared the same MAC address. This taught me that the number of responding IP addresses does not necessarily represent the number of individual physical devices connected to a network.

I then performed a service detection scan against the default gateway and saved the results for later review.

```bash
sudo nmap -sV XXX.XXX.XXX.XXX -oN ~/cyberlab/scans/router.txt
```

The scan covered 1,000 TCP ports.

| Port State | Results |
| --- | ---: |
| Open | 4 |
| Closed | 994 |
| Filtered | 2 |
| Total | 1,000 |

I learned how to distinguish between the different port states reported by Nmap.

- **Open:** A service is accepting connections on the port.
- **Closed:** The port is reachable, but no service is accepting connections.
- **Filtered:** Nmap cannot determine whether the port is open because its probes or responses are being blocked.

I also learned that a service identified by Nmap is not always guaranteed to be accurate and may require further investigation.

<img width="1000" height="268" alt="Reconstructed Nmap and tcpdump commands with redacted network information" src="https://github.com/user-attachments/assets/f32266fe-48c3-4c62-8c28-eb403abb88b9" />

*Figure 2. Reconstructed terminal example showing network discovery, service detection, and packet capture commands. Sensitive network information has been redacted.*

### 4. Capturing and Analyzing DNS Traffic

After identifying hosts and services on the network, I wanted to see what the actual network traffic looked like.

I used tcpdump to capture four packets and save them to a PCAP file.

```bash
sudo tcpdump -i eth0 -nn -c 4 -w ~/cyberlab/captures/dns.pcap
```

| Argument | Purpose |
| --- | --- |
| `-i eth0` | Selects the Ethernet interface. |
| `-nn` | Prevents address and port name resolution. |
| `-c 4` | Stops the capture after four packets. |
| `-w` | Writes the captured packets to a file. |

While the capture was running, I generated a DNS request using nslookup.

```bash
nslookup google.com
```

I then opened the saved capture using tcpdump.

```bash
sudo tcpdump -nn -vv -r ~/cyberlab/captures/dns.pcap
```

The `-vv` argument provided more detailed output, while `-r` allowed me to read the previously saved capture file.

The capture contained four DNS packets:

- An A record query.
- An A record response.
- An AAAA record query.
- An AAAA record response.

No packets were reported as dropped by the kernel during the capture.

This helped me better understand how DNS requests and responses work, as well as the difference between A records for IPv4 addresses and AAAA records for IPv6 addresses.

It also gave me experience saving network traffic for later analysis instead of only viewing it as it occurs.

### 5. Identifying the TCP Three-Way Handshake

I used curl to generate web traffic and examined the resulting packets using tcpdump.

While reviewing the traffic, I was able to identify the three packets used to establish a TCP connection.

| Packet | Purpose |
| --- | --- |
| SYN | The client requests a connection. |
| SYN-ACK | The server acknowledges the request and responds. |
| ACK | The client acknowledges the response, establishing the connection. |

The process can be represented as follows:

```text
Client                         Server
   |                              |
   |------------ SYN ------------>|
   |                              |
   |<--------- SYN-ACK -----------|
   |                              |
   |------------ ACK ------------>|
   |                              |
   |     Connection Established   |
```

I had previously learned about the TCP three-way handshake during my networking training, but being able to identify it in an actual packet capture helped me better understand how it works outside of a textbook.

### 6. Comparing HTTP and HTTPS Traffic

While reviewing HTTP traffic, I noticed that parts of the response could be read directly from the packet capture, including information related to authentication.

Although I did not capture any passwords or attempt to bypass authentication, this helped me understand why sending sensitive information over unencrypted HTTP can be a security risk.

I also attempted to capture HTTPS traffic for comparison. However, I was unable to confirm that a TLS session had been established during the capture.

Rather than assuming the HTTPS connection was successful, I documented this as a limitation of my testing.

This helped me understand the importance of verifying my findings before drawing conclusions.

### 7. Researching Potential Vulnerabilities

After identifying services running on the network, I used SearchSploit to research potential vulnerabilities associated with the detected software.

Several of the results were associated with older versions of the software.

I also searched for vulnerabilities associated with the gateway model, but the search returned no matches.

This taught me two important things:

- Finding a vulnerability associated with a piece of software does not automatically mean the installed version is vulnerable.
- Finding no results does not automatically mean a device is secure.

Further research into software versions, firmware updates, and vendor security advisories would be needed before drawing a conclusion.

No exploits were executed during this project.

### 8. Organizing and Verifying Evidence

Throughout the project, I organized my scan results and packet captures into separate directories so that I could easily review them later.

My project directory was organized as follows:

```text
cyberlab/
├── scans/
│   ├── network.txt
│   └── router.txt
├── captures/
│   └── dns.pcap
└── reports/
    └── evidence_hashes.txt
```

I then generated SHA-256 hashes for the saved scan results and packet capture.

```bash
cd ~/cyberlab

sha256sum scans/*.txt captures/*.pcap > reports/evidence_hashes.txt
```

This generated a SHA-256 hash for each of the three evidence files and saved the results to a separate text file.

After saving the hashes, I used the following command to verify that the files still matched their recorded hashes.

```bash
sha256sum -c reports/evidence_hashes.txt
```

All three files passed the verification.

```text
scans/network.txt: OK
scans/router.txt: OK
captures/dns.pcap: OK
```

<img width="559" height="62" alt="Cropped terminal photo showing three successful SHA-256 checks" src="https://github.com/user-attachments/assets/25fcf2d0-6b28-4056-bc54-b28ee7c4649a" />

*Figure 3. Original terminal photo showing the SHA-256 verification command and three successful results.*

This gave me practical experience with file integrity verification and helped me understand how hashing can be used to detect changes to saved evidence during cybersecurity investigations.

## Security Findings and Recommendations

Based on what I observed during the project, I identified several areas that would benefit from further investigation.

| Finding | Recommendation |
| --- | --- |
| Risks of unencrypted HTTP traffic | Use HTTPS for management interfaces to protect sensitive information in transit. |
| Software version information | Review firmware updates and vendor security advisories. |
| Unverified network services | Determine whether the services are necessary. |
| Multiple IP addresses sharing MAC addresses | Review network topology and DHCP assignments. |

These are recommendations based on my observations.

## Project Results

| Activity | Result |
| --- | --- |
| Persistent Kali Linux USB | Successfully configured |
| USB Boot Troubleshooting | Resolved |
| System Clock Synchronization | Resolved using NTP |
| Package Upgrade Simulation | Successfully completed |
| Network Discovery | 16 responding IP addresses |
| TCP Ports Scanned | 1,000 |
| Open Ports | 4 |
| Closed Ports | 994 |
| Filtered Ports | 2 |
| DNS Packets Captured | 4 |
| TCP Three-Way Handshake | Successfully identified |
| Evidence Integrity Verification | 3 of 3 files passed |
| Confirmed Exploitable Vulnerabilities | None confirmed |

## Project Limitations

This project was intended to be a basic internal network security assessment and learning experience rather than a full penetration test.

I did not perform exploitation, password attacks, comprehensive UDP scanning, or external network testing.

Some findings would require additional testing before I could determine whether they represented actual vulnerabilities.

The original scan results and packet capture files have not been included in this repository because they contain private network information.

## Conclusion

This project gave me the opportunity to take some of the concepts I had previously studied and apply them to an actual network.

I became more comfortable working in Linux, using cybersecurity tools, reading packet captures, interpreting scan results, and verifying the integrity of saved files.

Some of the most valuable parts of the project were the issues I encountered along the way. Working through USB boot problems, resolving the system clock discrepancy, and investigating unexpected scan results helped me develop a better understanding of the tools rather than simply learning which commands to run.

I also gained a better understanding of the importance of documenting findings accurately and recognizing when more information is needed before reaching a conclusion.

I plan to continue using this portable Kali Linux environment for future cybersecurity projects and build on what I learned through more advanced network analysis, security monitoring, and threat detection labs.

---

**Author:** Isaiah Withers

[Return to My Cybersecurity Portfolio](https://github.com/Isaiah-Withers/Isaiah-Withers)


