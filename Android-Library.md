> Copied from "Crypto-Sense: Extending and Optimizing the Talos Framework"

Normally, Android applications are developed with AndroidStudio provided by Google, therefore, we provide a short Tutorial on how to integrate and interact with our client library. Our Android client library is shipped as an Android module, which can be easily included in projects. The IDE uses Gradle for building projects. To include the module, navigate to `settings.gradle` file of your project and add the following lines.

``` bash
include ':app', ':talosmodule'
project(':talosmodule').projectDir=new File(rootProject.projectDir, '/TalosModuleApp/talosmodule')
```

Additionally, the following lines of code must be added to the dependencies section in the `build.gradle` file of your project.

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

A value is an abstract representation for values that should be stored in the cloud. TalosValues can be transformed to TalosCiphers by encrypting them and vice-versa. A TalosValue is created by providing a value such as an integer or a string.

``` java
TalosValue dataVal = TalosValue.createTalosValue(data);
```

#### TalosCipher

A TalosCipher represents the encryption of a TalosValue. TalosCiphers are stored in the cloud.

#### TalosEncryptor

The TalosEncryptor provides an interface for encrypting TalosValues to TalosCiphers with different encryption types. Each encryption function requires a TalosValue and its corresponding TalosColumn as an argument.

``` java
TalosCipher[] ciphers = new TalosCipher[5];
TalosEncryptor encryptor = factory.createTalosEncryptor();
ciphers[0] = encryptor.encryptDET(datatypeVal, datatypeColDET);
ciphers[1] = encryptor.encryptRND(dataVal, dataColRND);
ciphers[2] = encryptor.encryptHOM(dataVal, dataColHOM);
```

#### TalosCommand

A command represents a call to a stored procedure in the cloud. Therefore, a TalosCommand requires the name of the procedure and an array of TalosCiphers as an input. Only TalosCiphers are allowed, as the cloud should not have any plain data. If the developer wants to store a dataitem in plaintext on the cloud, a PlainCipher can be created. A TalosCommand can be executed on the cloud by using the *execute* function of the server object. Since each request should have an identity bound to it, a User object must also be provided.

``` java
ciphers[3] = new PlainCipher(date.toString());
TalosCommand cmd = new TalosCommand("someCommand", ciphers);
TalosCipherResultData encResult = server.execute(user, cmd);
```

#### TalosCipherResultData

The TalosCipherResultData represents a encrypted result of an API request. The result consist of several TalosCipherResultRows (HashMaps mapping column names to TalosCiphers), which can be iterated with an Iterator.

#### TalosDecryptor

The TalosDecryptor is the inverse of a TalosEncryptor and decrypts TalosCiphers to TalosValues. For the decryption functions the TalosCipher, the type of the data (int32, int64, str) and the TalosColumn must be given as an argument.

#### TalosResultSet

The TalosResultSet is the final decrypted result representation of an API request and consist of iterable TalosResultSetRows. The

``` java
TalosDecryptor decryptor = factory.createTalosDecryptor();
ArrayList<TalosResultSetRow> rows = new ArrayList<>();
for(TalosCipherResultRow row : encResult) {
    TalosResultSetRow resrow = new TalosResultSetRow();
    TalosValue resSUM = decryptor.decryptHOM(row.get("CRT_GAMAL_SUM(data_HOM)"), TalosDataType.INT_32, dataColHOM);
    TalosValue resType = decryptor.decryptDET(row.get("datatype_DET"), TalosDataType.STR, datatypeColDET);
    resrow.put("SUM(data)", resSUM);
    resrow.put("datatype", resType);
    rows.add(resrow);
}
TalosResultSet result =  new TalosResultSet(rows);
```