# publishing to sonatype
* prior to publishing to sonatype you need to get an account on sonatype 
* credentials should then be placed in ~/.sbt/0.13/sonatype.sbt and look like
```    
credentials += Credentials("Sonatype Nexus Repository Manager",
        "oss.sonatype.org",
        "accountname",
        "XXXXX")
```
* you then need to generate a gpg key **gpg --gen-key**
* this will place a public, private key under ~/.sbt/gpg
* see [sonatype commands](https://github.com/xerial/sbt-sonatype#available-commands) for the list of commands
* run **sbt publish-signed** to sign artifacts locally
* run **sbt sonatypeRelease** to promote staged repositories