# CouchDB Instances related to FAIMS

## Directory - Baked-in URL
The FAIMS app will come with a predefined server URL, e.g. `faims3.fedarch.org:5984/directory`
This 'directory' stores a list of publically listable (They may be private) FAIMS instances with 
*users* or *projects*.

This predefined server URL will be changeable in the app, hidden behind a settings wall,
but it is anticipated not to be necessary.

Each document has the following:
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

### Default
As a fallback, there should be a document with id `"default"` in the `directory` db.
This is required to contain `"people_db"`, `"projects_db"` and `"devices_db"`, which is
used by default if any of the respective elements is not set for a specific FAIMS instance

This setup allows people to have their own projects db whilst using the people_db fallback
from the directory's `"default"`

# Example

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