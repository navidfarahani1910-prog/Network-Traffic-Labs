\# DNS CNAME and A Record Analysis



\## 1. Objective



Analyze DNS CNAME resolution and identify the IPv4 addresses associated with the canonical hostname using Wireshark and PowerShell.



\## 2. Tools Used



\- Wireshark

\- Windows PowerShell

\- nslookup



\## 3. DNS CNAME Lookup



\*\*Command:\*\*



`nslookup -type=CNAME www.python.org.`



\*\*Observed result:\*\*



\- Queried domain: `www.python.org`

\- Record type: CNAME (5)

\- Canonical name: `dualstack.python.map.fastly.net`

\- Observed CNAME TTL: 604739 seconds



The result shows that `www.python.org` is an alias pointing to another hostname.



\## 4. IPv4 Address Resolution



\*\*Command:\*\*



`nslookup -type=A dualstack.python.map.fastly.net.`



\*\*Observed IPv4 addresses:\*\*



1\. `151.101.0.223`

2\. `151.101.64.223`

3\. `151.101.128.223`

4\. `151.101.192.223`



All four records were identified as type A (1).



\## 5. Wireshark Analysis



The following display filters were used:



\*\*CNAME filter:\*\*



`dns.qry.name == "www.python.org" \&\& dns.qry.type == 5`



\*\*A record filter:\*\*



`dns.qry.name == "dualstack.python.map.fastly.net" \&\& dns.qry.type == 1`



Wireshark captured DNS queries and responses.



The CNAME response identified `dualstack.python.map.fastly.net` as the canonical hostname.



The A record response contained four answer records (`Answer RRs: 4`).



The four IPv4 addresses matched the results obtained using nslookup.



\## 6. DNS Resolution Chain



`www.python.org`



→ CNAME → `dualstack.python.map.fastly.net`



→ A Records → Four IPv4 addresses



\## 7. Key Findings



\- CNAME records map aliases to canonical hostnames.

\- A records map hostnames to IPv4 addresses.

\- A hostname may resolve to multiple IPv4 addresses.

\- DNS TTL specifies how long a DNS record may be cached.

\- DNS resolution does not guarantee successful TCP or HTTPS connectivity.

\- The results of Wireshark and nslookup were consistent.



\## 8. Conclusion



This lab demonstrated how DNS CNAME records and A records work together during name resolution.



By analyzing real DNS traffic in Wireshark and comparing the results with PowerShell, I gained practical experience identifying DNS record types, canonical names, TTL values, and IPv4 addresses.



The observed records represent a point-in-time DNS response and may change.



\*\*This was an educational network analysis exercise, not a vulnerability assessment.\*\*

