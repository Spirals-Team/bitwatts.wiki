## CLI

The CLI is available [here](https://github.com/Spirals-Team/bitwatts/releases/download/1.0/bitwatts-cli-1.0.tgz).

### How to use?

### First steps
* Unzip the archive, add the required configuration in ```./conf``` folder
* Use the cli ```./bin/bitwatts-cli``` to display the help
* Don't forget to configure correctly the modules

### On the host
First, you will have to start a VM with qemu-KVM (don't forget to open a port with VirtioSerial).

Next, get its corresponding PID with the command of your choice.

Once the VM is started, launch the BitWatts' CLI with the PID as a target option and use the virtio display (--virtio) with the PID:PORT mapping (example: a VM with the PID 42, and a virtio port equal to 2, you will have to write ... --targets 42 ... --virtio 42:2).

### Inside the VM
First, configure correctly the VirtioModule by editing the configuration file (see the corresponding section in the Wiki).
Then, you can use normally the CLI with the VirtioModule.