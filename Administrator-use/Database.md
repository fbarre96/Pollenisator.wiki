| Databases          | Description                                                            |
| ------------------ | ---------------------------------------------------------------------- |
| admin              | It's the authentication database created in configuration step.        |
| pollenisator       | Store global informations used for every pentest                       |
| broker_pollenisator| Used by celery to exchange messages between Workers and master. Can become quite big but safe to delete.|
| [NAMES]           | Each databases created by user                 |

## Description of the *pollenisator* database structure

### Collections

* _commands_: (Contains commands model. Each document contains one command)
  * `_id` : ObjectId
  * `priority` : integer from 0 to 99. 0 is the highest priority.
  * `max_thread` : integer describing the number of simultaneous running instance of this command allowed.
  * `text` : the command line options. The binary should be excluded as the workers will insert them themselves. Can be specified with variables.
  * `name` : the name for this command. Must be unique.
  * `sleep_between` : integer, each worker will sleep for this number of seconds after completing this command.
  * `lvl` : The granularity level this object must be run on (Wave, network, ip, port)
  * `ports` : a list of port or nmap format services separated with commas. Ports and services can be prefixed with tcp/ or udp/. If not specified, tcp/ is used.
  * `neededDir` : a path to a directory that will be created in results folder of each worker. Can be specified with variables. is used with the |neededDir| variable inside the text field.
  * `safe` : string with value "True" or "False". If a command is marked as Safe, it will be launched with auto scan. Else, it will have to be queued manually by users.
  * `types` : a list of string corresponding to settings pentest types.

* _group_commands_: (Contains group of commands model. Each document contains one group of command)
  * `_id` : ObjectId
  * `sleep_between` : not used
  * `commands` : List. Each element is a string corresponding to command names included in this command group.
  * `max_thread` : Integer describing the number of simultaneous running instance of every command included in this group combined.
  * `name` : a name for this group

* _notifications_ : (Contains notifications used to inform all pollenisator client of one user changes). Each document contains one notification.
  * `_id` : ObjectId
  * `collection` : the mongo collection affected
  * `iid` : ObjectId of the mongo document affected
  * `action` : the action performed that created this notfication ("delete", "insert" or "update")
  * `parent` : the parent object of the affected document

* _workers_ : (Contains workers and registered commands for each workers).
  * `_id` : ObjectId
  * `name` : the worker name
  * `shortname` : the worker name shortened
  * `registeredCommands` : A list of command name that this worker is able to run.
  * `last_heartbeat` : ISODate of last heartbeat reeive

* _settings_ : (Contains global settings)
  * `_id` : ObjectId
  * `key` : a global setting name
  * `value` : its value

* _calendars_ : (Contains database names)
  * `_id` : ObjectId
  * `nom` : a database name created by pollenisator.

## Description of the collections in a custom database (a calendar database)

### waves

**Description** : A wave is an object used to group many scopes to be audited with a list of tools and limited in time. The commands will be executed only if the time of execution is in one of the intervals authorized.

**Unique keys** : _id or id

**Properties** :

* `_id`: Mongo id
* `wave`: The unique wave name.
* `wave_commands`: A list commands name separated allowed to be run on this wave.

### intervals

**Description** : An interval is a child of a wave. It frames the wave execution in a time interval.

**Unique key**: _id

**Properties** :

* `_id`: Mongo id. Only unique item for this object
* `wave`: The id of the parent wave. (Different form mongo default _id)
* `dated`: A date string format "dd/mm/yyyy hh:MM:ss". The parent wave's tools will be executed only if dated < now < datef
* `datef`: A date string format "dd/mm/yyyy hh:MM:ss". The parent wave's tools will be executed only if dated < now < datef

### scopes ###

**Description**: A scope item can either be a network range as IPv4/mask or as a domain. This scope will be populated with the network's level commands. A scope is a wave child.

**Unique key** : _id or (wave, scope)

**Properties** :

* `_id`: Mongo id.
* `wave`: The wave in which this scope is.
* `scope`: Network range as IPv4/mask or as a domain
* `notes`: A space for taking notes. (! Not always set)

### ips ###

**Description** : An ip item can either be a IPv4 or a domain. This IP will be populated with the ip's level commands. No parent

**Unique key** : _id or (ip)

**Properties** :

* `_id`: Mongo id.
* `ip`: IPv4 or domain string
* `notes`: A space for taking notes.
* `tags` : A list of string tags.
* `infos` : A dictionnary of key, values. Filled by plugin for diverse informations to be stored.
* `in_scopes` : A list of string. each string is a scope mongo id. the ip described by this object is seen as inside the scope pointed by this id. When this list is empty, this IP is Out Of Scope (OOS) and will not be target by any tool.
* `infos` : A dictionary containing various informations (str as key and str/dict/list as values)

### ports ###

**Description** : A port item defines a port on which port's level commands may be launched. Child of Ip.

**Unique key** : _id or (ip, proto, port)

**Properties** :

* `_id`: Mongo id.
* `ip`: IPv4 or domain
* `port`: The port number
* `proto`: The IP protocole used to contact this port (tcp or udp)
* `service`: The service running on this port
* `infos` : A dictionnary of key, values. Filled by plugin for diverse informations to be stored.
* `notes`: A space for taking notes.
* `tags` : A list of string tags.
* `infos` : A dictionary containing various informations (str as key and str/dict/list as values)

### tools ###

**Description** : A tool item defines a command to be instiantied on an object.

**Unique key** : _id or (wave, scope, ip, proto, port, name)

**Properties**:

* `_id`: Mongo id.
* `name`: The command's name.
* `lvl`: The command's level, either "network", "domain", "ip", "port" or "wave"
* `wave`: The wave in which this tool is.
* `scope`: Network range as IPv4/mask or as a domain (only set is the lvl is scope)
* `ip` (only used if level is domain, ip or port): IPv4 or domain, empty string if not used.
* `port` (only used if level is port): The port number, empty string if not used.
* `proto` (only used if level is port) : The IP protocole used to contact this port (tcp or udp), empty string if not used.
* `dated`: A date string format "dd/mm/yyyy hh:MM:ss" describing when the associated command was started. If it has not been executed yet, it must be "None".
* `datef`: A date string format "dd/mm/yyyy hh:MM:ss" describing when the associated command was ended. If it has not been executed yet, it must be "None".
* `scanner_ip`: The celery worker name which executed the commands and thus stores the resulting files. If it has not been executed yet, it must be "None".
* `notes`: A space for taking notes.
* `tags` : A list of string tags.

### defects ###

**Description** : A defect item defines a security defect found on an object.

**Unique key** : _id or (wave, ip, proto, port, title)

**Properties**:

* `_id`: Mongo id.
* `title`: The defect's title
* `ease`: The ease of exploitation for this security defect
* `impact`: Impact on the system if it were exploited.
* `risk`: Resulting risk of this defect
* `type`: A list of string indicating the type of defect.
* `proofs`: A list of filename in sftp related to this defect.
* `wave`: The wave in which this defect is. Can be empty if the defect is global
* `scope`: Network range as IPv4/mask or as a domain in which this defect is. Can be empty if the defect is global
* `ip` : IPv4 or domain, empty string if not used. Can be empty if the defect is global
* `port`: The port number, empty string if not used. Can be empty if the defect is global or associated to an IP.
* `proto`: The IP protocole used to contact this port (tcp or udp), empty string if not used. Can be empty if the defect is global or associated to an IP.
* `notes`: A space for taking notes.
* `tags` : A list of string tags.
