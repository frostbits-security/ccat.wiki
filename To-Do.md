# Global roadmap:  
- [ ] Documentation
	- [ ] to document each function — what it does, what it takes to input, what it outputs
	- [ ] to document function contents — what is the logic inside
- [ ] To implement the following checks:
  - [?] AAA model  
  - [x] SSH/telnet  
  - [x] Password types and security  
  - [x] DHCP snooping  
  - [x] arp inspection  
  - [x] source guard  
  - [x] Port-security 
  - [x] VLAN settings  
  - [ ] Проверки с IPv6 L2  
      [ ! ] packet fragmentation  
    - [x] snooping  
    - [x] source guard
    - [x] destination guard 
    - [x] RA guard 
    - [x] DHCPv6 guard
  - [x] VTP  
  - [x] DTP  
  - [x] Storm-control  
  - [x] STP  
  - [x] CDP  
  - [ ] IPSEC  
    - [ ] ike версия   
- [x] Проверки без `vlanmap`
	- [x] global options
- [x] Проверки c `vlanmap`  
- [ ] Обернуть в установщик (setup.py)  
- [ ] Опции, зависимые от версии прошивки
- [ ] Система оценки результата   
- [ ] Парсинг описания вланов по словарю с попыткой автоматом назначить критичность 
- [ ] Check if unused services are disabled  
  *Необходимо проверить, что из этого выкл. по умолчанию в новых версиях и тогда просто выводить ворнинг о том, что возможно используется. Или самим чекать версию и вывадить правильные алерты*
  - [x] Link Layer Discovery Protocol

# Future tasks
- [ ] Add support of https://github.com/CiscoPSIRT/openVulnAPI
- [ ] Filmware/device check in ExploitDB API
- [ ] Output to html report commands to fix unused/dangerous options + copy button
- [ ] Results filter in html  
- [ ] User's password bruteforce   
- [ ] Check TACACS options  
  - `enable secret`
  - Command Accounting 
- [ ] Check RADIUS options
- [ ] NTP + NTP Authentication
- [ ] Check SNMP options + легкий брут сообщества (?)
- [ ] ICMP Packet Filtering (Permit ICMP Echo (ping) from only trusted management stations)
- [x] ARP Proxy - potentially dangerous (warning)
- [ ] Syslog  
- [ ] IPv6 bad policies
- [ ] Automatically replace dangerous options to safe ones
- [ ] Visual graph of vlan connections
- [ ] Getting configs list by IP
- [ ] Tool banner

Should we add that?  
  - Buffer Overflow: Detection and Correction of Redzone Corruption  
  - Memory Leak Detector

# Future tasks 2. Router's checks

- OSPF, EGRP
  - Routing Protocol Authentication and Verification with Message Digest 5
- HSRP
  - use MD5 authentication
- BGP security features
  - TTL-based Security Protections
  - BGP Peer Authentication with MD5 (not password 7)
  - maximum-prefix ? (warning)
- [Cisco openVulnAPI](https://github.com/CiscoPSIRT/openVulnAPI/tree/master/openVulnQuery)

## Result view

Output to console: 
```
['check_name','status']
```
Output to html: 
```
['check_name','status','best practice']
```

Checks result colors

`0` - bad (red)  
`1` - warning (yellow)  
`2` - good (green)  
`3` - neutral (white)  
