Lanmap file describes the level of trust/criticality of the switch's interfaces.

*How to calculate level of trust/criticality: its depends on location, availability of firewalls in the network, version of the iOS device, if it is customers network or managment vlan. The critical area should have high security settings while the trusted area should not*


### Синтаксис: 

Руками указывать id vlan'ов 

critical_area: &ensp;&ensp;&ensp;&ensp;1,5,7  
unknown_area: &ensp;&ensp;3,2,4  
trusted_area: &ensp;&ensp;&ensp;&ensp;8,9,10

* возможнность указать default area, для vlan присутстующих в конфигах, но не описанных в списке зон. По умолчанию они заносятся в самую "опасную" зону  *
