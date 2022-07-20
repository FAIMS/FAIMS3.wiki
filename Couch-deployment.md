to deploy a couch instances as expected by the app:

We haven't made a database creation tool, to deploy the whole couch make a db named "directory",  "projects", "people"
In directory add an object:

```json {
  "_id": "default",
  "name": "Default instance",
  "description": "Default FAIMS instance",
  "people_db": {
    "proto": "http",
    "host": "IP ADDRESS OF THIS DB",
    "port": 5984,
    "lan": true,
    "db_name": "people"
  },
  "projects_db": {
    "proto": "http",
    "host": "IP ADDRESS OF THIS DB",
    "port": 5984,
    "lan": true,
    "db_name": "projects"
  }
}
```

Then for each project, add into the "projects" db using this template:

```json

```