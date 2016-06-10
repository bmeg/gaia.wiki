In one terminal window, start Gaea:

```
> cd gaea
> sbt server/run
```

In another, download and untar the [tcga protobuffer data](https://www.synapse.org/#!Synapse:syn6122261) and import it:
```
> tar xzvf tcga-sample-protobuf.tar.gz
> git clone https://github.com/bmeg/importers.git
> cd importers
> ./import-everything --data-path ../sample
```

----------------------------------------------------------------

If you just want to import a small subset of the data (importing everything can take many hours), you can import the protobuf data with the following prefix: `genome.wustl.edu_OV_IlluminaGA_DNASeq.maf`.

```
// From the sample directory move those files into their own directory:
mkdir sample_subset
cp genome.wustl.edu_OV_IlluminaGA_DNASeq.maf* sample_subset

// navigate to importers directory, and then:
./import-everything --data-path ../path/to/sample_subset
```