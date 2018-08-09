# Global roadmap:  
- [x] доделать парсинг  
- [ ] документация
	- [ ] задокументировать каждую функцию - что делает, что принимает на ввод, что выводит 
	- [ ] задокументировать содерижимое функции. Какая логика внутри
- [x] сделать список проверок   
- [x] пихнуть все проверки в одну папку  
- [x] унифицировать вывод  
- [x] унифицировать принты
- [ ] запилить проверки из списка:
  - [ ] Firmware version    
  - [ ] Unused services  
  - [x] Priveleges  
  - [?] AAA model  
  - [x] SSH/telnet  
  - [x] Password types and security  
  - [x] DHCP snooping  
  - [ ] arp inspection  
  - [ ] source guard  
  - [ ] Port-security 
  - [ ] VLAN settings  
  - [ ] Проверки с IPv6 L2
    - [ ] IPv6 packet fragmentation  
    - [ ] IPv6 snooping  
    - [ ] IPv6 source guard 
    - [ ] RA guard 
  - [x] VTP  
  - [x] DTP  
  - [x] Storm-control  
  - [x] STP  
  - [x] CDP  
- [ ] Проверки без `vlanmap`
	- [ ] global options
- [ ] Проверки c `vlanmap` 
	- [ ] ?
- [x] Вывод результата
	- [x] Результат проверок оценивается по шкале [0,1,2]
	- [x] Цветной вывод результата (good, warning, bad) 
- [ ] Обернуть в установщик (setup.py)  
- [ ] Опции, зависимые от версии прошивки
- [ ] Система оценки результата   
- [ ] Парсинг описания вланов по словарю с попыткой автоматом назначить критичность 
- [ ] Check if unused services are disabled  
  *Необходимо проверить, что из этого выкл. по умолчанию в новых версиях и тогда просто выводить ворнинг о том, что возможно используется. Или самим чекать версию и вывадить правильные алерты*
  - [x] Smart install
  - [x] Finger service
  - [x] Bootstrap Protocol
  - [ ] Maintenance Operation Protocol (MOP)
  - [ ] `no service config` (stop get config from network during startup)
  - [ ] Link Layer Discovery Protocol
- [x] Html отчеты

# Future tasks
- [ ] Проверка прошивки/устройства в ExploitDB API  
- [ ] Баннер  
- [ ] Брут паролей   
- Добавить опциональный ключ для проверки выключенных интерфейсов  
- Проверка настроек TACACS  
  - `enable secret`
  - Command Accounting 
- Проверка настроек RADIUS
- NTP + NTP Authentication
- Проверка настроек SNMP + легкий брут сообщества
- ICMP Packet Filtering (Permit ICMP Echo (ping) from only trusted management stations)
- ARP Proxy - потенциально опасно (варнинг)
- [ ] syslog  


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

Вывод проверки в консоль: 
```
['check_name','status']
```
Вывод проверки в html: 
```
['check_name','status','best practice']
```

Цвета результов проверок

`0` - bad (red)  
`1` - warning (yellow)  
`2` - good (green)  
