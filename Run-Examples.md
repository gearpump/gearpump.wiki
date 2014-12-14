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

  * [Run Fsio example](https://github.com/intel-hadoop/gearpump/tree/master/examples/fsio)

  * [Run KafkaWordCount example](https://github.com/intel-hadoop/gearpump/blob/master/examples/kafka/README.md)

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
  ```

###Master HA

We allow to start master on multiple nodes. For example, if we start master on 5 nodes, then we can at most tolerate 2 master nodes failure. 

1. modify `core/src/main/resources/reference.conf` and set "gearpump.cluster.masters" to a list of master nodes.

  ```
  gearpump {
   ...
  cluster {
    masters = ["node1:3000", "node2:3000", "node3:3000"]
  }
  }
  ```

2. On node1, node2, node3, Start Master
  ```bash
  ## on node1
  bin/master -ip node1 -port 3000
  
  ## on node2
  bin/master -ip node2 -port 3000
  
  ## on node3
  bin/master -ip node3 -port 3000
  ```  

3. You can kill any node, the master HA will take effect. It can take up to 15 seconds for master node to fail-over. You can change the fail-over timeout time by setting "master.akka.cluster.auto-down-unreachable-after"