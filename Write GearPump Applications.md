1. Extend `ParseArguments` and `Starter`, which provide boilerplates for parsing command line arguments, and launch and shutdown applications.

  ```scala
  class WordCount extends Starter with ArgumentsParser {
  }
  ```

2. Override `options` value and define an array of command line arguments to parse.

  ```scala
  override val options: Array[(String, CLIOption[Any])] = Array(
      "master" -> CLIOption[String]("<host1:port1,host2:port2,host3:port3>", required = true),
      "split" -> CLIOption[Int]("<how many split tasks>", required = false, defaultValue = Some(4)),
      "sum" -> CLIOption[Int]("<how many sum tasks>", required = false, defaultValue = Some(4)),
      "runseconds"-> CLIOption[Int]("<how long to run this example>", required = false, defaultValue = Some(60))
      )
  ```
  We want application users to pass in masters' hosts and ports, the parallelism of split and sum tasks, and how long to run the example. We also specify whether an option is `required` and provide `defaultValue` for some arguments.

3. Override `application` method and define a topology

  ```scala
  override def application(config: ParseResult) : AppDescription = {
    val splitNum = config.getInt("split")
    val sumNum = config.getInt("sum")
    val appConfig = Configs(Configs.SYSTEM_DEFAULT_CONFIG)
    val partitioner = new HashPartitioner()
    val split = TaskDescription(classOf[Split].getCanonicalName, splitNum)
    val sum = TaskDescription(classOf[Sum].getCanonicalName, sumNum)
    val app = AppDescription("wordCount", classOf[AppMaster].getCanonicalName, appConfig, Graph(split ~ partitioner ~> sum))
    app
  }
  ```
  Given the parsed result, we'll weave a topology through DAG API and return an `AppDescription` to submit.