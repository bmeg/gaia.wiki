Start the Gaea console and run the migration:

```
> cd gaea
> sbt server/console
server> val graph = bmeg.gaea.titan.TitanMigration.migrate()
```

This will import all the hugo gene names and create the initial indexes.