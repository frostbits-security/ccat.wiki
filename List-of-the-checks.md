### Firmware version
Older versions of IOS may contain vulnerabilities.  
TO DO: Add support of https://github.com/CiscoPSIRT/openVulnAPI

### Unused services
Some of these service can be used by attackers.  
Tool check if service is disabled and if is not is warning generated.

List of potentially dangerous services:
- Http service
- Smart install
- Finger service
- Bootstrap protocol
- Maintenance Operation Protocol (MOP) (L3 switches)

### Privilege separation

Cisco devices have 16 privilege levels from 0 to 15. The «1» level is user's privilege and «15» level is highest administrator's rights.  
The number of users with privilege level 15 must be kept to a minimum.

* User2 have 2 level's privilege:  
`username user2 privilege 2 secret cisco`

* Assign a match between commands and the privilege level:  
`privilege exec level 2 configure`  
`privilege exec level 2 configure t`  
`privilege configure level 2 interface`  
`privilege interface level 2 shutdown`  
`privilege interface level 2 ip address`  

* Setting the password for enter in the privileged mode of the 2 level:  
`enable secret level 2 ciscocisco`  

### TO DO: AAA:
AAA (Authentication Authorization and Accounting) is authentication and event system built into the Cisco IOS that provide users secure remote access to Cisco devices.

Tool check if AAA is enabled and do some configuration checks related to authentication method.

#### AAA local
* Check AAA for enable  
`aaa new-model`  
`aaa authentication login default local`  
`aaa authorization exec default local`  

* Include user in attribute list:  
`username xguru secret xguru`  
`username xguru aaa attribute list CLI`  

* Restrict the number of connection attempts, after a certain limit, the system blocks the user:  
`aaa local authentication attempts max-fail 5`  

##### Password cheks
Tool check what type of encryption used for password storage on device. There are 4 types of password encryption, one type is Vigenere cipher and one type is password in clear text. 
It is recommended to use strong encryption for password storage because of risk that configuration files can be stolen from tftp-server or got in another malicious way.

* Password for console connection:  
`line console 0`  
` password MyPassword`  
` login`  

* Password for Telnet и SSH:  
`line vty 0 4`  
` password MyPassword`  
` login`  

* Privileged mode password:  
`enable password MyEnablePassword`  
 or  
`enable secret SecretPassword`  

* Password min length:  
`security passwords min-length 6`  

* Storing password as hash:  
`service password-encryption`  

* Disable password recovery:  
`no service password-recovery`  

* Maximum number of failed login attempts per minute. After exceeding the limit log message will generate:  
`security authentication failure rate 3 log`  

* Delay between login attempts (1 sec by default):  
`login delay <sec>`  

* Enable login attempts log:  
`login on-failure log [every <login-attempts>]`  
`login on-success log [every <login-attempts>]`    

#### AAA TACACS

#### AAA RADIUS

### SSH/telnet:  
2) What is it? Why is dangerous?
3) What exactly we checks (and how)?

* Generating RSA keypair (768-4096 bits):  
`crypto key generate rsa modulus 1024`  

* Turn on SSH version 2:  
`ip ssh version 2`  

* VTY setup:  
`line vty 0 4`  
` login local`  
` transport input ssh`  

* Changing SSH port for specific vty line:  
`ip ssh port 2009 rotary 9`  
* Setting up vty and rotary mapping:  
`line vty 4`  
` rotary 9`  

* Limiting maximum concurrent ssh sessions  
`ip ssh maxstartups 2`  

* Limiting ssh timeout (300 seconds by default)  
`ip ssh time-out 60`  

* Setting an interface for ssh connections  
`ip ssh source-interface FastEthernet0/1`  

* Turning on SSH logging  
`ip ssh logging events`  

* Setting up connection time limit regargless of activity (in minutes)  
`line vty 0 15`  
` absolute-timeout 10`  

* To limit telnen access to router we can use ACL and apply it to vty interface.  
   For example, ACL, allowing telnet connections only from 4.4.4.4:  
`access-list 10 permit 4.4.4.4`  
`line vty 0 4`  
` access-class 10 in`  

* If we are already connected from 4.4.4.4 we can create new session to other router. To control this we need an ACL for outgoing connections. In this example only connection to 1.1.1.1 is possible:  
`access-list 11 permit 1.1.1.1`  
`line vty 0 4`  
` access-class 11 out`  



### DHCP snooping
2) What is it? Why is dangerous?
3) What exactly we checks (and how)?

* Description  
Feature prevents usage of DHCP servers on untrusted interfaces, helps prevent MITM attacks and DHCP starvation
Also if DHCP snooping is enabled, switch remembers ip-mac binding
* Syntax  
`(config-if)#ip dhcp snooping trust` - trust this interface (authorized DHCP server is here)  
`(config-if)#ip dhcp snooping limit rate 10` - limit client DHCP request rate on untrusted interface  
`(config)#ip dhcp snooping vlan 13` - enable DHCP snooping for vlan 13  
`(config)#ip dhcp snooping` - globally enable DHCP snooping  


### Defense from arp spoofing
2) What is it? Why is dangerous?
3) What exactly we checks (and how)?

* arp inspection
	- Description  
feature, binds mac-ip to an interface, using DHCP snooping ip-mac binding table   
	- Syntax  
`(config)#ip arp inspection vlan 13` - enable arp inspection for vlan 13
	- if we are using ACL instead of DHCP snooping table  
`(config)#arp access-list <name>`
* source guard
	- Description  
feature, binds mac-ip to an interface, using DHCP snooping ip-mac binding table  
	- Syntax  
`(config-if)# ip verify source port-security`
	- without DHCP snooping table  
`(config)# ip source binding <mac.add.ress> vlan <id> <IP.add.re.ss> interface <name>`


### Port-security
2) What is it? Why is dangerous?
3) What exactly we checks (and how)?

* Description  
Feature prevents DHCP starvation (ip address pool overflow)
* Syntax  
`(config-if)#switchport port-security` - enable option  
`(config-if)#switchport port-security maximum 4` - 4 mac adresses per interface  
`(config-if)#switchport port-security violation restrict` - on violation ignore frames from excess mac  
`(config-if)#switchport port-security violation shutdown` - on violation shutdown interface  
`(config-if)#switchport port-security mac-address sticky` - interface remembers allowed mac addresses  


### Vlans settings
2) What is it? Why is dangerous?
3) What exactly we checks (and how)?

* native vlan
	- Description  
all packets from interfaces with no vlan and 802.1 (standart ethernet) packets arriving at 802.1Q trunk are automatically assigned to native vlan  
native vlan sent through trunk are also sent as 802.1 packets (no 802.1Q headers)  
by default native vlan is vlan 1, but custom native vlan is possible:
	- Syntax  
`(config-if)#switchport trunk native vlan 7`
* access/trunk  
	- Description  
access - порт принимает пакеты 802.1 и отправляет далее по vlan этого порта. 
trunk - порт принимает пакеты 802.1q, отправляет пакеты в соответствующую vlan, если получен 802.1 пакет - отправляет его в native vlan.
You can set interface to automatically switch between trunk and access (dynamic), but this is very bad security choice
	- Syntax  
`(config-if)#switchport access vlan 11`  
`(config-if)#switchport mode trunk`
	- Bad configuration example: 
`(config-if)#switchport mode dynamic desirable`  
`(config-if)#switchport mode dynamic auto`
* Защита от vlan hopping
	- Description    
vlan hopping - атака, позволяющая злоумышленнику покинуть пределы vlan.
	- Protection  
для защиты от vlan hopping рекомендуется не использовать native vlan, а если очень хочется - хотя бы тегировать его в trunk
	- Syntax    
`(config)#vlan dot1q tag native` - тегирование native vlan


### Best pratice of vlan/arp/dhcp
2) What is it? Why is dangerous?
3) What exactly we checks (and how)?

* использовать arp inspection и source guard в связке с dhcp snooping
* адекватно разделять сеть на vlan'ы
* статически настраивать режимы trunk/access
* не использовать native vlan  


### IPv6 First Hop Security
2) What is it? Why is dangerous?
3) What exactly we checks (and how)?

[Cisco wiki](http://docwiki.cisco.com/wiki/FHS)  
[Detailed docs](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6_fhsec/configuration/15-s/ip6f-15-s-book.html)

* RA guard  
Router Advertisement - DHCP для IPv6  
простой случай (Дропаются все RA на интерфейсе)  
`(config-if)#ipv6 nd raguard`  
сложный случай  
```
	 !
  ipv6 nd raguard policy ONLY-DHCPv6-RAs
    ! role 'router' allows the RAs through but triggers deep inspection
     device-role router
    ! The RAs that we let through have to have Managed flag set.
     managed-config-flag on
    ! The Other configuration flag also needs to be set.
     other-config-flag on
    ! Only allow the RAs that advertise the prefixes from our own address space
    match ra prefix-list IPv6-SPACE
  !
  ! . . . 
  !
  interface Ethernet0/0
     description connection to R1 from Sw3
     switchport
     switchport access vlan 100
     switchport mode access
     ! Attach the policy to the port connecting to the router
     ipv6 nd raguard attach-policy ONLY-DHCPv6-RAs
     spanning-tree portfast
  !
  ! . . . 
  !
  ipv6 prefix-list IPv6-SPACE permit 2001:db8:cafe::/48 ge 64 le 64
```  

* Фрагментация  
Фрагментация пакетов [позволяет обходить](https://tools.ietf.org/html/draft-gont-v6ops-ra-guard-evasion-01) ra guard  
Ниже приведена конфигурация, позволяющая защититься от этой атаки  
```
!
interface GigabitEthernet1/0/1
 ipv6 traffic-filter nofrags in
!
ipv6 access-list nofrags
 deny ipv6 any FE80::/64 undetermined-transport
 permit ipv6 any any
!
```  

* IPv6 snooping
Network Discovery (IPv6 ARP) Inspection + RA guard + IPv6 address gleaning  
`(config)# ipv6 snooping policy ROUTER`  
`(config-ipv6-snooping)# device-role router`  
`(config)# ipv6 snooping policy HOST`  
На интерфейсе с роутером:  
`(config-if)#ipv6 nd raguard attach-policy ROUTER`  
На интерфейсе с хостами:  
`(config-if)#ipv6 nd raguard attach-policy HOST`  

* IPv6 source guard  
аналог ARP inspection
`(config)# ipv6 source-guard policy SG`  
`(config)# ipv6 source-guard attach-policy SG`  

### VTP (default, global)
2) What is it? Why is dangerous?
3) What exactly we checks (and how)?

Cлужит для работы(создание, удаление) VLANов.Сервер может 
распространять информацию о содержащихся в его базе VLANах 
клиентам.По умолчанию switch является сервером, при этом в конфиге
информации об этом нет. Если включено, то
требуется создание vtp domain, password (отсутствует упоминание в конфиге;
mode,domain только в режиме off, transparent)

### DTP (default, local)
2) What is it? Why is dangerous?
3) What exactly we checks (and how)?

Динамическая настройка транков. Отключение:
`switchport nonegotiate`
* Storm-control (local)
Предотвращение широковещательного шторма.
Могут быть указаны два параметра: 1-порог, после которого срабатывает storm-control, 2-*приемлемый* уровень. Может быть указан один параметр-число, являющееся количеством приемлемого трафика, выраженным в процентах. 

### STP (default, global)
2) What is it? Why is dangerous?
3) What exactly we checks (and how)?

Устранение/предотвращение петель.
Защита:
    - The Portfast feature, which disables spanning tree on a
port.
    - The Root/BPDU guard feature, Loop Guard (предотвращает петли)

### CDP and LLDP (default, global/local)
2) What is it? Why is dangerous?
3) What exactly we checks (and how)?

Информация об устройствах, подключенных к интерфейсам 
Отключить на интерфейсе:
`no cdp enable` 
Отключить глобально:
`no cdp run`
* syslog(global)
Логи.Требуются корректные дата и время
* Неиспользуемые порты должны быть отключены: 
`shutdown`

|Features | default| global|interface|
| -- |:------:|:----| -:|
VTP|+|+||
DTP|+||+|
STORM|||+|
STP|+|+||
CDP|+|+|+|
LLDP||+||
DHCP SNOOP||+|+|
DAI||+|+|



## TO DO: L3 Features

### HSRP (Hot Standby Router Protocol)
Служит для увеличения доступности шлюза по умолчанию. Объединяет     маршрутизаторы в группу и назначает им общий Ip-адрес.
`interface: standby [group-number] ip [ip-address [secondary]]`
*Возможна настройка аутентиикации с помощью пароля.*
Вся информация передается открытым текстом, установлен дефолтный пароль cisco. Имея параметры HSRP пакета, можно провести атаку, при этом роутер/L3 коммутатор злоумышленника станет активным. 
Защита: подсчет контрольной суммы с солью(секретный ключ). 
`interface: standby group authentication md5 key-string strongPASSWORD`  
### EIGRP
### OSPF
