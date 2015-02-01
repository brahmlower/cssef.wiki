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
* service_name (string):
<br>The name of the service, as defined by the service object (not the service module). This is used to retrieve the service specific configurations from the team configurations.
* points (int):
<br>The number of points to be awarded should the service be scored as up.
* connectip (boolean):
<br>Value determining how the service should be scored. True indicates the service should be scored using IP addresses, false to score using domain names. This is primarily used for constructing the full address for the machine.
* networkloc (string):
<br>This is the machines address. When scoring using domain names, this will be the subdomain name. When scoring via IP addresses, this will be the last octet (assuming a class C network). This is primarily used for constructing the full address for the machine. 
* port (integer):
<br>The port on which to reach the service. This is used in almost every instance except for scoring DNS. NOTE: It is likely this will be deprecated in the future.
* networkaddr (string):
<br>This is the network address. When scoring using domain names, this will be the FQDN minus the hostname (for instance, 'example.com' rather than 'www.example.com'). When scoring via IP addresses, this will be the first three octets of the IP address, assuming a class C network (for instance, '192.168.1' rather than '192.168.1.100').