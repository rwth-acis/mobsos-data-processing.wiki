# MobSOS Data Processing Manual

In this manual, we describe how to get started with MobSOS Data Processing. You will learn how to monitor a node and log data of a service. 

### 1. Monitor a Node
Add the `--observer` when you start a las2peer node with the L2pNodeLauncher. For example: 

```Shell
java -cp "lib/*" i5.las2peer.tools.L2pNodeLauncher -p 9010 --observer "startService('i5.las2peer.services.servicePackage.ExampleService@1.0')" interactive
```
*Notice: The node and MobSOS Data Processing have to be in one las2peer network. Otherwise no data will be collected.*

### 2. Monitor a Service
To publish a monitoring event please use the **Context.get().monitorEvent(...)** methods. These special events are also written into a separate log file, so that they are distinguishable from the standard logs.

_Choose the monitoring over the local logging whenever you can, so that you enable rich analytics for your application._

You can use the following line as a template:
```java
Context.get().monitorEvent(MonitoringEvent.SERVICE_CUSTOM_MESSAGE_X, "Provide here some information that can be evaluated");
```
For different events just replace X with a different number. There exists a list of [built-in monitoring events](Built-In-Monitoring-Events).
The logged data can be evaluated by the [MobSOS Success Modeling](https://github.com/rwth-acis/mobsos-success-modeling) by an _xml file_ containing the specified success model.

For more information see the [las2peer Wiki](https://github.com/rwth-acis/las2peer-Template-Project/wiki/API%3A-Logging-and-Monitoring)



