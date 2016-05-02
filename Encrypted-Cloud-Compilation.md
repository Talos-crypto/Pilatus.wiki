> Copied from "Crypto-Sense: Extending and Optimizing the Talos Framework"

As previously mentioned, our cloud application is designed for the [Java EE architecture](http://www.oracle.com/technetwork/java/javaee/overview/index.html). The Cloud is fully implemented in Java and developers can use our precompiled `.war` package in most cases. However, it is also possible to compile the package from source. Either use your favourite IDE or use the provided ANT build file. To build the project with ANT, simply run the shell script `/TalosWebService/buildANT.sh` or run the following commands directly.

``` bash
ant -silent -propertyfile taloswebservice.properties -buildfile taloswebservice.xml
```