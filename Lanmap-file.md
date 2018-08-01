Lanmap file describes the level of trust/criticality of the switch's interfaces.

*How to calculate level of trust/criticality: its depends on location, availability of firewalls in the network, version of the iOS device, if it is customers network or managment vlan. The critical area should have high security settings while the trusted area should not*


### Syntax: 

Include the id of vlan's in area.

critical_area: &ensp;&ensp;&ensp;&ensp;12,2,5  
unknown_area: &ensp;&ensp;322,332,42  
trusted_area: &ensp;&ensp;&ensp;&ensp;133,433,102  

*It is also possible to add default area, for vlans that exists in conf files, but didn't describe in list of areas. This vlans will include in "dangerous" area by default.*
