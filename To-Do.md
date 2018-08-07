# Current tasks

- [x] доделать парсинг  
- [ ] документация
	- [ ] задокументировать каждую функцию - что делает, что принимает на ввод, что выводит 
	- [ ] задокументировать содерижимое функции. Какая логика внутри
- [x] сделать список проверок   
- [ ] пихнуть все проверки в одну папку  
- [ ] унифицировать вывод  
- [ ] унифицировать принты  
- [ ] дальше делать проверки  

## Result view

Вывод проверки в принт: 
```
['check_name',severity(int),'message','best practice']
```

Цвета результов проверок

`0` - bad (red)  
`1` - warning (yellow)  
`2` - good (green)  

# Global roadmap:  

- [ ] Проверки без `vlanmap`
	- [ ] global options
- [ ] Проверки c `vlanmap` 
	- [ ] ?
- [ ] Вывод результата
	- [ ] Результат проверок оценивается по шкале [1,2,3]
	- [ ] Цветной вывод результата (good, warning, bad) 
- [ ] Проверки с IPv6 L2
- [ ] Обернуть в установщик (setup.py)  
- [ ] Опции, зависимые от версии прошивки
- [ ] Система оценки результата   
- [ ] Парсинг описания вланов по словарю с попыткой автоматом назначить критичность 
- [ ] Check if unused services are disabled  
  *Необходимо проверить, что из этого выкл. по умолчанию в новых версиях и тогда просто выводить ворнинг о том, что возможно используется. Или самим чекать версию и вывадить правильные алерты*
  - [ ] Smart install
  - [ ] Finger service
  - [ ] Bootstrap Protocol
  - [ ] Maintenance Operation Protocol (MOP)
  - [ ] `no service config` (stop get config from network during startup)
  - [ ] Link Layer Discovery Protocol
- [ ] Html отчеты

# Future tasks
- [ ] Проверка прошивки/устройства в ExploitDB API  
- [ ] Баннер  
- [ ] Брут паролей   
- Проверка настроек TACACS  
  - `enable secret`
  - Command Accounting 
- Проверка настроек RADIUS
- NTP + NTP Authentication
- Проверка настроек SNMP + легкий брут сообщества
- ICMP Packet Filtering (Permit ICMP Echo (ping) from only trusted management stations)
- ARP Proxy - потенциально опасно (варнинг)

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