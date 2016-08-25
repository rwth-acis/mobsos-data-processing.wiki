# MobSOS Data Processing Manual

In this manual, we describe how to get started with MobSOS Data Processing. You will learn how to monitor a node and log data of a service. 

### 1. Get Started
Set up the database. You can find different sql files in the [bin](../blob/master/bin) folder:
* [MySQL](../blob/master/bin/create_database_MySQL.sql) 
* [DB2](../blob/master/bin/create_database_DB2.sql)

After that configure the [property](../blob/master/etc/i5.las2peer.services.monitoring.processing.MonitoringDataProcessingService.properties) file of the service and enter your database credentials.

```INI
databaseTypeInt = 2
databaseUser = exampleuser
databasePassword = examplepass
databaseName = exampledb
databaseHost = localhost
databasePort = 3306
```

### 2. Monitor a Node
Add the `--observer` when you start a las2peer node with the L2pNodeLauncher. For example: 

```Shell
java -cp "lib/*" i5.las2peer.tools.L2pNodeLauncher -p 9010 --observer "startService('i5.las2peer.services.servicePackage.ExampleService@1.0')" interactive
```
*Notice: The node and MobSOS Data Processing have to be in one las2peer network. Otherwise no data will be collected.*

### 3. Monitor a Service
If you want to monitor a service add the following line to the property file of your service:
```ini
monitor = TRUE
```

To publish a monitoring event please use the static **L2pLogger.logEvent(...)** methods. These special events are also written to the log file with log level FINER. This way they don't appear on the console with default levels. Since monitoring requires a las2peer context, it's only possible to log events from inside a L2pThread, which should be usually the case for a las2peer service.
You can use the following line as a template:
```java
L2pLogger.logEvent(Event.SERVICE_CUSTOM_MESSAGE_X, getContext().getMainAgent(), "Provide here some information that can be evaluated");
``` 
For different events just replace X with a different number. There exist a list of [built-in monitoring events](Built-In-Monitoring-Events).
The logged data can be evaluated by the [MobSOS Success Modeling](https://github.com/rwth-acis/mobsos-success-modeling) by an _xml file_ containing the specified success model.



