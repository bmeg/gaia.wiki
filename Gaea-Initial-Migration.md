*  Clone [Gaea](https://github.com/bmeg/gaea) locally, e.g.  
`git clone git@github.com:bmeg/gaea.git` for SSH  
`git clone https://github.com/bmeg/gaea.git` for HTTPS

*  With Cassandra running in a separate window as described in [Required Software and Setup](https://github.com/bmeg/gaea/wiki/Required-Software-and-Setup.md), start the Gaea console and run the migration:

```
cd gaea
sbt server/console
```
You should see a prompt to receive scala/gremlin commands.
```
import bmeg.gaea.titan.Titan
import gremlin.scala._
val graph = bmeg.gaea.titan.TitanMigration.migrate()
```
This will import all the hugo gene names and create the initial indexes.

**Note: Once you have already migrated Titan, you don't need to do another migration. In this case replace above final command with:**  
`val graph = bmeg.gaea.titan.Titan.defaultGraph()`

*  Test out a query:  
`bmeg.gaea.feature.Feature.findSynonym(graph) ("NRPS998")`  
This should return `Option[String] = Some(AASDH)`

**[Note on stopping the server](https://github.com/bmeg/gaea/wiki/Stopping-Server)**

-------------------------------------------------------

If you do not have the latest Gaea version and already migrated Titan:

1. Stop Gaea
2. Stop Cassandra
3. Go to the Cassandra directory
4. `rm -rf ./data/*`  
Then,  
5. Start Cassandra server
6. Start Gaea
7. Migrate Titan