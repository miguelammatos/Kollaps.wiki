# Dynamic experiments

The XML topology description allows for an extra section called **dynamic**.

In this section you can **schedule** changes to occur during the experiment.

You can specify **actions** to be taken on **services**, **links** and **bridges**.

And you can schedule changes to **link** properties.

An example XML topology description with a dynamic section follows:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<experiment boot="Kollaps:1.0">
        <services>
                <service name="dashboard" image="kollaps/dashboard:1.0" supervisor="true" port="8088"/>
                <service name="client1" image="kollaps/iperf3-client:1.0" command="['server', '0', '0']"/>
                <service name="client2" image="kollaps/iperf3-client:1.0" command="['server', '0', '0']"/>
                <service name="client3" image="kollaps/iperf3-client:1.0" command="['server', '0', '0']"/>
                <service name="server" image="kollaps/iperf3-server:1.0" share="false" reuse="false"/>
        </services>
        <bridges>
                <bridge name="s1"/>
                <bridge name="s2"/>
        </bridges>
        <links>
                <link origin="client1" dest="s1" latency="10" upload="100Mbps" 
                	download="100Mbps" network="test_overlay"/>
                <link origin="client2" dest="s1" latency="5" upload="100Mbps" 
                	download="100Mbps" network="test_overlay"/>
                <link origin="client3" dest="s1" latency="5" upload="10Mbps" 
                	download="10Mbps" network="test_overlay"/>
                <link origin="s1" dest="s2" latency="10" upload="50Mbps" 
                	download="50Mbps" network="test_overlay"/>
                <link origin="s2" dest="server" latency="5" upload="100Mbps" 
                	download="100Mbps" network="test_overlay"/>
        </links>
        <dynamic>
                <schedule name="client1" time="0.0" action="join"/>
                <schedule name="client2" time="0.0" action="join"/>>
                <schedule name="client3" time="0.0" action="join"/>
                <schedule name="server"  time="0.0" action="join" amount="3"/>

                <schedule origin="client3" dest="s1" time="10.0" upload="100Mbps"/>

                <schedule origin="client3" dest="s1" time="20.0" upload="10Mbps"/>
                <schedule origin="client2" dest="s1" time="20.0" latency="10"/>
                <schedule origin="s1" dest="client2" time="20.0" latency="10"/>

                <schedule origin="client3" dest="s1" time="30.0" action="leave"/>
                <schedule origin="client3" dest="s2" latency="10.0" 
                	upload="100Mbps" time="32.0" action="join"/>
                <schedule name="s2" time="59.0" action="leave"/>

                <schedule name="client1" time="60.0" action="crash"/>
                <schedule name="client2" time="60.0" action="crash"/>
                <schedule name="client3" time="60.0" action="crash"/>
                <schedule name="server"  time="60.0" action="leave" amount="3"/>
        </dynamic>
</experiment>
```

In this experiment, 3 clients and 3 servers are scheduled to join at second 0.0, and to crash/leave at second 60.0.
At seconds 10.0 and 20.0 the properties of some links are modified.
At seconds 30, 32, and 59, the topology changes. First by removing a link, then by adding a new one, and then by removing a bridge.

## Schedule actions

You can **schedule** a **service** to **join**, **leave** or **crash** at specific moments in time. You can schedule a **link** or **bridge** to **join** or **leave** at specific moments in time.

To do so, for a service or bridge, create a ```<schedule>``` tag with the name of the service/bridge on the **name** attribute, an instant in time since the starting of an experiment on the **time** attribute, and the name of the action to be executed on the **action** attribute. For links, instead of providing the name attribute, provide an **origin** and a **dest**.

For services, you can optionally specify an **amount** of replicas on which the action should be taken.

The following table displays possible **actions** and their meaning.

| action | meaning for services | meaning for bridges/links |
| ------ | ------- | ------- |
| join | Start the application | Add to topology |
| leave | Send a SIGINT to the application | Remove from topology |
| crash | Send a SIGKILL to the application | n/a |

When you schedule an action for a given service, the **replicas** attribute of the **service** declaration is ignored.

Instead the number of replicas will vary according to the amount of joins and leave/crashes that are specified.

Also you can specify a **reuse** attribute when declaring a service, that specifies whether ip addresses of containers that crashed/left should be reused by newly joined replicas. (default is true)

## Schedule link modifications

You can **schedule** the properties of a **link** to change at a given point in time.

To do so, create a ```<schedule>``` tag with the origin and the destination of an **existing** link in the **orig** and **dest** attributes, and an instant in time since the beginning of the experiment in the **time** attribute.

All of the properties of a link can be changed using the same attributes that are used in the declaration of a link.

Please remember that Kollaps links are unidirectional, so for example, if you want to change the bandwidth of a given link at second 30.0 in both directions, the following is required:

```xml
<schedule origin="client1" dest="s1" time="30.0" upload="100Mbps"/>
<schedule origin="s1" dest="client1" time="30.0" upload="100Mbps"/>
```

The same applies to all other properties.
 
