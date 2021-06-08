# Find an object in the database

Use a model class fetchObject or fetchObjects functions:
**Find a port with its mongo id:**
```
from core.Models.Port import Port
from bson.objectid import ObjectId

iid = ObjectId("5dbadb3bd66e9d6c5aefc03c")
port_model = Port.fetchObject({"_id":iid}) # None if it does not exist
```

**Find an ip object with it's ip**
```
from core.Models.Ip import Ip

ip_model = Ip.fetchObject({"ip":"10.0.0.1"}) # None if it does not exist
```

**Find every ip object with a port tcp/80**
```
from core.Models.Port import Port

port_models_iterator = Port.fetchObjects({"port":"80", "proto":"tcp"}) # None if it does not exist
for port_model in port_models_iterator:
    print("ip with port tcp/80 :"+port_model.ip)
```

# Create an object in database

**Creating a port tcp/22 running an ssh service on the ip 10.0.0.1**
```
from core.Models.Port import Port

empty_port = Port()
empty_port.initialize("10.0.0.1", 22, "tcp", "ssh") # Modify empty_port but also returns it.
insertion_success, mongo_id = empty_port.addInDb() 
if not insertion_success: # The port tcp/22 already exists on this ip
    # Here you could fetch the existing port with the mongo_id returned by addInDb
else:
    # mongo_id is the id of your port in databae.
```

# Update an existing object in database

**Precedent example, but this time if the port already exist, update its services and infos**

Let's say we want to replace the old service with the one we got and put the old service as an info:

```
from core.Models.Port import Port

empty_port = Port()
empty_port.initialize("10.0.0.1", 22, "tcp", "ssh") # Modify empty_port but also returns it.
insertion_success, mongo_id = empty_port.addInDb() 
if not insertion_success: # The port tcp/22 already exists on this ip
    existing_port = Port.fetchObject({"_id":mongo_id})
    old_service = existing_port.service
    existing_port.service = "ssh"
    existing_port.update() # Will modify existing port in database based on this model values.
    existing_port.updateInfos({"Service_history":old_service})
else:
    # mongo_id is the id of your port in databae.
```

```