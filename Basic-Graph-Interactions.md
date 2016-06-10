# Initialization

```
> sbt server/console
server> import gaea.titan.Titan
server> import gremlin.scala._
server> val graph = Titan.defaultGraph()
```

Save a vertex as a variable:
```
server> val vertex = graph.V.hasLabel("feature").has(Key[String]("name"), "TP53").in("inFeature").out("effectOf").out("tumorSample").head
vertex: gremlin.scala.Vertex = v[1052880]
```

Check the label of the current vertex:
```
server> vertex.label
res1: String = biosample
```

Check the edges that point out from/in to the vertex:
```
server> vertex.outE.label.toSet
res2: Set[String] = Set(sampleOf)

server> vertex.inE.label.toSet
res3: Set[String] = Set(tumorSample)
```

Find the RNA expression data from a sample:
```
server> import gaea.signature.Signature
import gaea.signature.Signature

server> val expressionVertex = graph.V.hasLabel("feature").has(Key[String]("name"), "TP53").in("inFeature").out("effectOf").out("tumorSample").in("expressionFor").head
vertex: gremlin.scala.Vertex = v[340064]

server> gaea.signature.Signature.dehydrateCoefficients(expressionVertex) ("expressions")
res66: Map[String,Double] = Map(LDLR -> 1.5381, CCL3 -> 3.6333, DDB2 -> 7.5281, IMPDH2 -> 120.016, BSPRY -> 8.9615, BRD2 -> 34.3795, IMP3 -> 32.8712 ...
```

Find how many patients have TP53 mutations:
```
server> graph.V.hasLabel("feature").has(Key[String]("symbol"), "TP53").in("inFeature").out("effectOf").out("tumorSample").out("sampleOf").toList.size
```


Input: N different lists of individual barcodes.
Output: Kaplan-Meier graph of survival scores.

Input: Gene
Output: Pie chart of tissue types for samples with that mutation.

Input: A drug
Output: List of samples and IC/EC50 scores