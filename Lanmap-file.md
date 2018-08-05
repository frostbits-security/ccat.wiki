Lanmap file describes the level of trust/criticality of the switch's interfaces.

*How to calculate level of trust/criticality: its depends on location, availability of firewalls in the network, version of the iOS device, if it is customers network or managment vlan. The critical area should have high security settings while the trusted area should not*


### Syntax: 
 
Basically, a JSON file with vlan numbers, supports ranges like "15-20" (inclusive)

```json
{
	"critical_area": [1,5,7],
	"unknown_area": [3,"15-20",2,4],
	"trusted_area": [8,9,10]
} 
```

*It is also possible to add default area, for vlans that exists in conf files, but didn't describe in list of areas. This vlans will include in "dangerous" area by default.*
