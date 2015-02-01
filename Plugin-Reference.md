### Plugin Reference

#### Available functions:

**Plugin(service_obj)**
<br>_Description_<br>

_Arguments_<br>

**Plugin.update_configuration(team_obj)**
<br>_Description_<br>
Given a team object, this will retrieve the service configuration for the relevant service, within the json configuration object. Fields within the json configuration are added as members of the Plugin instance, and assigned the specified value. Values for the preexisting members (service_name, networkloc) will overwrite the default values defined by the service object.

_Arguments_<br>
* team_obj (Team):
<br> The provided team object must belong to the same competition to which the service belongs. Additionally, the team object should have a valid json string as the value for the configuration member. 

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