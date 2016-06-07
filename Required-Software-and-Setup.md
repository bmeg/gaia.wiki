### Gaea dependencies installation instructions:

1.  Make sure you have JDK. Even if you have Java installed, you might not have JDK (which is a wrapper around JRE).  
`javac -version` will tell you if you have JDK. [Oracle JDK installation notes](https://www.ntu.edu.sg/home/ehchua/programming/howto/JDK_Howto.html).

2.  Install maven if necessary.  
`sudo apt-get install maven`

3.  Install Titan as instructed in the first grey box [here](https://github.com/bmeg/gaea/blob/master/README.md#usage). This assumes you have git set-up on your computer.

4.  [Install sbt, or simple build tool](http://www.scala-sbt.org/0.13/docs/Setup.html).  
Mac installation: [here](http://www.scala-sbt.org/0.13/docs/Installing-sbt-on-Mac.html)  
Linux installation: [here](http://www.scala-sbt.org/0.13/docs/Installing-sbt-on-Linux.html)

Add the following options to the bottom of your `/usr/local/etc/sbtopts`:

```
-J-D-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=9911
-J-XX:-UseConcMarkSweepGC
-J-Xmx4G
```

5.  Install Cassandra.    
```
wget http://apache.mesi.com.ar/cassandra/3.5/apache-cassandra-3.5-bin.tar.gz
tar -xvzf apache-cassandra-3.5-bin.tar.gz
cd apache-cassandra-3.5/
bin/cassandra -f
```
This should print a bunch of lines and then stop.  
Type `ctrl-c` to stop the server for now.  

Open `conf/cassandra.yaml` and set `start_rpc: true` instead of `false`.  
Re-start server:  
`bin/cassandra -f`
  
Keep the server running in a separate terminal window while you proceed to the [next step](https://github.com/bmeg/gaea/wiki/Gaea-Initial-Migration).