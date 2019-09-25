# Getting authentication running

Resources: [ianlondon.com](https://ianlondon.github.io/blog/mongodb-auth/) (tut), [docs.mongodb.com](https://docs.mongodb.com/manual/tutorial/enable-authentication/)

- create Admin-Role user

```Mongo
use admin
db.createUser(
  {
    user: "myUserAdmin",
    pwd: "abc123",
    roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
  }
)
```

- enable authentication in MongoDB config file `/etc/mongod.conf`

```
# network interfaces
net:
  port: 27017
#  bindIp: 127.0.0.1  <- comment out this line

[...]

security:
  authorization: 'enabled'
```

- restart service

```
sudo service mongod restart
```

- authenticated login

`$ mongo --port 27017 -u [username] -p [pw] --authenticationDatabase "admin"`