## VirtioModule

### Description
The purpose of this module is to compute the targets power consumption inside virtualized environments.

* A Channel for exchanging messages
* A Sensor for for getting its own power consumption from the host
* A Formula for computing the power consumption of monitored targets. The power consumption is computed depending to the target's usage

### Configuration
Depends on:
* ```powerapi.virtio.port``` [**required**], port that will be used by the Sensor for getting the virtualized environment consumption

## VirtioDisplay
The purpose of this display is to write the vm's power consumption inside a JUnixSocket (for speed reason).

### Configuration
Depends on:
* ```powerapi.virtio.host-path.prefix``` [_not required_] to locate the base path where the data have to be written