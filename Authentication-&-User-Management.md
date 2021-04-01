### Users/Devices

![FAIMS user authentication diagram](images/FAIMS%20user%20auth.png)

*   The validate function does access control to ensure people only modify their own entries. The validate function might be different per DB, but really, the only differences are between citizen science and regular projects.
*   The reason we are doing devices in the /\_users DB instead of users is:
    *   It means wecan use a separate authentication system like oauth
    *   We can wipe the ID without issue
    *   Prevents the need for storing a users' own password on-device or for constant sign-in screens.
    *   Without a connection to the original DB, whilst it's possible to add users to the /\_users DB, it requires the new user set a password that is stored on-device until synchronisation. When sync happens, a /\_users/farmer is added with the stored password, then logged in to sync only the documents that are tagged as authored by said new user. PouchDB has no concept of users. However, you might add users to a temporarly local DB, then attempt to sync that DB to /\_users.  
        This workflow is easier to implement if there is no need for write permissions to /\_users from a team member.
*   Individual documents don't have a user attached to them! It's the sync operation that has a user. So in order to differentiate farmers/team members, a person-name has to be attached to each document.

  

An alternative with /\_users being people:

using /\_users/validate\_function we can check to ensure that only team leaders can add people to projects, or that they at least approve. This might work by, at time of syncing to the DB, the team leader gives their password to let the other team member sync the new user.

### CouchDB Builtin users

CouchDB has essentially 3 types of users:

*   Server Admins - Admins of the entire IP_ADDRESS:PORT couch instance
*   Database Admins - Every database defines a set of roles (and specific users) that are treated as admin for said database. These users can:  
    *   Add/Remove other users or members to this database
    *   **Change the design document** of this database - which means these admins can change any validation function we try to put in
    *   Read all documents
    *   Write all documents
*   Database Members - Every database defines a set of roles (and specific users) that are treated as members for said database. These userse can:  
    *   Read all documents
    *   Write all documents
    *   **Cannot** change the design document

Only the Server admin (i.e. one of us developers) can change the 'security document' of a database - this defines what roles/users are admins or members of a database

None of these are appropriate on their own for team leaders, or team members.