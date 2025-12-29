>[!NOTE]
> Unless you know what you're doing and have used Docker for, it is recommended that you use Local GPSS in `cli` mode and run it only when you need it.


Starting with Local GPSS 2.0, a [Dockerfile](https://github.com/FlagBrew/local-gpss/blob/master/Dockerfile) is now provided for running Local GPSS in Docker.

You will need to volume mount the config.json, as the interactive wizard will not work in Docker.

An example config.json can be seen below

```json
{
  "fancy_screen": false,
  "database": {
    "db_type": "sqlite",
    "connection_string": "file:local-gpss.db?cache=shared\u0026_pragma=foreign_keys(1)"
  },
  "http": {
    "port": 8080,
    "listening_addr": "0.0.0.0"
  },
  "misc": {
    "recheck_legality": false,
    "migrate_original_db": false,
    "download_original_db": false
  }
}
```

An explanation of each option is as followed:

- fancy_screen: leave this to false, it is used in cli mode to use the new fancy display in cli mode
- database.db_type: the type of the database to use, this can be `sqlite`, `mysql` or `postgres`
- database.connection_string: this is the connection string that is used to connect to the database
  - For Sqlite, you can use something like `file:local-gpss.db?cache=shared\u0026_pragma=foreign_keys(1)` (You can change `local-gpss.db` to whatever you want your sqlite db file called, useful if you want to volume mount it as a different name
  - For mysql, your connection string should follow the format of `username:password@<protocol>(host:port)/db-name`
    - typically you should be fine to use `tcp` as the protocol (don't include the `<>` brackets)
  - For postgres, your connection string should follow the format of `postgres://username:password@host:port/db-name`
    - The password must be URL encoded, you can use [this site](https://meyerweb.com/eric/tools/dencoder/) for encoding
- http.port: The port Local GPSS listens on
- http.listening_addr: The address listens on, for Docker this could be 127.0.0.1, though if it doesn't properly work, you'll need to change it to 0.0.0.0
- misc.recheck_legality: If this is set to true and migrate_original_db is set to true as well, it will re-run the old database (called `gpss.db` through the latest version of PkHeX legality checks, this is a heavy operation and will take some time)
- misc.migrate_original_db: If this is set to true, it will look for the `gpss.db` within the directory the app is running in, and if it is found, it will begin migrating to the new database, if it isn't found, it will log a warning to the screen (if download_original_db is set to false)
- misc.download_original_db: If this is set to true and migrate_original_db is set to true (and there's no `gpss.db` in the local directory) it will download the `gpss.db` from the original release and convert it to the new format and then delete it from disk.