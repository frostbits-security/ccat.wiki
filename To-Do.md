# Current tasks

- [ ] доделать парсинг  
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
- [ ] Баннер  
- [ ] Брут паролей   
- [ ] Проверка прошивки/устройства в ExploitDB API  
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

# Future tasks

- Проверка настроек TACACAS  
  - `enable secret`
  - Command Accounting 
- Проверка настроек RADIUS
- OSPF, EGRP
- HSRP
- NTP + NTP Authentication
> Accurate and reliable time is required for syslog purposes, such as during forensic investigations of potential attacks, as well as for successful VPN connectivity when depending on certificates for Phase 1 authentication.
-  ICMP Packet Filtering (Permit ICMP Echo (ping) from only trusted management stations)

Should we add that?  
  - Buffer Overflow: Detection and Correction of Redzone Corruption  
  - Memory Leak Detector

