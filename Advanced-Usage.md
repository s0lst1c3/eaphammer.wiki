Aside from `--identity`, `--password`, and `--nt-hash`, you probably won't need to use these options except for rare edge cases. However, they are there if you need them.

Options for adding a user to database:

* **--identity IDENTITY** - The username for the user you wish to add.
* **--password PASSWORD** - Specify the user's password. You should probably specify a password for your user unless you are specifying an nt password hash.
* **--nt-hash NT_HASH** - Specify the nt hash of the user's password. You should probably specify the nt hash for your user unless you are specifying a password instead.
* **--methods METHODS** - Leave this as the default unless you really know what you are doing. A comma seperated list of the authentication methods that should be used when the user attempts to connect. EAPHammer will attempt to use each of these methods one by one until the victim accepts one.
* **--phase {1,2}** - You should probably leave this as the default.