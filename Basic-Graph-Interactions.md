# Initialization

```
> sbt server/console
server> import bmeg.gaea.titan.Titan
server> import gremlin.scala._
server> val graph = Titan.connect(Titan.configuration(Map[String, String]()))
```
```
# Find how many patients have TP53 mutations
server> graph.V.hasLabel("feature").has(Key[String]("symbol"), "TP53").in("inFeature").out("effectOf").out("tumorSample").out("sampleOf").toList.size
```