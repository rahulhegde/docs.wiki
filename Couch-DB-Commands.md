Reference: http://docs.couchdb.org/en/stable/intro/tour.html
Reference - example performed using CURL: https://gist.github.com/bibliocoll/5698276

http://jsonlint.com/


docker pull klaemo/couchdb

// map the persistent storage of couch db
docker run -p 5984:5984 -d -v /home/developer/workspace/docker-ws/couch-db/klaemo-data-store:/opt/couchdb/data --name=couchdb_rh klaemo/couchdb


// check installation of couch db and beautify by redirecting content to python interface
curl -v -X GET http://127.0.0.1:5984/ | python -m json.tool

// check the configuration of single-node instance of couch
curl -X GET http://127.0.0.1:5984/_node/nonode@nohost/_config | python -m json.tool

// list all dbs
curl -v -X GET http://127.0.0.1:5984/_all_dbs

//create db named testdb instance
curl -v -X PUT http://127.0.0.1:5984/testdb

//create key in db named samplekey
curl -v -X PUT http://127.0.0.1:5984/testdb/samplekey -d '{ "arraysoaplist": [ "lux", "lifeboy", "pears"]}'

//update key in db named samplekey, _rev is the existing revision
curl -v -X PUT http://127.0.0.1:5984/testdb/samplekey -d '{ "_rev": "....", "arraysoaplist": [ "lux", "lifeboy", "pears"]}'

//get all revision of the key
curl -X GET http://127.0.0.1:5984/testdb/samplekey?revs_info=true

//delete a key from db
 - <<deletes possible of last version only>> curl -X DELETE http://127.0.0.1:5984/testdb/samplekey?rev="1-596b4a5277ca56d2ecc89959e3234ad4"
 - <<overwrite empty json value to get to the next version using _changes couch component>> curl -X PUT http://127.0.0.1:5984/testdb/samplekey?rev="NEXT-VERSION"
Reference: http://stackoverflow.com/questions/10854883/retrieve-just-deleted-document/10857330#10857330

// _all_docs?endkeys="JSON String"
curl -X GET http://127.0.0.1:5984/rahulhegde/_all_docs?endkey="\"key1\""

//delete database
curl -v -X DELETE http://127.0.0.1:5984/testdb

//fauxton - UI for couch DB
http://127.0.0.1:5984/_utils/

//Creating dummy date of Person
curl -X PUT http://127.0.0.1:5984/rahulhegde/person1 -d '{name:rahul,age:35,hobby:[walk,swim],address:{apt:1A,building:56}}'
curl -X PUT http://127.0.0.1:5984/rahulhegde/person2 -d '{name:manjiri,age:33,hobby:[walk,cook],address:{apt:1A,building:56}}'
curl -X PUT http://127.0.0.1:5984/rahulhegde/person3 -d '{name:saanvi,age:4,hobby:[dance,swim],address:{apt:1A,building:56}}'
curl -X PUT http://127.0.0.1:5984/rahulhegde/person4 -d '{name:dilip,age:70,hobby:[walk,cook],address:{apt:1A,building:57}}':12

curl -X PUT http://127.0.0.1:5984/rahulhegde/person5 -d '{name:seema,age:65,hobby:[walk,cook],address:{apt:2A,building:56}}'

curl -H "Content-Type: application/json" -X POST http://127.0.0.1:5984/rahulhegde/_find -d '{"selector":{"_id": {"$gt":null}}}'
curl -H "Content-Type: application/json" -X POST http://127.0.0.1:5984/rahulhegde/_find -d '{"selector":{"name":"rahul"}}'
curl -H "Content-Type: application/json" -X POST http://127.0.0.1:5984/rahulhegde/_find -d '{"selector":{"name":{"$eq":"rahul"}}}'
curl -H "Content-Type: application/json" -X POST http://127.0.0.1:5984/rahulhegde/_find -d '{"selector":{"_id": {"$gt":null}, "name":{ "$eq": "rahul"}}}'

-d '{
        "selector": {
                "_id": {
                        "$gt": null
                },
                "$and": [{
                        "hobby": {
                                "$in": ["walk"]
                        }
                }, {
                        "age": {
                                "$gt": 20
                        }
                }]
        }
}'

-d '{
        "selector": {
                "$or": [{
                        "name": {
                                "$eq": "rahul"
                        }
                }, {
                        "age": {
                                "$gt": 10
                        }
                }],
                "_id": {
                        "$gt": null
                }
        }
}'

// Create a index with name = indexdatasize for design document = ddocindexsize,
curl -i -X POST -H "Content-Type: application/json" http://localhost:5984/rahulhegde/_index
-d '{
        "index": {
                "fields": [{
                        "age": "asc"
                }, {
                        "address.building": "desc"
                }]
        },
        "name": "indexdatasize",
        "ddoc": "ddocindexsize"
}'

// note: use_index must have alteast one field in the selector query like age in the example
curl -i -X POST -H "Content-Type: application/json" http://localhost:5984/rahulhegde/_find
-d '{
        "selector": {
                "$or": [{
                        "name": {
                                "$eq": "rahul"
                        }
                }, {
                        "age": {
                                "$gt": 10
                        }
                }],
                "_id": {
                        "$gt": null
                }
        }
        "use_index": [ "_design/ddocindexsize", "indexdatasize" ]
}'