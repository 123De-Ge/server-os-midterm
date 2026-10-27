# Incident Log

# Group- Twizz
# Members
| Name | Username | ID |
| --- | --- | --- |
| Saw James Htun Hla Baw | sjames-cpu | 6705142031 |
| Zaw Ye Yint Htoo | Zaw Ye Yint Htoo(johnfredifire-sys) | 6705142041 | 
| Khin Sandar htun | Khin Sandar(6705142033-ux) | 6705142033 |
| Arnt Htoo Lwin | Mr F(123-DeGe)| 6705142035 |
| Rissit Biswas | Rizzit-7 | 6705142002 | 

Company / domain: novapeak

---

## Fault 1: Incorrect DNS zone file path

- **Symptom (what we observed):**
Command:
  ```
named-checkconf -z
  ```
Result:
  ```
zone novapeak.lab/IN: loading from master file /etc/bind/db.MISSING failed: file not found
zone novapeak.lab/IN: not loaded due to errors.
_default/novapeak.lab/IN: file not found
zone 19.168.192.in-addr.arpa/IN: loaded serial 2024010101
zone localhost/IN: loaded serial 2
zone 127.in-addr.arpa/IN: loaded serial 1
zone 0.in-addr.arpa/IN: loaded serial 1
zone 255.in-addr.arpa/IN: loaded serial 1
  ```
BIND9 could not load the forward DNS zone because its configuration referenced a missing zone file.
- **Hypothesis (what we suspected and why):**
The forward zone in /etc/bind/named.conf.local is pointing to a file called db.MISSING that might not exist.
- **Proof (the command that confirmed the cause):**
  ```
root@ubuntu:~$ cat /etc/bind/named.conf.local
zone "novapeak.lab" {
        type master;
        file "/etc/bind/db.MISSING";
};

zone "19.168.192.in-addr.arpa" {
        type master;
        file "/etc/bind/db.novapeak.lab.rev";
};

root@ubuntu:~$ ls -l /etc/bind
total 56
-rw-r--r-- 1 root root 2928 Oct  9 16:07 bind.keys
-rw-r--r-- 1 root root  255 Aug 21  2025 db.0
-rw-r--r-- 1 root root  271 Aug 18  2025 db.127
-rw-r--r-- 1 root root  237 Aug 18  2025 db.255
-rw-r--r-- 1 root root  353 Aug 18  2025 db.empty
-rw-r--r-- 1 root root  270 Aug 18  2025 db.local
-rw-r--r-- 1 bind bind  212 Oct 27 16:54 db.novapeak.lab
-rw-r--r-- 1 bind bind  233 Oct 27 16:54 db.novapeak.lab.rev
-rw-r--r-- 1 root bind  458 Aug 21  2025 named.conf
-rw-r--r-- 1 root bind  498 Aug 18  2025 named.conf.default-zones
-rw-r--r-- 1 root bind  159 Oct 27 16:54 named.conf.local
-rw-r--r-- 1 root bind  102 Oct 27 16:54 named.conf.options
-rw-r----- 1 bind bind  100 Oct 27 16:54 rndc.key
-rw-r--r-- 1 root root 1317 Aug 18  2025 zones.rfc1918
  ```
There is no such file "db.MISSING" under "/etc/bind". In "/etc/bind/named.conf.local", it refrenced "db.MISSING" which does not exist while the intended file "db.novapeak.lab"
- **Fix (what we changed):**
Opened the configuration:
```
nano /etc/bind/named.conf.local
```
Change from:
```
file "/etc/bind/db.MISSING";
```
To:
```
file "/etc/bind/db.novapeak.lab";
```
- **Confirmation (output showing it now works):**
  ```
root@ubuntu:~$ named-checkconf -z
zone novapeak.lab/IN: loaded serial 2024010101
zone 19.168.192.in-addr.arpa/IN: loaded serial 2024010101
zone localhost/IN: loaded serial 2
zone 127.in-addr.arpa/IN: loaded serial 1
zone 0.in-addr.arpa/IN: loaded serial 1
zone 255.in-addr.arpa/IN: loaded serial 1
  ```
- **Found/proved by:** Arnt Htoo Lwin

  ---

## Fault 2: Firewall blocking DNS traffic

- **Symptom (what we observed):**
  ```
dig @192.168.19.10 ns1.novapeak.lab A +short
dig @192.168.19.10 www.novapeak.lab A +short
dig @192.168.19.10 mail.novapeak.lab A +short
dig @192.168.19.10 api.novapeak.lab A +short
dig @192.168.19.10 -x 192.168.19.10 +short
  ```
After writing above the output shows no servers could be reached and time out.
  ```
;; communications error to 192.168.19.10#53: timed out
;; communications error to 192.168.19.10#53: timed out
;; communications error to 192.168.19.10#53: timed out

; <<>> DiG 9.18.39-0ubuntu0.24.04.8-Ubuntu <<>> @192.168.19.10 ns1.novapeak.lab A +short
; (1 server found)
;; global options: +cmd
;; no servers could be reached
;; communications error to 192.168.19.10#53: timed out
;; communications error to 192.168.19.10#53: timed out
;; communications error to 192.168.19.10#53: timed out

; <<>> DiG 9.18.39-0ubuntu0.24.04.8-Ubuntu <<>> @192.168.19.10 www.novapeak.lab A +short
; (1 server found)
;; global options: +cmd
;; no servers could be reached
;; communications error to 192.168.19.10#53: timed out
;; communications error to 192.168.19.10#53: timed out
;; communications error to 192.168.19.10#53: timed out

; <<>> DiG 9.18.39-0ubuntu0.24.04.8-Ubuntu <<>> @192.168.19.10 mail.novapeak.lab A +short
; (1 server found)
;; global options: +cmd
;; no servers could be reached
;; communications error to 192.168.19.10#53: timed out
;; communications error to 192.168.19.10#53: timed out
;; communications error to 192.168.19.10#53: timed out

; <<>> DiG 9.18.39-0ubuntu0.24.04.8-Ubuntu <<>> @192.168.19.10 api.novapeak.lab A +short
; (1 server found)
;; global options: +cmd
;; no servers could be reached
;; communications error to 192.168.19.10#53: timed out
;; communications error to 192.168.19.10#53: timed out
;; communications error to 192.168.19.10#53: timed out

; <<>> DiG 9.18.39-0ubuntu0.24.04.8-Ubuntu <<>> @192.168.19.10 -x 192.168.19.10 +short
; (1 server found)
;; global options: +cmd
;; no servers could be reached
  ```
- **Hypothesis (what we suspected and why):**
The DNS service might be running, but a firewall rule could be blocking incoming DNS requests on UDP port 53. A service can be configured correctly and still be unreachable if network traffic is blocked.
- **Proof (the command that confirmed the cause):**
  ```
  iptables -S
  ```
Found one rule:
  ```
-A INPUT -p udp -m udp --dport 53 -j DROP
  ```
- **Fix (what we changed):**
Remove the blocking rule by running this command:
  ```
iptables -D INPUT -p udp -m udp --dport 53 -j DROP
  ```
- **Confirmation (output showing it now works):**
Commands:
  ```
dig @192.168.19.10 ns1.novapeak.lab A +short
dig @192.168.19.10 www.novapeak.lab A +short
dig @192.168.19.10 mail.novapeak.lab A +short
dig @192.168.19.10 api.novapeak.lab A +short
dig @192.168.19.10 -x 192.168.19.10 +short
  ```
Output:
  ```
192.168.19.10
192.168.19.20
192.168.19.30
192.168.19.40
ns1.novapeak.lab.
  ```
- **Found/proved by:** Arnt Htoo Lwin

---

## Fault 3: Incorrect A record for the API server

- **Symptom (what we observed):**
  ```
root@ubuntu:~$ cat /etc/bind/db.novapeak.lab
$TTL 3600
@ IN SOA ns1.novapeak.lab. admin.novapeak.lab. ( 2024010101 3600 1800 604800 3600 )
@ IN NS ns1.novapeak.lab.
ns1 IN A 192.168.19.10
www IN A 192.168.19.20
mail IN A 192.168.19.30
api IN A 192.168.19.1
root@ubuntu:~$ cat /etc/bind/db.novapeak.lab.rev
$TTL 3600
@ IN SOA ns1.novapeak.lab. admin.novapeak.lab. ( 2024010101 3600 1800 604800 3600 )
@ IN NS ns1.novapeak.lab.
10 IN PTR ns1.novapeak.lab.
20 IN PTR www.novapeak.lab.
30 IN PTR mail.novapeak.lab.
40 IN PTR api.novapeak.lab.
  ```
- **Hypothesis (what we suspected and why):**
In "/etc/bind/db.novapeak.lab", "api IN 192.168.19.1" but in "/etc/bind/db.novapeak.lab.rev", "40 IN PTR api.novapeak.lab.". This shows that those two are not matching. And also when I ran the checker command, "api expected 192.168.19.40" this line is indicating api should be 192.168.19.40.
- **Proof (the command that confirmed the cause):**
  ```
root@ubuntu:~$ dig @192.168.19.10 api.novapeak.lab A +short
192.168.19.1
root@ubuntu:~$ cat /etc/bind/db.novapeak.lab
$TTL 3600
@ IN SOA ns1.novapeak.lab. admin.novapeak.lab. ( 2024010101 3600 1800 604800 3600 )
@ IN NS ns1.novapeak.lab.
ns1 IN A 192.168.19.10
www IN A 192.168.19.20
mail IN A 192.168.19.30
api IN A 192.168.19.1
  ```
- **Fix (what we changed):**
Opened the configuration:
```
nano /etc/bind/db.novapeak.lab
```
Change from:
```
$TTL 3600
@ IN SOA ns1.novapeak.lab. admin.novapeak.lab. ( 2024010101 3600 1800 604800 3600 )
@ IN NS ns1.novapeak.lab.
ns1 IN A 192.168.19.10
www IN A 192.168.19.20
mail IN A 192.168.19.30
api IN A 192.168.19.1
```
To:
```
$TTL 3600
@ IN SOA ns1.novapeak.lab. admin.novapeak.lab. ( 2024010102 3600 1800 604800 3600 )
@ IN NS ns1.novapeak.lab.
ns1 IN A 192.168.19.10
www IN A 192.168.19.20
mail IN A 192.168.19.30
api IN A 192.168.19.40
```
We did not only change the line "api IN 192.168.19.40", we also increment serial from 2024010101 to 2024010102 because as we researched, we should increment serial everytime we make a change to the file.(But, we tried without changing serial, it is still worked, may be because of the environment)
- **Confirmation (output showing it now works):**
  ```
root@ubuntu:~$ dig @192.168.19.10 api.novapeak.lab A +short
192.168.19.1
root@ubuntu:~$ python3 /root/grading/check_lab.py --group lab01 --phase build
  [   2/2 ] C4   named-checkconf -z clean; named-checkzone clean
  [   2/2 ] C5   dhcpd -t clean; service running
  [   2/2 ] C1   named is authoritative for novapeak.lab and reachable from the client.
  [ 3.0/3 ] C2   all four A records correct
  [   2/2 ] C3   reverse lookup of 192.168.19.10 returns ns1.
  [   3/3 ] C6   client obtained a lease: 192.168.19.104
  [ 2.0/2 ] C7   pool+netmask correct
  [   2/2 ] C8   gateway advertised correctly
  .......
  ```
- **Found/proved by:** Arnt Htoo Lwin

---

## Fault 4: DHCP advertising the wrong DNS server

- **Symptom (what we observed):**
  ```
root@ubuntu:~$ python3 /root/grading/check_lab.py --group lab01 --phase build
  [   2/2 ] C4   named-checkconf -z clean; named-checkzone clean
  [   2/2 ] C5   dhcpd -t clean; service running
  [   2/2 ] C1   named is authoritative for novapeak.lab and reachable from the client.
  [ 3.0/3 ] C2   all four A records correct
  [   2/2 ] C3   reverse lookup of 192.168.19.10 returns ns1.
  [   3/3 ] C6   client obtained a lease: 192.168.19.104
  [ 2.0/2 ] C7   pool+netmask correct
  [   2/2 ] C8   gateway advertised correctly
  [   0/3 ] C9   DHCP advertises 8.8.8.8, expected the company DNS 192.168.19.10 -- this is the integration the whole project is about
  [   1/1 ] C10  company domain advertised
  [   0/3 ] C11  using the leased resolver 8.8.8.8, www did not resolve to 192.168.19.20 (got nothing). If the leased resolver is a public one, that is the integration bug.
  --------------------------------------------------
  ```
- **Hypothesis (what we suspected and why):**
  As we read from the checker, "option domain-name-servers 8.8.8.8;" is expected to be 192.168.19.10(Company's DNS).
- **Proof (the command that confirmed the cause):**
  ```
root@ubuntu:~$ cat /etc/dhcp/dhcpd.conf
option domain-name "novapeak.lab";
default-lease-time 3600;
max-lease-time 7200;

subnet 192.168.19.0 netmask 255.255.255.0 {
        range 192.168.19.104 192.168.19.144;
        option routers 192.168.19.1;
        option domain-name-servers 8.8.8.8;
}
  ```
- **Fix (what we changed):**
Opened the configuration:
```
nano /etc/dhcp/dhcpd.conf
```
Change from:
```
option domain-name "novapeak.lab";
default-lease-time 3600;
max-lease-time 7200;

subnet 192.168.19.0 netmask 255.255.255.0 {
        range 192.168.19.104 192.168.19.144;
        option routers 192.168.19.1;
        option domain-name-servers 8.8.8.8;
}
```
To:
```
option domain-name "novapeak.lab";
default-lease-time 3600;
max-lease-time 7200;

subnet 192.168.19.0 netmask 255.255.255.0 {
        range 192.168.19.104 192.168.19.144;
        option routers 192.168.19.1;
        option domain-name-servers 192.168.19.10;
}
```
- **Confirmation (output showing it now works):**
  ```
root@ubuntu:~$ python3 /root/grading/check_lab.py --group lab01 --phase build
  [   2/2 ] C4   named-checkconf -z clean; named-checkzone clean
  [   2/2 ] C5   dhcpd -t clean; service running
  [   2/2 ] C1   named is authoritative for novapeak.lab and reachable from the client.
  [ 3.0/3 ] C2   all four A records correct
  [   2/2 ] C3   reverse lookup of 192.168.19.10 returns ns1.
  [   3/3 ] C6   client obtained a lease: 192.168.19.104
  [ 2.0/2 ] C7   pool+netmask correct
  [   2/2 ] C8   gateway advertised correctly
  [   3/3 ] C9   DHCP advertises the company DNS (192.168.19.10)
  [   1/1 ] C10  company domain advertised
  [   3/3 ] C11  client resolves www via the leased resolver
  --------------------------------------------------
  TOTAL: 25.0 / 25
root@ubuntu:~$ grep -n "domain-name-servers" /etc/dhcp/dhcpd.conf
8:      option domain-name-servers 192.168.19.10;
  ```
- **Found/proved by:** Arnt Htoo Lwin

---
