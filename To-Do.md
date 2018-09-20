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
  - [x] Firmware version    
  - [x] Unused services  
  - [x] Priveleges  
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
  - [x] Maintenance Operation Protocol (MOP)
  - [x] `no service config` (stop get config from network during startup)
  - [x] Link Layer Discovery Protocol
- [x] Html отчеты

# Future tasks
- [ ] Вывод в html отчете команды для исправления настройки (выделение + copy)  
- [ ] Проверка прошивки/устройства в ExploitDB API  
- [ ] Баннер
- [ ] Фильтр результатов в html  
- [ ] Брут паролей   
- [ ] Проверка настроек TACACS  
  - `enable secret`
  - Command Accounting 
- [ ] Проверка настроек RADIUS
- [ ] NTP + NTP Authentication
- [ ] Проверка настроек SNMP + легкий брут сообщества
- [ ] ICMP Packet Filtering (Permit ICMP Echo (ping) from only trusted management stations)
- [x] ARP Proxy - потенциально опасно (варнинг)
- [ ] syslog  
- [ ] ipv6 bad policies
- [ ] автоматически заменять настройки на безопасные
- [ ] визуальный граф связей вланов
- [ ] получение списка конфигов по ip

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
