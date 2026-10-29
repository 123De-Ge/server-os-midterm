# AI Usage and Critique

Group -Twizz 
| Members | ID |
|---|---|
| Saw James Htun Hla Baw | 6705142031 |
| Zaw Ye Yint Htoo | 6705142041 |
| Khin Sandar Htun | 6705142033 | 
| Arnt Htoo Lwin | 6705142035 | 
| Rissit Biswas | 6705142002 |

## Part 3a: Declaration (required)
| AI tool | What we used it for |
| --- | --- |
| ChatGPT (GPT-5.6 Sol) | Paste initial system state, checker output, and BIND/DHCP config files to analyze missing zone files and DHCP option discrepancies. |
| Claude (5.5 Sonnet) | Submitted system log traces and netstat/iptables context to analyze why BIND DNS requests timed out despite the service running. |
| Gemini (3.6 Flash) | Cross-referenced zone files (`db.novapeak.lab` vs `db.novapeak.lab.rev`) and checked BIND status log messages regarding SOA serials and root hints. |

(If you used no AI, write "None" and say how you worked instead.)

## Part 3b: Confirm you diagnosed first
We completed our own diagnosis (INCIDENT_LOG.md) before the comparison below.
Briefly, the faults WE found on our own:
1. **DNS zone file path wrong.** `named.conf.local` pointed the novapeak.lab zone at `/etc/bind/db.MISSING`, which does not exist. Found with `named-checkconf -z` and `ls -l /etc/bind`; fixed by pointing it at `/etc/bind/db.novapeak.lab`.
2. **Firewall dropping DNS.** `dig` timed out even though named was running and listening on 192.168.19.10:53 (`ss -lntup`). `iptables -S` showed `-A INPUT -p udp --dport 53 -j DROP`; removed it with `iptables -D`.
3. **Wrong A record for api.** `db.novapeak.lab` had `api IN A 192.168.19.1`, but the reverse zone and the checker expect 192.168.19.40. Corrected it and bumped the SOA serial to 2024010102.
4. **DHCP handing out the wrong DNS server.** `dhcpd.conf` had `option domain-name-servers 8.8.8.8;` instead of the company DNS 192.168.19.10. Corrected it; checker went from 11/25 to 25/25.

## Part 3c: Putting the AIs to the test
We gave the following to the AI tools: The initial checker output (11/25 score with C1, C2, C3, C9, C11 failing), output of `ip -br addr` and `ip route`, status outputs of `systemctl status bind9` and `isc-dhcp-server`, and the content of `/etc/bind/named.conf.local`, `/etc/bind/db.novapeak.lab`, `/etc/bind/db.novapeak.lab.rev`, and `/etc/dhcp/dhcpd.conf`, WITHOUT providing our own diagnosis or fixes.

| Fault (in our words) | We found it? | AI #1 (ChatGPT) | AI #2 (Claude) | AI #3 (Gemini) | Was each AI actually right? |
| --- | --- | --- | --- | --- | --- |
| Zone file path `db.MISSING` in named.conf.local | Yes (Arnt) | Correctly identified that `named.conf.local` referenced `db.MISSING` instead of `db.novapeak.lab`. | Correctly identified the `db.MISSING` file reference error from the configuration text. | Correctly flagged `db.MISSING` as non-existent based on BIND file conventions. | Yes, all 3 AIs correctly identified this syntax/config issue. |
| iptables rule dropping UDP 53 | Yes (Arnt) | Missed. Suggested checking `listen-on` and `allow-query` in `named.conf.options`. | Partially right. Suggested checking firewall/ufw/iptables rules due to `dig` timeouts, but couldn't verify the exact rule without output of `iptables -S`. | Missed. Blamed `systemd-resolved` port conflicts or binding to localhost only. | Claude guessed firewall correctly as a possibility; ChatGPT and Gemini focused on BIND config. None could prove it without live state execution. |
| api A record 192.168.19.1 instead of .40 | Yes (Arnt) | Correctly noticed the discrepancy between `api IN A 192.168.19.1` and reverse PTR record `40 IN PTR api.novapeak.lab.`. | Correctly pointed out that `db.novapeak.lab` had `192.168.19.1` while reverse zone had `.40`. | Missed initially; focused primarily on SOA serial formatting and syntax checks. | ChatGPT and Claude were correct; Gemini overlooked the cross-zone record mismatch. |
| DHCP advertising 8.8.8.8 instead of 192.168.19.10 | Yes (Arnt) | Correctly identified `option domain-name-servers 8.8.8.8;` in `dhcpd.conf` as incorrect. | Correctly identified `8.8.8.8` in `dhcpd.conf` as the cause of C9/C11 failure. | Correctly identified `8.8.8.8` in `dhcpd.conf` needs to be changed to `192.168.19.10`. | Yes, all 3 AIs correctly spotted this integration mistake. |
| Extra false "faults" claimed by AIs | n/a | Claimed `listen-on` was misconfigured in BIND options. | Claimed `INTERFACESv4` in `/etc/default/isc-dhcp-server` might be missing or set incorrectly. | Blamed BIND log line `network unreachable resolving './NS'` as a core DNS service failure. | No. All claims were incorrect: `named.conf.options` had `listen-on { any; }`, DHCP interface was already `lan0`, and root hint failure was due to no external internet/`recursion no`. |

For each AI suggestion that was WRONG or misleading, describe it and how you verified it was wrong:
1. **ChatGPT & Gemini blaming BIND `listen-on` / `allow-query` / port binding:** ChatGPT suggested that BIND wasn't configured to listen on interface `lan0` (`192.168.19.10`). We verified this was wrong by inspecting `/etc/bind/named.conf.options` (which contained `listen-on { any; };` and `allow-query { any; };`) and running `ss -lntup | grep ':53'`, which confirmed `named` (PID 2451) was actively listening on `192.168.19.10:53`.
2. **Gemini treating root-hint priming errors as a BIND service breakdown:** Gemini pointed to `network unreachable resolving './NS/IN'` and `resolver priming query complete: failure` in `systemctl status bind9` as evidence that BIND failed to start or function. We verified this was wrong because `recursion no;` was configured in an isolated offline lab environment, making root hint queries expected to fail without affecting local authoritative queries.
3. **Claude suggesting `/etc/default/isc-dhcp-server` interface misconfiguration:** Claude suggested the DHCP server wasn't binding to `lan0`. We verified this was wrong by checking `cat /etc/default/isc-dhcp-server` (which showed `INTERFACESv4="lan0"`) and verifying in `systemctl status isc-dhcp-server` that `dhcpd` was already issuing leases (`DHCPOFFER on 192.168.19.104`).

## Part 3d: Verdict
- **Where our human diagnosis beat the AIs:** Our primary advantage was direct access to the live running system. We ran live inspection commands (`named-checkconf -z`, `ss -lntup`, `iptables -S`, `nft list ruleset`) and confirmed root causes interactively. The firewall rule (`-A INPUT -p udp --dport 53 -j DROP`) was completely invisible in standard config files; AI models could only speculate on firewall issues, while we proved and resolved it using `iptables -S` and `iptables -D`.
- **Where an AI genuinely helped:** The AI tools were effective at fast static analysis of configuration files—specifically cross-referencing `dhcpd.conf` options against checker output requirements, spotting typos like `db.MISSING`, and identifying the record mismatch for `api.novapeak.lab` between forward and reverse zone files without requiring manual file scanning.
- **What we learned about trusting AI to diagnose a live system it cannot see:** AIs operate purely on static text inputs and pattern matching; they cannot inspect runtime kernel state, active network filters, or socket bindings unless explicitly provided. AI recommendations should be treated as hypothetical possibilities rather than ground truth, and every suggestion must be validated on the live environment using diagnostic commands before applying changes.
