EAPHammer's database is really just an interface to hostapd's eap\_user file. 

For most use cases, just stick with the [IX.1 - Basic Usage](IX.-EAPHammer-User-Database#ix1---basic-usage) section found below.

## IX.1 - Basic Usage

### IX.1.a - Listing Users

To list entries in the database, use the `--list` flag as shown below:

```
./ehdb --list
```

You can also filter for users that match specific attributes. Please see [IX.1.e - Search Filters](IX.-EAPHammer-User-Database#ix1e---search-filters) for additional information.

### IX.1.b - Adding Users

At minimum, each user that you add to the database needs to have the following attributes:

 - Identity (RADIUS jardon. A fancy way of saying "username")
 - Password OR nt password hash

To add an identity and password to the database:

```
./ehdb --add \
	--identity USERNAME \
	--password Passw0rd!
```

To add an identity and NT password hash to the database:

```
./ehdb --add \
	--identity USERNAME2 \
	--nt-hash ea66bb09dd4806402e54797e3bb10231
```

There are other attributes that you can specify as well (see [IX.2 - Advanced Usage](IX.-EAPHammer-User-Database#ix2---advanced-usage)). However, the default attributes will work in the vast majority of situations, so try not to worry about those unless you absolutely have to.

### IX.1.c - Deleting Users

To remove an identity from the database:

```
./ehdb --delete \
	--identity-is USERNAME
```

To remove all identities from the datbase:

```
./ehdb --delete \
	--delete-all
```

You can also delete multiple users at once by using search filters. Please see [IX.1.e - Search Filters](IX.-EAPHammer-User-Database#ix1e---search-filters) for additional information.

### IX.1.d - Updating Users

To update a user's password (or other attribute), just use the `--add` flag. The existing user entry will be updated to reflect your modifications.

### IX.1.e - Search Filters

You can use search filters to narrow the output of the `--list` flag and to delete multiple users using the `--delete` flag.

Filter options for `--list` and `--delete`:

 - __--by-phase PHASE__ - Filter by phase (1 or 2).
 - __--identity-is IDENTITY__ - Filter by identity (exact match)
 - __--in-identity KEYWORD__ - Filter for any identities containing a specified keyword.
 - __--methods-any METHODS__ - Filter for users that can authenticate using any of the provided methods (comma separated list).
 - __--methods-all METHODS__ - Filter for users that can authenticate using all of the provided methods (comma separated list).
 - __--has-password__ - Filter for users that have a password in the database.
 - __--has-nt-hash__ - Filter for users that have a nt hash in the database.
 - __--invert__ - Invert the results of the search.

## IX.2 - Advanced Usage

Aside from `--identity`, `--password`, and `--nt-hash`, you probably won't need to use these options except for rare edge cases. However, they are there if you need them.

Options for adding a user to database:

 - __--identity IDENTITY__ - The username for the user you wish to add.
 - __--password PASSWORD__ - Specify the user's password. You should probably specify a password for your user unless you are specifying an nt password hash.
 - __--nt-hash NT\_HASH__ - Specify the nt hash of the user's password. You should probably specify the nt hash for your user unless you are specifying a password instead.
 - __--methods METHODS__ - Leave this as the default unless you really know what you are doing. A comma seperated list of the authentication methods that should be used when the user attempts to connect. EAPHammer will attempt to use each of these methods one by one until the victim accepts one.
 - __--phase {1,2}__ - You should probably leave this as the default.
