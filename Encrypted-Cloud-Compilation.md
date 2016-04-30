> Copied from "Crypto-Sense: Extending and Optimizing the Talos Framework"

As previously mentioned, our cloud application is designed for Java EE architecture. The Cloud is fully implemented in Java and in the normal case the developer can use our precompiled `.war` package. However, it is also possible to compile the package from source. Either use your favourite IDE or use the provided ANT build file. For building the project with ANT, simply run the shell script `/TalosWebService/buildANT.sh` or run the following commands directly.

``` bash
ant -silent -propertyfile taloswebservice.properties -buildfile taloswebservice.xml
```