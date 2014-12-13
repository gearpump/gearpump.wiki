###How to Build
  ```bash
  ## Build Gearpump
  sbt clean publishLocal pack
  ```
  This will generate scripts under `core/target/pack/bin`, `examples/target/pack/bin` and `rest/target/pack/bin`.

###How to test
  ```bash
  ## Build Gearpump
  sbt clean jacoco:cover
  ```
  This will generate test coverage reports for each component under its `target/jacoco/html/index.html`.

##How to Package for distribution
  ```bash
  ## Package Gearpump
  sbt clean pack-archive
  ```
  This will produce `target/gearpump${version}.tar.gz` which contains the `./bin` and `./lib` files.

##How to Install to /usr/local
  ```bash
  ## Run Build step above
  cd target/pack
  sudo make install PREFIX="/usr/local"
  ```
  This will install scripts to run local, master or shell to `/usr/local/bin` and jars to `/usr/local/lib`.


###Local Mode

1. Start Local Cluster in same process
  ```bash
  ## By default, it will create 4 workers
  ./target/pack/bin/local -port 3000
  ```

2. Start an Example

   * Run WordCount example
  ```bash
  ./target/pack/bin/gear app -jar ./examples/wordcount/target/pack/lib/gearpump-examples-wordcount-0.2-SNAPSHOT.jar org.apache.gearpump.streaming.examples.wordcount.WordCount -master 127.0.0.1:3000
  ```

  * Run SOL example
  ```bash
  ./target/pack/bin/gear app -jar ./examples/sol/target/pack/lib/gearpump-examples-sol-0.2-SNAPSHOT.jar org.apache.gearpump.streaming.examples.sol.SOL -master 127.0.0.1:3000
  ```

  * Run Fsio example
  ```bash
  ./target/pack/bin/gear app -jar ./examples/fsio/target/pack/lib/gearpump-examples-fsio-0.2-SNAPSHOT.jar org.apache.gearpump.streaming.examples.fsio.SequenceFileIO -master 127.0.0.1:3000 -input <input> -output <output>
  ```

  * Run KafkaWordCount example             
    Please follow the step-by-step guide [here](https://github.com/intel-hadoop/gearpump/blob/master/examples/kafka/README.md)




###Cluster Mode

1. modify `core/src/main/resources/reference.conf` and set "gearpump.cluster.masters" to a list of master nodes before build.

  ```
  gearpump {
   ...
    cluster {
      masters = ["node1:3000"]
    }
  }
  ```

2. [Build a package](#how-to-package-for-distribution) and distribute it to all nodes.
  
3. On node1, Start Master
  ```bash
  ## on node1
  bin/master -ip node1 -port 3000
  ```

4. On any machine, Start workers. You can start multiple workers on same on different machines. Worker will read the master location information "gearpump.cluster.masters" from `reference.conf`.

  ```bash
  bin/worker
  ```
  
5. Distribute the application jar to the client node, then start a Client Example
  ```bash
  ## Run WordCount example
  bin/gear app -jar application/jar/path/gearmp-examples-wordcount-0.2-SNAPSHOT.jar org.apache.gearpump.streaming.examples.wordcount.WordCount -master 127.0.0.1:3000