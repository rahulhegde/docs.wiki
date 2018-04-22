Security - Reference: http://docs.couchdb.org/en/2.0.0/intro/security.html
 - Couch DB default runs in an 'Admin Party' mode that means every REST request sent to couch is treated as a
Server Admin Request
 - Server Admin can
        - create/delete database,
        - create/update/delete design document,
        - run compaction on databases
        - restart couch db instance
        - list and update couch db instance configuration
 - server admin can define list of users for couch db (_users - part of single-node-cluster setup)
 - server admin can assign or link any user as database admin (all operation + adding/deleting member or admin) or database member (read-write-delete document except design document)
 - every database has _security document which holds the admin/member information (with role). This security information is passsed to each validation/internal function for authorization purpose.
 - once users are linked to database - only those users will be able to perform authorized operations + server admin
 -

 - creating server admin (user:rahul, password: rahul1982)
curl -X PUT http://127.0.0.1:5984/_node/nonode@nohost/_config/admins/rahul -d '"rahul1982"'

 - creating another server admin (user:rahul2, password: rahul1982)
curl -X PUT http://rahul:rahul1982@127.0.0.1:5984/_node/nonode@nohost/_config/admins/rahul2 -d '"rahul1982"'

// creating couch database w/o using credential result in 401 Authorization Required
curl -v -X PUT http://127.0.0.1:5984/testdb

// use of admin-server credential result in using basic authentication (username and password sent overwire encoded in base64)
// this is not secure and hence a SSL layer is must
curl -v -X PUT http://rahul:rahul1982@127.0.0.1:5984/testdb

// use of _session, will result in getting session token (expiry 10mins by default). This token can be used for the next
// 10mins duration.
curl -v -X POST $HOSTNAME:5984/_session -d 'name=rahul&password=rahul1982'

// response will have something like Set-Cookie: AuthSession=cmFodWw6NTk5NUUyRkM6pMPCAVpSTv7HJv672iiua9ch61I; Version=1; Path=/; HttpOnly
curl -v -X PUT $HOSTNAME:5984/testdb4 --cookie AuthSession=cmFodWw6NTk5NUUyRkM6pMPCAVpSTv7HJv672iiua9ch61I -H "X-CouchDB-WWW-Authenticate: Cookie"

// Minimum presetup for single-node setup - http://docs.couchdb.org/en/latest/install/setup.html
// curl -X PUT http://rahul:rahul1982@127.0.0.1:5984/_users

user creations - could be database admin (server admin is also database admin) or member user (default)
// creating a normal user (database user) using the server admin credential
curl -X PUT http://rahul:rahul1982@$HOSTNAME:5984/_users/org.couchdb.user:dbuserM1 -H "Accept: application/json"  -d '{"name": "dbuserM1", "password": "rahul1982", "roles": ["testdb_member"], "type": "user"}'

curl -X PUT http://rahul:rahul1982@$HOSTNAME:5984/_users/org.couchdb.user:dbuserM2 -H "Accept: application/json"  -d '{"name": "dbuserM2", "password": "rahul1982", "roles": ["testdb_member"], "type": "user"}'

// creating a normal user (database user) using the server admin credential, cannot use database user (normal)
curl -X PUT http://rahul:rahul1982@$HOSTNAME:5984/_users/org.couchdb.user:dbuserA1 -H "Accept: application/json"  -d '{"name": "dbuserA1", "password": "rahul1982", "roles": ["testdb_member"], "type": "user"}'

this result in creation a user-specific document in _users database.

note:
 - database member user can read or modify its own user document
 - user creation done using server admin user
 - by default a database is created - user created (dbuser1, dbuser2) can create/update any document (database member user) however except design document

// adding security document to the database - by adding admin/member roles to users, this can be done by server admin first and then database user nominated as admins
// this means only dbuser2 has access to testdb from now-onward and server admin (by-default)
curl -X PUT http://rahul:rahul1982@$HOSTNAME:5984/testdb/_security -d '{"admins": { "names": [], "roles": [] }, "members": { "names": ["dbuser2"], "roles": [] } }'

// read only permission
{
  "_id": "_design/readaccess",
  "_rev": "8-57a043f79ea103579bd4ee2c5443a428",
  "validate_doc_update": "function(newDoc, oldDoc, userCtx, secObj) { if (userCtx.roles.indexOf('_admin') == -1) { throw({forbidden: 'Document must have an address.'});}}"
}'