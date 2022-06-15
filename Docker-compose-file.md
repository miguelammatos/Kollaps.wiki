# Docker compose file

The XML topology description has to be converted into a Docker Compose file for deployment on a Swarm cluster.
The ```KollapsDeploymentGenerator``` command does just that, it accepts as argument an XML topology description and outputs to the standard output a Docker Compose file.

The output Docker compose file can be customized to meet the requirements of deploying certain applications, like adding environment variables, attaching volumes, etc.

You can modify/append almost any field that is allowed by the Docker Swarm Compose file specification, however, in order for Kollaps to work correctly some fields must not be modified.

A Kollaps output Docker Compose file looks like the following:
```yaml
version: "3.3"
services:
  bootstrapper:
    image: kollaps:1.0
    command: ["-s", "4eed97ad-647b-4e63-867c-ba28454e1b61"]
    deploy:
      mode: global
    environment:
      KOLLAPS_UUID: '4eed97ad-647b-4e63-867c-ba28454e1b61'
      KOLLAPS_ORCHESTRATOR: swarm
      NUMBER_OF_GODS: 1
      POOL_PERIOD: 0.05
      MAX_FLOW_AGE: 2
    labels:
      boot4eed97ad-647b-4e63-867c-ba28454e1b61: "true"
    volumes:
      - '/lib/modules:/lib/modules/'
      - '/usr/src:/usr/src/'
      - '/sys/:/sys/'
      - '/home/sebasamaro/bolsa/kollaps-private/examples/iperf3/linklevel.xml:/topology.xml'
      - type: bind
        source: /var/run/docker.sock
        target: /var/run/docker.sock
    networks:
      - KollapsNet

  dashboard-4eed97ad-647b-4e63-867c-ba28454e1b61:
    image: kollaps/dashboard:1.0
    ports:
      - "8088:8088"
    hostname: dashboard
    deploy:
      replicas: 1
    environment:
      KOLLAPS_UUID: '4eed97ad-647b-4e63-867c-ba28454e1b61'
      KOLLAPS_ORCHESTRATOR: swarm
    networks:
      - KollapsNet
      - outside

  client1-4eed97ad-647b-4e63-867c-ba28454e1b61:
    image: kollaps/iperf3-client:1.0
    entrypoint: ["/bin/sh", "-c", "mkfifo /tmp/Kollaps_hang; exec /bin/sh <> /tmp/Kollaps_hang #"]
    command: ['server','1']
    hostname: client1
    labels:
      4eed97ad-647b-4e63-867c-ba28454e1b61: "true"
    deploy:
      replicas: 1
      endpoint_mode: dnsrr
    environment:
      KOLLAPS_UUID: '4eed97ad-647b-4e63-867c-ba28454e1b61'
      KOLLAPS_ORCHESTRATOR: swarm
    networks:
      - KollapsNet

  server-4eed97ad-647b-4e63-867c-ba28454e1b61:
    image: kollaps/iperf3-server:1.0
    entrypoint: ["/bin/sh", "-c", "mkfifo /tmp/Kollaps_hang; exec /bin/sh <> /tmp/Kollaps_hang #"]
    hostname: server
    labels:
      4eed97ad-647b-4e63-867c-ba28454e1b61: "true"
    deploy:
      replicas: 1
      endpoint_mode: dnsrr
    environment:
      KOLLAPS_UUID: '4eed97ad-647b-4e63-867c-ba28454e1b61'
      KOLLAPS_ORCHESTRATOR: swarm
    networks:
      - KollapsNet

networks:
  KollapsNet:
    external:
      name: kollaps_network
  outside:
    driver: overlay
```

At the top level, the Compose file specifies **services**, **configs** and **networks**.

## Services
The services that were declared in the XML file have a 1:1 relationship with the services in the Docker Compose file.

There is one extra service, the **bootstrapper**, which is responsible for launching Kollaps.
This service should not be modified.

Also, you should not add more services.
If you do, they will not be considered in the emulation. (They will not be part of the emulated topology, even though they might be reachable from other services).
This is because the emulation core, once started, will configure itself from the XML topology description, therefore ignoring any services that are not specified there.

You can add any extra configuration to a service provided that the following configurations remain the same:

The **name** of a service must remain the same. (It is the concatenation of the name described in the XML with the UUID of the experiment.)

The **entrypoint** must not be changed. (The entrypoint in the Compose file overrides the image entrypoint, and forces the container to launch a shell that blocks, awaiting instructions from a named pipe).
The **entrypoint** of the image together with the **command** of either the image or the one specified in the Compose file, will be executed later when the experiment starts, by placing those commands on the named pipe.

When there is both a **command** defined in the image and a **command** defined in the Compose file, the compose file command takes precedence.

The **hostname** property must not be modified.

You can add more **labels** to the Compose file, but the UUID label must be present and set to true.

The number of **replicas** must not be modified on the Compose file. (Otherwise Kollaps will not be aware of any extra replicas).

The **endpoint_mode** must not be changed from dnsrr. (dnsrr is the only way to guarantee that emulation core instances can resolve all replicas of other services.)

You can add more **environment** variables to the specification, however **KOLLAPS_UUID** must be present and unchanged.

If your application needs to reach other replicas they can be resolved by attaching this UUID to the hostname, for example from within a Kollaps container you can do ```$host server-$KOLLAPS_UUID``` to resolve the ip addresses of another service named server.

If you want to specify this within the XML description see the following example of a service declaration:
```xml
<service name="client1" image="ping" command="['ping', 'client3-$$KOLLAPS_UUID']"/>
```

The **networks** configuration must include **NEEDnet**.
You can attach other networks to the container, however they will not be taken into consideration in the emulation.

## Configs

The Compose file specifies a single configuration file, **topology**, that should point to the topology description XML file on the machine that is deploying the experiment.
This configuration must be present and named **topology**, otherwise Kollaps will be unable to perform the emulation.

You are free to add any other configs.

## Networks

The Compose file declares two networks, **KollapsNet** and **outside**.

**KollapsNet** is an external network (it must already exist in the Docker Swarm, prior to deployment), and is the network that is attached to all containers in the experiment.

**outside** is an overlay network created automatically during the deployment, and is attached to all **supervisor** services, ensuring that they can be reachable from the outside. (e.g. that you can access the dashboard from your local computer)

You can add more networks, although they will not be taken into consideration for emulation purposes.

## Other fields

You are free to add anything else you might need to the Compose file, as long as the above rules are respected.