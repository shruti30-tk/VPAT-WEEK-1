\# Vulnerability Scanning \& Risk Assessment



\### 1. Overview



This repository documents a vulnerability scanning exercise performed on a deliberately vulnerable system using industry-standard security assessment tools. The objective is to identify security weaknesses, assess risk levels, and understand real-world exposure.





\### 2. Methodology



1\. Planning – Defined target scope and IP address  

2\. Discovery – Identified open ports and services using Nmap and Nikto  

3\. Scanning – Performed vulnerability assessment using OpenVAS  

4\. Reporting – Analyzed findings and prioritized risks using CVSS





\### 3. Tools Used



\- Kali Linux

\- Metasploitable 3

\- OpenVAS (Greenbone)

\- Nmap

\- Nikto

\- VMware (NAT Network)





\### 4. Test Environment 



\- Target IP: 192.168.187.139

\- Network Type: NAT

\- Kernel: 6.17.10+kali-amd64





\### 5. Network Scanning



Nmap was used to identify active services and operating system details.

nmap -sS -sV -O -Pn 192.168.187.139



\### 6. Vulnerability Scanning (OpenVAS)



* Scan Type: Full and Fast
* Scanner: OpenVAS Default
* Web Interface: https://127.0.0.1:9392



Summary of Findings



* Total Results: 103
* Critical: 4
* High: 4
* Medium: 13



| Vulnerability           | Port | Severity | CVSS |

| ----------------------- | ---- | -------- | ---- |

| Drupal Coder RCE        | 80   | Critical | 10.0 |

| ProFTPD mod\_copy        | 21   | Critical | 10.0 |

| SSH Default Credentials | 22   | Critical | 9.8  |

| OS End of Life          | N/A  | Critical | 10.0 |



\### 7. Web Server Scan (Nikto)



nikto -h http://192.168.187.139



Key Findings



* Outdated Apache Server
* Directory Indexing Enabled
* Missing Security Headers



\### 8. Risk Assessment



A 3×3 risk matrix was used based on Impact and Likelihood.



* High Risk: Remote Code Execution, End-of-Life OS
* Medium Risk: Outdated Services, Directory Indexing
* Low Risk: Missing Security Headers



\### 9. Conclusion



The assessment identified multiple critical vulnerabilities with high CVSS scores. Immediate remediation such as system upgrades, patching, and service hardening is required to reduce overall risk.



\### 10. References



* NIST Security Assessment Guidelines
* OWASP Top 10
* NVD CVSS Calculator
* Greenbone OpenVAS Documentation
