### Plugin Reference

#### Available functions:

**Plugin(service_obj)**
<br>_Description_<br>

_Arguments_<br>

**Plugin.update_configuration(team_obj)**
<br>_Description_<br>

_Arguments_<br>

**Plugin.build_address([machineaddr[, withport]])**
<br>_Description_<br>
This will return the address to the machine specified by the configurations defined by the service 
object, as well as the service configurations for the specific team.

_Arguments_<br>
* machineaddr (string):
<br>By default, build_address constructs an address based on the team and service configurations, however providing a value for machineaddr will result in an address built using it and the network address/domain name.<br>
* withport (boolean):
<br>When set to True, the address has the port prepended to it. The returned value will be in the form \<address\>:\<port\>. For example, _foo.bar:80_.

**Plugin.Test(\*args, \*\*kwargs)**
<br>_Description_<br>

_Arguments_<br>

#### Builtin values:
* service_name
* points
* connectip
* networkloc
* port
* networkaddr