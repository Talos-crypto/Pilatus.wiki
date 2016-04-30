

In this Tutorial, we show how to set up the cloud properly on Ubuntu. For a quick setup, we provide a bash script, which installs all the required packages, compiles the UDF’s and installs the web service ([/setupWSUbuntu.sh](/setupWSUbuntu.sh)). In the following, we describe the content of this script and the performed steps in more detail.

In a fist step, we install the MySQL server, which serves as a DBMS for the web service. In the installation step, the developer can define the root password for the MySQL server.

``` bash
sudo apt-get install mysql-server 
```

In a next step, we create the database for the mobile application and a user for the web service, which has full access to the created database.

``` bash
echo "CREATE DATABASE $dbname;CREATE USER '$dbuser'@'localhost' IDENTIFIED BY '$dbpwd';GRANT ALL PRIVILEGES ON $dbname.* TO '$dbuser'@'localhost';" >> temp.sql
mysql -uroot -p < temp.sql
rm -f temp.sql
```

Since the web service, requires special functions for computing over encrypted data, we need to install the provided User Defined Functions (UDF) on the database server. In the */UDF* folder a script for compilation and installation is provided. In the following, we show a cutting of the compilation script.

``` bash
sudo apt-get install libssl-dev
gcc -w -g $(mysql_config --cflags) -shared -fPIC  -o CRT_GAMAL_AGR.so CRT_GAMAL_UDF.c  -lcrypto -lssl
sudo mv CRT_GAMAL_AGR.so $MY_SQL_LOC/plugin/CRT_GAMAL_AGR.so
mysql -hlocalhost -uroot -p < createUDF.sql
sudo service mysql restart
```

The UDF’s require the OpenSSL development package to be installed, which can be done via *apt-get*. For compilation gcc is used with the mysql flags contained in the [mysql\_config](mysql_config) file (mysql installation folder). Furthermore, we link the shared libraries from OpenSSL called *crypto* and *sll*. The resulting shared library from the compilation has to be moved to the plugin directory in the mysql installation folder. Finally, we initiate the UDF’s by running the *createUDF.sql* SQL script on the MySQL server and perform a restart.

After successfully installing the MySQL server, we continue with the web service installation. We use the Java EE technology for our cloud side logic. There exist several open source Java EE servers, however, we decided to use GlassFish  for running our cloud application. Since our project depends on Java, we first have to install the latest JDK with apt-get. Afterwards, we download a GlassFish distribution.

``` bash
sudo apt-get install default-jdk
curl -o $LOCAL_PATH/glassfish-4.1.1.zip 'http://download.java.net/glassfish/4.1.1/release/glassfish-4.1.1.zip' 
unzip glassfish-4.1.1.zip
rm -r glassfish-4.1.1.zip
```

We provide a predefined configuration file (folder: defaultserver), which must be copied to the [/glassfish4/glassfish/domains/domain1/config](/glassfish4/glassfish/domains/domain1/config) directory Additionally, we need to copy the web application properties [/TalosWebService/talos.properties](/TalosWebService/talos.properties) and the JDBC driver [/defaultserver/mysql-connector-java-5.1.34-bin.jar](/defaultserver/mysql-connector-java-5.1.34-bin.jar). After theses steps, the GlassFish server is configured for our cloud application.

``` bash

cp -f $LOCAL_PATH/defaultserver/domain.xml $LOCAL_PATH/glassfish4/glassfish/domains/domain1/config 
cp -f $LOCAL_PATH/defaultserver/mysql-connector-java-5.1.34-bin.jar $LOCAL_PATH/glassfish4/glassfish/domains/domain1/lib
cp -f $LOCAL_PATH/TalosWebService/talos.properties $LOCAL_PATH/glassfish4/glassfish/domains/domain1/config
```

To this end, we have a configured web service. Next, we create a self-signed certificate for supporting HTTPS and add it to the keystore of the GlassFish server. This can be done with the *keygen* tool provided by the JDK. We move to the [/config](/config) folder and generate a certificate. Note, in the name section the DNS entry of the sever should be added. After creating the certificate the *talos.cer* public key should be added to the mobile application such that it can validate the requests.

``` bash
CUR_KEYSTORE_PATH=$LOCAL_PATH/glassfish4/glassfish/domains/domain1/config
keytool -genkey -alias talos -validity 1000 -keyalg RSA -keysize 2048 -storepass changeit -keystore $CUR_KEYSTORE_PATH/keystore.jks
keytool -export -keystore $CUR_KEYSTORE_PATH/keystore.jks -storepass changeit -alias talos -file talos.cer
keytool -import -v -trustcacerts -alias talos -file talos.cer -storepass changeit -keystore $CUR_KEYSTORE_PATH/cacerts.jks
```

In a final step, we deploy the cloud application. Before deploying the application, we must cofigure the database connection pool for the previously created database user. First, we run the GlassFish server, proceeded by the configuration calls. For running commands on GlassFish either the shell command [/glassfish4/bin/asadmin](/glassfish4/bin/asadmin) or the admin web interface running on <localhost:4848> can be used. Finally, we can deploy the cloud application in form of a precompiled .war file.

``` bash
GF_CMD=$LOCAL_PATH/glassfish4/bin/asadmin
$GF_CMD start-domain
DB_URL="jdbc:mysql://localhost:3306/$dbname"
$GF_CMD --user admin set domain.resources.jdbc-connection-pool.TalosPool.property.user=$dbuser 
$GF_CMD --user admin set domain.resources.jdbc-connection-pool.TalosPool.property.password=$dbpwd 
$GF_CMD --user admin set domain.resources.jdbc-connection-pool.TalosPool.property.URL=$DB_URL
$GF_CMD --user admin deploy $LOCAL_PATH/TalosWebService/TalosWS.war
```

For stoping/starting the GlassFish server and changing the admin password the following commands are important:

-   ./asadmin start-domain

-   ./asadmin stop-domain

-   ./asadmin –user admin change-admin-password

In order to complete the installation, the developer has to edit the *googleAuthServerID* field in the [/glassfish4/glassfish/domains/domain1/config/talos.properties](/glassfish4/glassfish/domains/domain1/config/talos.properties) file. The filed is needed for authenticating the client with Google Sign-In. The key is provided by Google in the configuration (Google Developer Console). The cloud is now ready for operation. Note that also multiple applications can be supported by adding new database connection pools for each application.
