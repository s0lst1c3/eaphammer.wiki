You can use search filters to narrow the output of the `--list` flag and to delete multiple users using the `--delete` flag.

Filter options for `--list` and `--delete`:

* **--by-phase PHASE** - Filter by phase (1 or 2).
* **--identity-is IDENTITY** - Filter by identity (exact match)
* **--in-identity KEYWORD** - Filter for any identities containing a specified keyword.
* **--methods-any METHODS** - Filter for users that can authenticate using any of the provided methods (comma separated list).
* **--methods-all METHODS** - Filter for users that can authenticate using all of the provided methods (comma separated list).
* **--has-password** - Filter for users that have a password in the database.
* **--has-nt-hash** - Filter for users that have a nt hash in the database.
* **--invert** - Invert the results of the search.