> Copied from Crypto-Sense: Extending and Optimizing the Talos Framework

The requires an file as its only input. The file is simply a text file that contains the database description and the desired queries. The description uses a simple and self-evident custom domain specific language, the grammar of which is defined [here](Developer-Tool-Grammar-Specification). The following example gives an overview of the most important aspects of an application description file. Tables and columns that do not have an encryption type annotation will use randomized encryption (RND). The procedures parameters will be the parameters for the final interface and must be valid java in the context of the package which is why we allow the specification of custom imports. The SQL query is specified as a string and can use, additionally to standard SQL syntax, any variables that are defined below the statement. The definitions require a valid SQL datatype, a valid identifier and on the right hand side a string that contains a Java expression that is valid in the context of the package and class and the procedure parameters.

When running the , assuming that no errors were encountered, you will be presented with two different outputs. One is the database setup script, an SQL script that needs to be executed on the DBMS. The other is the java class that contains the new high-level abstraction interface. This needs to be copied into your application.

Example file:

    package "ch.ethz.inf.vs.talsomoduleapp.dbmodel"
    class "TalosModuleSensor"
    import "com.example.some.library"
    import "com.example.another.library"
    database "SensorDataDB"


    table Sensor
        column  nameID      : TEXT  :: DET
        column  name        : TEXT
        column  belongsTo   : TEXT
        column  vendor      : TEXT
        column  description : TEXT
        column  test        : INT   :: OPE

    table Measurement
        column  id          : INT   :: PLN
        column  dataType    : TEXT  :: DET OPE
        column  sensorID    : TEXT  :: DET
        column  timeStamp   : TEXT
        column  Ndata       : INT   :: DET HOM OPE

    joinable Sensor.nameID Measurement.sensorID
    comparable Sensor.test Measurement.Ndata

    procedure example(ArbitraryJavaType foo) {
        "SELECT * FROM Measurement WHERE  Measurement.Ndata > val;"
        INT val = "foo.getSomeValue()"
    }

    procedure storeMeasurement (SensorMeasurement measure) {
        "INSERT INTO Measurement VALUES (0,type,name,ts,data);"
        INT type  = "measure.getdataType()"
        TEXT name = "measure.getBelongsTo.getNameID()"
        TEXT ts   = "measure.getTimeStamp()"
        INT  data = "measure.getNdata()"
    }