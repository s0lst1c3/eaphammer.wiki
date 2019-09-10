At minimum, each user that you add to the database needs to have the following attributes:

* Identity (RADIUS jardon. A fancy way of saying "username")
* Password OR nt password hash
To add an identity and password to the database:
```
./ehdb --add --identity USERNAME --password Passw0rd!
```
To add an identity and NT password hash to the database:
```
./ehdb --add --identity USERNAME --password Passw0rd!
```
There are other attributes that you can specify as well (see [Advanced Usage](Advanced-Usage)). However, the default attributes will work in the vast majority of situations, so try not to worry about those unless you absolutely have to.