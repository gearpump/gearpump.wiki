###How to Build
  ```bash
  ## Build Gearpump
  sbt clean publishLocal pack
  ```
  This will generate package folder under target/pack/

###How to test
  ```bash
  ## Build Gearpump
  sbt clean test
  ```

###How to Package for distribution
  ```bash
  ## Package Gearpump
  sbt assembly clean packArchive
  ```
  This will produce `target/gearpump-$VERSION.tar.gz` which contains the `./bin` and `./lib` files.

###How to Install to /usr/local
  ```bash
  ## Run Build step above
  cd target/pack
  sudo make install PREFIX="/usr/local"
  ```
  This will install scripts to run local, master or shell to `/usr/local/bin` and jars to `/usr/local/lib`.