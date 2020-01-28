* snmpwalk is a command (or rather, an application) that uses SNMP GETNEXT requests to query an entity from a network for a tree of information. This was used primarily for our ad01, fw01, and web01 systems. The following syntax is necessary to make it run correctly: snmpwalk -Os -c [community.string] -v2c [systemname] system. 
* There are plenty of websites you can look at to broaden the view, including, but not limited to: 
- [http://net-snmp.sourceforge.net/docs/man/snmpwalk.html](http://net-snmp.sourceforge.net/docs/man/snmpwalk.html)
- [https://snmpsoft.com/shell-tools/snmp-walk/](https://snmpsoft.com/shell-tools/snmp-walk/)
