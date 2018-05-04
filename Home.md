
Plugin Engine
giastfader edited this page on 31 Aug 2016 · 5 revisions
Pages 3

    Home
    Plugin Engine
    PluginApi

Clone this wiki locally

Since v.0.9.0 BaasBox offers a Javascript extension API.

You can implement scripts to expose custom endpoints that interact with standard BaasBox functions.
Hello world

You can create a sample script posting its content at the endpoint /admin/plugin with a JSON body:

{
 "lang": "Javascript",
 "name": "sample.script",
 "code": "...the code of your script..."
}

or

{
 "lang": "Javascript",
 "name": "sample.script",
 "encoded" : "BASE64", //since 0.9.4
 "code": "...the code of your script encoded in BASE64..."
}

NOTE: the only supported language is Javascript.

A script like the following will expose a new endpoint that accepts the GET http method at /plugin/sample.script that always returns a JSON response with "Hello World" as content.

http().get(function(request){
  return {status: 200, content: 'Hello World!'};
});

Install

Whenever a script is installed in the database. An optional installation callback is invoked. This is useful to setup something that you need to get the plugin working. To add this callback, simply add this lines to your script:

on('install', function(req) { 
  // do everything you need to get your script working
  // you may return false from this function to avoid the script being saved in the database.
  return true; 
});

Exposing endpoints

Each script maps directly to 0 or 1 endpoint. So if you create a new script with the name mycool.script you can expose its behavior implementing the http function. If you do not implement this, no endpoint will be available. This may be useful if you want to have some shared code across different plugins without exposing any new endpoints.

http(function(req) {
 // this function will handle all HTTP methods that are not overridden.
 // req contains information about the request such as:
 var method = req.method;
 var body = req.body;
 var queryString = req.queryString;
 var headers = req.headers;
 var remoteIp = req.remote; //since 0.9.2
// The return value of this method is the response that will be sent to the client (no callbacks [hell])
 return {status: /*status code*/200, 
         content: /*any json you want to return*/ {baasbox: 'rocks'}
 };
});
// you can override specific http methods
http()
 .get(function(req){
   // your get request handler
 })
 .post(function(req){
  // your post request handler
 });

NOTE: if you send text or JSON data to an endpoint, it must not exceed 128KB, otherwise you will receive an error. This limit is imposed by the Play Framework.

To change this limit, you have to pass the following parameter to the startscript:

./start -Dparsers.text.maxLength=256K

Ref: Play body parsers

NOTE 2: the req.remote attribute follows the rules of the Play Framework Http.RequestHeader.remoteAddress property as documented here
API

BaasBox exposes some server APIs to custom scripts, that enables you to interact with other functions. Some of the APIs are equivalent to the REST endpoints, but you can do more with scripts.
Database API

APIs that allow you to interact with the server database.
Handling collections

You can create, drop or check for the existence of a specific collection through the Box.DB API.

// create a new collection named 'name'
var success = Box.DB.createCollection('name'); 
// drop an existing collection named 'name'
var success = Box.DB.dropCollection('name');
// create a collection named 'name' if it does not exists yet:
var success = Box.DB.ensureCollection('name');
// returns true if the collection 'name' exists'
var exists = Box.DB.existsCollection('name');

NOTE: the above methods work in an admin context.
Handling Documents
Query

Box.Documents.find(<collection name>,parameters)

Where:

    collection name: is the name of the collection
    parameters: an object that has pairs of key/values that define query criteria

Returns an array of objects.

var docs = Box.Documents.find("cinemas",{where:"city = 'london'",orderBy:"name asc"});

Queries are executed with the privileges and permissions of the user who calls the API

http().get(function(req){
    var ret=Box.Documents.find("cinemas",{
            fields:"name,address as location",
            where:"city = 'london'",
            orderBy:"name asc",
            //to limit the resultset
            page:0,
            recordsPerPage: 10,
            fetchPlan: "_audit:2" //since 1.0.0-M3.
    })
    return {status: 200,content:ret};    
});

BaasBox supports the OrientDB fetchPlan parameter to set a fetching strategy. Please see http://orientdb.com/docs/1.7.8/orientdb.wiki/Fetching-Strategies.html#format for more info.

Or you can wrap the query, and execute it as administrator:

var result = Box.runAsAdmin(function(){
    return Box.Documents.find("cinemas",{
            fields:"name,address as location",
            where:"city = 'london'",
            orderBy:"name asc"
});

Create

To create a Document:

var doc=Box.Documents.save("cinemas",
    {
      "city":"london",
      "address":".....",
      "name":"....."
    }
);

Update

To update a Document, you need to use the API you used for its creation. The script engine will check the presence of the ID field. If the ID exists, then an update will be executed, otherwise the record will be created.

var doc=Box.Documents.save("cinemas",
    {
      "id" : "c14ca294-aff0-48d8-899f-6eb0f54f4e18",
      "city":"london",
      "address":".....",
      "name":"....."
    }
);

This a complete example:

var cinemas=Box.Documents.find(
    "cinemas",
    {where:"id = '" id + "'"}
);
//merges the retrieved record with another one 
cinema=_.extend(cinema[0],
    {
      address2:"....."
    }
);
//logs the content of the cinema 
Box.log(cinema);
//updates the Document
Box.Documents.save("cinemas",cinema);

Delete

To delete a document:

Box.Documents.remove("cinemas",doc_id);

Where doc_id is the id of the document you want to remove.
Permissions

You can grant/revoke permissions on a particular Document.

        Box.Documents.grant("cinemas",cinema.id,
            {
                roles: {
                    read:["anonymous"],
                    write:["registered"], //DEPRECATED, see issue #682
                    update:["registered"], //since v.0.9.4
                    delete:[]
                },
                users: {
                   read:["user1"],
                   write:["user1","user2"] //DEPRECATED, since v.0.9.4 use "update" instead
                   update:["user3"], //since v.0.9.4
                   delete:["user1"]
                }
            });

        Box.Documents.revoke("cinemas",cinema.id,
            {
                .... //as grant
            });

NOTE: giving the permissions to update or delete a document, does not mean that this record can be read too. The permission to read is not given implicitly by the system. You have to give it explicitly. As the matter of fact under certain conditions trying to update (or delete) a record without having the permission to read it result in an error.
Navigate documents' links

(since 1.0.0-M3)

It's now possible to navigate links entering or leaving an originating document through the plugin engine.This API replace the old one to extract the links informations and will be enhanced with additional functionalities in next release.

As an example consider a blog posts and comments structure where we have a posts collection where a document can be linked to multiple documents in a comments collection.Have a look at the snippet below:

http().get(function(req){
    var collectionName = req.queryString.postCollection[0];
    var id = req.queryString.postId[0];
    var linksObject = {linkName:'comment',linkDir:'to'};
    if(req.queryString.where){
    	linksObject.where = req.queryString.where[0]
    	 if(req.queryString.params){
    	    	linksObject.params = req.queryString.params 
    	    }
    }
   
    var result = Box.Documents.Links.find(collectionName,id,{links:linksObject})
    if(result){
    	return {status: 200,content:result};
    }
});

In the plugin we extract the collectionName and the id of the post we want to get the related comments.The API call is

Box.Documents.Links.find(collectionName,postId,{links:linksObject})

It accepts three parameters:

    collectionName which contains the name of the collection of the document we are starting from
    id which contains the id of the originating document
    an additional object with a property links

This third parameter has a single mandatory property called linkName that contains the name of the label of the link we want to query.

It can also contain a linkDir property (defaulted to the value to) that represents the direction of the link we want to navigate.Additionally, in the links object all the pagination and query criteria params are accepted.
Handling Links

The plugin engine supports APIs to manage links. However some operations may appear counter intuitive because the Link API is a wrapper around the "Edge" feature of OrientDB.

In the first place, let's recap how links work:

Links allow to connect documents, files and users (since 0.9.4) to each other. They are similar to the relations in a relational database. Of course there are differences between relations and links. First of all, links have versus, secondly they have a name.

Links are implemented using the graph capabilities of OrientDB that is the database engine embedded in BaasBox.

As an example please see the code aside.

                             customer
Document A          (out) -------------> (in)   Document B
Invoices										Customers

                               item
Document A     		(out) -------------> (in)	Document C
Invoices              							Products

Basically you can imagine documents and files like nodes in a graph. Each of them is a node that can be connected with others. Nodes are connected by links (or edges). Links have a versus, a label, and a source/destination pair of nodes. For further information on graph databases, nodes, links and how these are managed by OrientDB, please see the official OrientDB WIKI site

You can query links by name and/or use filters to select linked documents (or file). At the moment it is possible to execute query only on links, there are not APIs to traverse them or to query linked documents from a given one.
Creation

To create a link between two objects (documents or file):

            var link=Box.Links.save({
                sourceId: invoiceId,
                destId: productId,
                label: "invoiceItem"
            });

Where:

    sourceId: is the BaasBox ID of the first object (out in the above example)
    destid: is the BaasBox ID of the second object (in in the above example)
    label: the label of the link.

Please note that you can have as many links as you want between two documents or files even with the same label.

To create a link, a user has to have at least the read permission on both objects to link.

Note: links, like documents and files, have ID too.

    Warning: there is a known issue that causes a server error if, inside a transaction, you create a link where one of the two nodes involved has been created inside the same transaction.

Update

BaasBox does not allow to update a link
Query

	var links=Box.Links.find({
 		   where:"label='invoiceItem'"
	   });
	Box.log(links);

To filter for a specific source object:

    var invoiceId = "......";
	var links=Box.Links.find({
 		   where:"label='invoiceItem' and out.id=?",
		   params:[invoiceId]
	   });
	Box.log(links);

    Warning: there is a known issue that causes a server error if, inside a transaction, you create a link and then query for it.

Delete

    Box.Links.remove(id);

Where id is the link ID to remove.
Handling Users

You can also manage user sessions (since 1.0.0-M3)
Create a new user

 Box.Users.create(
                "john_doe",  //the username
                "a_very_hard_to_guess_password",  //the password
                "registered",   //the user role, is a string: "administrator","registered".....
                {       
                   //profile sections 
                   visibleByTheUser:{},          //data visible only by the user himself and admins
                   visibleByFriends:{},          //data visible only by their "friends"
                   visibleByRegisteredUsers:{},  //data visible by all the registered users
                   visibleByAnonymousUsers:{}    //data visible by anonymous caller
                }
                ,id: "user unique id"                 // since v.0.9.4 - OPTIONAL! Useful during ETL procedures
            );

NOTE: you can create new user only in admin context

NOTE 2: if the id field is omitted, then BaasBox will assign a unique ID. These IDs can be used with the Link API (since v.0.9.4).
Query

To get an object representing the user who calls the endpoint:

var user=Box.Users.me();
Box.log(user);

Output is:

{
    "user": {
        "name": "user1",
        "status": "ACTIVE",
        "roles": [{
            "name": "registered",
            "isrole": true
        }]
    },
    "visibleByAnonymousUsers": {},
    "visibleByTheUser": {},
    "visibleByFriends": {},
    "visibleByRegisteredUsers": {
        "_social": {}
    },
    "signUpDate": "2014-12-05T12:03:14.203+0100",
    "generated_username": false
}

To query the entire users-namespace:

Box.Users.find(parameters)
```
Where:
+ parameters: an object that has pairs of key/values that define query criteria

Returns an array of users.

```javascript
var users = Box.Users.find({where:"user.name like 'john%'");
```
Queries are executed with the privileges and permissions of the user who calls the API

##### Update
To update the current user profile:
```Javascript
Box.Users.save({
  visibleByTheUser:{...} ,
  visibleByAnonymousUsers:{....},
  visibleByRegisteredUsers:{....},
  visibleByTheUser:{....}    
});
```

or

```Javascript
var me = Box.Users.me();
me.visibleByTheUser={privateAddress:"...."};
Box.Users.save(me);
```

_NOTE_: ALL the profile sections are updated by this command. This means that if one of the profile section is missing, a _null_ value is stored and all previous data associated to that section is lost.
```Javascript
Box.Users.save({});
```
Deletes all profile data associated to the current user.

_NOTE2_: the parameter object of the Box.Users.save() API is not the same object returned by the Box.Users.find() function. The save() API ignores the "roles" and the "user" fields. To change roles, suspend/activate users, change their usernames, you must use specific APIs.

##### Drop User
(since v.1.0.0-M3)
Administrators will be able to drop a user by its username.
```javascript
Box.Users.remove("username_to_delete");
```
It returns __true__ in case of successful operation

##### Change Role
(Since v.0.9.2)

Administrators can update any user role too (since v.0.9.2):
```Javascript
    Box.runAsAdmin(function(){
        Box.Users.save({
            visibleByTheUser:{...} ,
            role:"administrator",
            username:"user1"
        });
    });
```

To change the role of the current user:
```Javascript
var me = Box.Users.me();
me.username=me.user.namename;
me.role="new_role":
Box.runAsAdmin(function(){
        Box.Users.save(me);
    });
```

##### Change Password
(Since v.0.9.2)

````Javascript
Box.Users.changePassword(<username>,<new_password>);

This API cannot be executed within a transaction.

It always returns null and it raises an exception in case of problem (non-existent user, there is an open transaction)

To change the password of the current user:

Box.Users.changePassword(context.userName,"new_terrific_unguessable_password");

To change the password of a user:

Box.runAsAdmin(function(){
        Box.Users.changePassword("user1","new_terrific_unguessable_password");
    });

    WARNING: after invoking the changePassword() API, the database connection in no longer available! You can still operate as admin using the runAsAdmin() API.

Change Username

(Since v.0.9.2)

Box.Users.changeUsername(<username>,<new_username>);

This API cannot be executed within a transaction.

It always returns null and it raises an exception in case of problem (non-existent user, there is an open transaction)

To change the username of the current user:

Box.Users.changeUsername(context.userName,"new_username");

To change the username of a user:

Box.runAsAdmin(function(){
        Box.Users.changeUsername("user1","user2");
    });

    WARNING: after invoking the changeUsername() API, the database connection in no longer available! You can still operate as admin using the runAsAdmin() API.

Transactions

It is possible to execute multiple statement against the database in a transaction:

These are the pretty self explanatory APIs.

Box.DB.beginTransaction();
var insideTransactionBlock = Box.DB.isInTransaction();
Box.DB.commit();
Box.DB.rollback();

Or you can wrap a transactional code block in a function:

var result = Box.DB.runInTransaction(function(ABORT){
  // code to execute transactionally
  return ABORT; //return ABORT or throw an exception to rollback your transaction or any other value to commit. 
});

Handling Sessions

(since 1.0.0-M3)
Get the actual Session object

var actual_session = Box.Sessions.getCurrent();

Returns null if no session is available into the current context (for example the plugin was called without session token, or using basic authentication)

A Session object has the following format:

{
      "X-BAASBOX-APPCODE": "<...the appcode of this specific BaasBox server...>",
      "X-BB-SESSION": "9b797c1d-9f54-43fc-954b-02163e9ec99c", //the session token
      "USERNAME": "<username>",
      "EXPIRE_TIME": 1439393466176 //the expiration date in EPOC format
    }

Note that the EXPIRE_TIME field changes anytime the token is used, accordingly with the session_tokens.timeout setting.
Get all the active sessions of a specific user

Only administrators can call this API.

var user_sessions = Box.Sessions.find("user1");

Revoke a Session Token

Only administrators can revoke a Session Token.

var the_token = "9b797c1d-9f54-43fc-954b-02163e9ec99c";
Box.Sessions.revoke(the_token);

The session will remain valid through all the plugin execution.
Revoke all sessions of a given user

Box.Sessions.revokeAll("user1"));

Create a Session object

In order to create a Session object, you need to know the username and the password of the of the user.

var session = Box.Sessions.create("user1","password"));

This API is useful when you want to implement your own login/signup procedure. For example:

http().post(function(req){
    var token = Box.runAsAdmin(function(){
        var body = req.body;
        var username = body.username;
        var password = body.password;
        
        /* do other tasks here */
        
        Box.Users.create(
            username,
            password,
            "registered",   //the user role, is a string: "administrator","registered".....
            {       
                //profile sections 
                visibleByTheUser:{},          //data visible only by the user himself and admins
                visibleByFriends:{},          //data visible only by their "friends"
                visibleByRegisteredUsers:{},  //data visible by all the registered users
                visibleByAnonymousUsers:{}    //data visible by anonymous caller
            });
        var session = Box.Sessions.create(username,password);
        return session["X-BB-SESSION"];
    });
    return {status: 200, content:token};    
});

Cache (since 1.0.0-M3)

In version 1.0.0 a new cache mechanism has been implemented inside Baasbox's Plugin Engine: this will allow developers to store and retreive non sensitive data without the need to store them into a specific collection.The Cache implementation has two main scopes: a User scope which is visible only for the authenticated user (you can imagine that as a Session) and an App scope where everyone can access.User scope is the default selected if not specified otherwise.

There are three main methods:

Box.Cache.set(key,value,params)

get is used to write a specific value in the specified cache scope (user scope by default).It accepts two parameters: key and value.A Key can be any string that can be used later for referencing the value developer wants to store in the cache, Value can be anything (simple value or object) that will be stored below the key specified. The params parameter can contain two additional parameters:

    scope which can assume the values 'user'(default one) and 'app' and specifies the cache scope in which the value should be stored
    ttl the seconds the value should be persisted in the cache before expiration (default is 3600)

Box.Cache.getOrElse(key,params)

getOrElse is used to restore a value from the cache: a callback can be passed to the method (in the params object) to handle a missing value scenario.The first parameter of the method is the key we want to query while the params object can contain

    scope which can assume the values 'user'(default one) and 'app' and specifies the cache scope in which the value should be stored
    callback a function (which has the original key as only argument) that will be invoked when the cache doesn't contain the key we are asking for

Box.Cache.get(key,cacheScope) 

works exactly as getOrElse but without a callback.This means that if the cache doesn't contains specified key an undefined value is returned to the plugin. The first parameter of the method is the key we want to query while the second is the cacheScope which can assume the values 'user' or 'app'

Box.Cache.remove(key,params)

remove, as the name implies, removes a value from the cache.Nothing happens if the key specified doesn't exists.The params argument contains:

    scope which can assume the values 'user'(default one) and 'app' and specifies the cache scope in which the value should be stored

    Example

Let's have a look at a small example using the Cache API in the Plugin Engine.

http().get(function(req){
    var cacheKey = req.queryString.key;
    var cacheScope= req.queryString.cacheScope || 'app'
    if(!cacheKey){
        return {status:400,content:'key must be specified'}
    }
    var result = Box.Cache.getOrElse(cacheKey,{scope:cacheScope,callback:function(key){
        return {content:{message:'key not found',error:true}}
    }})
    if(result){
    	return {status: 200,content:result};
    }
}).post(function(req){
    var cacheScope = req.body.cacheScope || 'app'
    var cacheKey = req.body.key;
    var cacheValue = req.body.value;
    if(!cacheKey || !cacheValue) {
        return {status:400,content:'key and value must be specified'}
    }else{
        Box.Cache.set(cacheKey,cacheValue,{scope:cacheScope});
        return {status: 200};    
    }
    
}).delete(function(req){
    var cacheScope = req.queryString.cacheScope || 'app';
    var cacheKey = req.queryString.key;
    if(!cacheKey) {
        return {status:400,content:'key must be specified'}
    }else{
        Box.Cache.remove(cacheKey,{scope:cacheScope});
        return {status: 200};    
    };
});

In the snippet above we have a plugin that handles the GET,POST and DELETE method.

    The GET accepts two params from the queryString: cacheScope and key. Then it invokes the getOrElse method with provided params and additionally adds a callback to handle the unexistent value.

    The POST method handles a cache write by parsing the body of the request and invoking the set method.

    The DELETE method gets the scope and the key from the query string and invokes the remove method.

Push Notifications

You can send push notifications within a script:

Box.Push.send(username,params,[apps[]]);
or
Box.Push.send(usernames[],params,[apps[]]);

Where

    username is a single string representing the username of the recipient of the message
    usernames is an array of usernames
    params is an object containing the parameters for the push message (please see documentation about Push notifications)
    apps is an optional array of integers representing the app number to send the message (BaasBox supports up to three apps, please see the doc for further info). App n.1 is the default one.

Box.Push.send(
      ["user1","user2"],
      {
        message:"Hello World!",
        custom: {data:2}
       }
      ,[1,2]);

Admin

Some APIs to create collections or drop them require you to be an administrator. But you may want to expose endpoints which do something that is normally not available to other roles. For such cases a special API is exposed:

var result = Box.runAsAdmin(function(){
 // inside this block of code you are an administrator
 var isTrue =Box.isAdmin();
 return 2;
});

Remote Web Services

You can call external APIs using the WS helper.

var result=Box.WS.get("http://date.jsontest.com");
var body_returned=result.body;
if (result.status==200) { //you can test the HTTP status code returned by the remote server
  ...
}

Requests have a timeout set to 5000ms.

To pass parameters in QueryString (for example: http://validate.jsontest.com/?key=value) and to specify a new timeout value (since 1.0.0-M3):

var result=Box.WS.get("http://validate.jsontest.com",
						{
							params:{ //here are the QueryString parameters
								key:'value'
							},
							timeout:10000,
							attempts: 5 //(since v.1.0.0) Default is 1. The number of attempts before to return to the script (if call status is >= 400) or to raise an exception (error contacting the remote server)
						});

NOTE: the timeout parameter does not affect the Connection Idle Timeout (the maximum time the request can stay idle: connection is established but waiting for more data). If you need more flexibility, such as to control the Connection Timeout (the maximum time to wait when connecting to the remote host), you have to use the Java modifiers ws.timeout, ws.timeout.connection, ws.timeout.idle and ws.timeout.request. As documented here.

You can also use post(), put() and delete():

var data_to_send={
  name:"john",
  last_name:"doe"
};
var result = Box.WS.post(
	"http://www.example.com/store_data", 
        data_to_send,
        {
            params:{},
            headers:{"Content-Type":"application/json"}
         }
);//post

IMPORTANT NOTE: if you need to post data using the application/x-www-form-urlencoded content type, you need to do as shown in the following example:

var data_to_send="&name=john&last_name=doe&"; //IMPORTANT: put ALWAYS '&' chars before and after the body when use the application/x-www-form-urlencoded content-type
result=Box.WS.post(
	"http://www.example.com/store_data",
    	data_to_send,
        {
            params:{},
            headers:{"Content-Type":"application/x-www-form-urlencoded"}
        }
    );//post

Local storage

Each plugin has a completely (initially empty) private storage space for persisting informations across invocations, avoiding the need to create an external collection or document, for simple use cases.

You may access it's api through the storage plugin property.

on('install',function(e) {
  // put an object in local storage
  var two = storage.set({value: 2});
  return true;
})

http().get(function(req) {
 // get the content of local storage 
 var st = storage.get();
 return {status: 200, content: st.value};
});

Storage has one more function that let's you implement simple transactional operations, namely the swap function. This is a naive implementation of a simple request counter

http().get(function(req) {
 var x = storage.get();
 x||=0;
 x =storage.set(x+1);
 return {status: 200,content: {count: x}};
});

When the script reaches the line where it tries to increment the counter a concurrent request may have reached the same endpoint, invalidating the whole purpose of the plugin. A better alternative would be to use swap instead. You pass in an updating function as an argument, that receives the current storage content as a parameter and returns the updated content.

http().get(function(req) {
 // no other request can modify the storage during a swap
 
 var newValue = storage.swap(function(currentValue) {
   currentValue||=0;
   var newValue = currentValue+1;
   return newValue;
 });
 
 return {status: 200, content:{count: newValue}};
});

If your use case requires to have the oldContent instead you can replace swap with it's sibling trade. It updates the content, but returns the old value.
Misc functions
Box.DB.isAnId()

To check if a given ID is a valid identifier for a document or a file:

    var ret=Box.DB.isAnId("ae868d93-e354-4777-bf53-2be1928d7c6"); //returns true or false
    return {status: 200,content:ret};    

Box.DB.select()

(Since v.0.9.4)

Execute a select statement against the database:

    var ret=Box.DB.select("from my_collection where last_name = ?",["smith"]); 
    // or...
    ret=Box.DB.select("first_name, age from my_collection where last_name = ?",["smith"]); 
    return {status: 200,content:ret};    

You can execute any SELECT statement allowed by OrientDB.

DB.select() API support the OrientDB fetchPlan parameter. For more info, please see http://orientdb.com/docs/1.7.8/orientdb.wiki/Fetching-Strategies.html#format

Box.DB.select("first_name, age from my_collection where last_name = ?",["smith"],{
        fetchPlan:"_audit:2"
    });

NOTE: the "select" keyword is missing from the statement
Box.DB.exec()

(Since v.0.9.4)

Execute any arbitrary statement against the database:

    Box.DB.exec("create index names_collection.lastname notunique"); 
    Box.DB.exec("update names_collection set age=age+1"); 

    WARNING: using this function you can alter the DB schema and stop BaasBox from working properly. Use it at_your_own_risk.

###Log You may need to log information about your running script. You can see those logs directly in the console. To log something from your script you can use:

Box.log('my message');
Box.log(myVeryCoolJsonObject);
//---since v.0.9.2 ---
Box.log("This is the object",obj);
var i=3;
Box.log("There are %d records",i);

NOTE 2: Remember to enable console logging
Share code between plugins

Plugins can behave as libraries exposing reusable functions to other scripts that you install in BaasBox.

Suppose you have a wonderful function that you want to reuse accross all the other plugins that you have created in 'mylibrary.shared'.

//mylibrary.shared

var wonderful = function(x) {
  return 'Wonderful '+x;
}

//you can expose wonderful
//using the exports object
exports.wonderful = wonderful;

Than from any other plugin you can reuse the exposed function:

//myother.plugin
var lib = require('mylibrary.shared');

http().get(function(req) {
  return {status: 200,content: lib.wonderful('Ok')};
});

exports object can also be completely replaced with your own javascript object like in:

exports = {x:2,getX: function(x){ return this.x+1;})};

###Underscore.js support You can use the Underscore.js library inside your scripts. To do so just include the following line on top of your script:

var _=require('baasbox.underscore');

Example:

var _=require('baasbox.underscore');
http().get(function(req){
    obj1={"key":"value"};
    obj2={"key2":"value2","key":2};
    obj1=_.extend(obj1,obj2);
    return {status: 200,content:obj1};    
});

###Moment.js support To manipulate and format dates and timestamps you can use Moment.js,

var moment=require('baasbox.moment');

http().get(function(req){
    return {status: 200,content: moment().format()};    
});

Use cases
Protecting endpoints

Plugins expose endpoints that can be called even without authentication. To ensure, for example, that the caller is a registered user:

http().post(function(req){
    var me=null;
    try {
        me=Box.Users.me();
    } catch (e){
      return {status:401,content:"Are you using this endpoint without authentication?"}  
    }
    ....
    ....
    return {status:200}

To check if it is an administrator:

http().post(function(req){
  if (!Box.isAdmin()) return {status:401,content:"You are not an administrator"};
  ...
  ...
  return {status:200};
}

