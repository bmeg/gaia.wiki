In one terminal window, start Gaea:

```
> cd gaea
> sbt server/run
```

In another, download and untar the [tcga protobuffer data](https://www.synapse.org/#!Synapse:syn2313662/files/) and import it:
```
> tar xzvf tcga-protobuf.tar.gz
> git clone https://github.com/bmeg/importers.git
> cd importers
> ./import-everything --data-path ../sample
```