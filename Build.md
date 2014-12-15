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

###How to Package for distribution
  ```bash
  ## Package Gearpump
  sbt clean pack-archive
  ```
  This will produce `target/gearpump-$VERSION.tar.gz` which contains the `./bin` and `./lib` files.

###How to Install to /usr/local
  ```bash
  ## Run Build step above
  cd target/pack
  sudo make install PREFIX="/usr/local"
  ```
  This will install scripts to run local, master or shell to `/usr/local/bin` and jars to `/usr/local/lib`.