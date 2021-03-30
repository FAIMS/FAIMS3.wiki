# CouchDB Instances related to FAIMS

## Directory - Baked-in URL
The FAIMS app will come with a predefined server URL, e.g. `faims3.fedarch.org:5984/directory`
This 'directory' stores a list of publically listable (They may be private) FAIMS instances

This predefined server URL will be changeable in the app, hidden behind a settings wall,
but it is anticipated not to be necessary.

# Instances

The directory contains a list of instances.
Each document of the directory has the following:
* `"name"`
* `"description"`
* `"people_db"`: Either a server type subdocument, or null if the authentication of this instance is done worldwide using the worldwide users DB.
* `"projects_db"`: a (required) server type subdocument.
* `"devices_db"`: a (required if people_db is set) server type subdocument. It must be named `"_users"`

Each 'server' type subdocument has the following members:
* `"host"`
* `"port"`
* `"lan"`
* `"db_name"`

_It is assumed that all 'server' type subdocuments only appear in the one instance._ Breaking this assumption, however, just means the Pouch clients connect multiple times to the same server. So no big deal. But the intended use case is that everyone who wants anything 'custom' for FAIMS will have a single *instance* object on the directory.

## Example

```json
{
  "_id": "fd53b824a1862bda1eb1cdb9ba004624",
  "name": "AAO Internal FAIMS instance",
  "description": "This FAIMS server is the instance used internally by the AAO for testing.",
  "people_db": {
    "host": "10.80.11.44",
    "port": 5984,
    "lan": true,
    "db_name": "people"
  },
  "projects_db": {
    "host": "10.80.11.44",
    "port": 5984,
    "lan": true,
    "db_name": "projects"
  },
  "devices_db": {
    "host": "10.80.11.44",
    "port": 5984,
    "lan": true,
    "db_name": "_users"
  }
}
```

## Default instance
As a fallback, there should be a document with id `"default"` in the `directory` db.
This is required to contain `"people_db"`, `"projects_db"` and `"devices_db"`, which is
used by default if any of the respective elements is not set for a specific FAIMS instance

This setup allows people to have their own projects db whilst using the people_db fallback
from the directory's `"default"`

# Client side - Active projects
On the client-side of things, clients need to keep track of what projects they're part of,
(and device credentials are stored in this database for convenience, too)

To do this, they have a *active* projects database, **not synced to anything**.

This list is essentially an instance/project pair. Specifically, each doc has:
* **Device login information** (`username`, `password`). This should be the same for all active projects on the same instance
* `instance_id`: indexes the *directory*
* `project_id`: indexes the instance's `"projects_db"`'s database
* `_id` (AKA `active_id`): String of the `instance_id` concatenated to `project_id`

For every project, the client has a database named `project_${active_id}`, holding the actual data.
And for every instance, the client has a databases named `projects_${instance_id}`, people_${instance_id}`,  holding the project schemas, people data, 

# Projects
The project schemas are stored in a *Projects* database, which you can access using a host:port/db_name from the `"projects_db"` of your instance.

Each one has an `"_id"` (used by the  *Active Projects* DB), and an optional `"connection"` member,
defaulting to `projects_db_host:projects_db_port/project_name `