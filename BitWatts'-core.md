Here is the description of the modules and the displays that have been written for BitWatts.

## Modules

### VirtioModule

The purpose of this module is to compute the targets power consumption inside virtualized environments.

* A Channel for exchanging messages
* A Sensor for for getting its own power consumption from the host
* A Formula for computing the power consumption of monitored targets. The power consumption is computed with the target's usage

Depends on:
* `powerapi.virtio.port` [**required**], port that will be used by the Sensor for getting the virtualized environment consumption

## Displays

### VirtioDisplay
The purpose of this display is to write the vm's power consumption inside a JUnixSocket (for speed reason).
It takes the file path as an argument (e.g. `/tmp/port2`).

### ThriftDisplay
The purpose of this display is to write the vm's power consumption inside a ZeroMQ broker for distributed setup.
It takes several arguments for communicating with the server: an ip address, a port, a sender name and a topic (e.g. `193.51.236.198,5556,bitwatts,topic`).
