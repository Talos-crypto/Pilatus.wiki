Android Library
---------------

Normally, Android applications are developed with AndroidStudio provided by Google, therefore, we provide a short Tutorial on how to integrate and interact with our client library. Our Android client library is shipped as an Android module, which can be easily included in projects. The IDE uses Gradle for building projects. To include the module, navigate to `settings.gradle` file of your project and add the following lines.

``` bash
include ':app', ':talosmodule'
project(':talosmodule').projectDir=new File(rootProject.projectDir, '/TalosModuleApp/talosmodule')
```

Additionally, the following lines of code must be added to the dependencies section in the [build.gradle] file of your project.

``` bash
compile project(':talosmodule')
```

These lines ensure that the Gradle-Build compiles and includes the module in your project. The DeveloperTool generates the client side code for the API requests and handles the client library calls. However, the developer can also use the client library directly without using the Developer Tool. Therefore, we give a short description of the most important library classes.

#### TalosModuleFactory

The factory is used for creating the essential objects for interacting with client library. A TalosFactory can be created by providing the Application Context of your app.

``` java
TalosModuleFactory factory = new TalosModuleFactory(context);
```

#### TalosServer

The server is an abstract representation of the cloud. A server object, provides an interface for executing API requests on the cloud. To create a server object via the factory, the developer must provide the host address, the host port and the certificate resource id of the cloud.

``` java
TalosServer server = factory.createServer(ip, port, certResource);
```

#### User

A User represents a user of the system, which can be identified. A User can be create with an identification token received from Google Sign-In. A User must be registered on the cloud. The Server object provides a *register* function for registering a client.

``` java
User user = new User(signIn.getIdToken());
boolean success = server.register(user);
```

#### TalosColumn

The column represents a column in the database. Since each column has a different key, the client library needs to know the columns for deriving the keys. For creating a TalosColumn, the name of the column and an identifier for deriving the key should be provided.

``` java
TalosColumn dataColRND = new TalosColumn("data_RND","data_RND");
```

#### TalosValue

A value is an abstract representation for values that should be stored in the cloud. TalosValues can be transformed to Tal

  [settings.gradle]: settings.gradle
  [build.gradle]: build.gradle