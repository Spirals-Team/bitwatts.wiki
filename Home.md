Here is the documentation for the BitWatts project.

You can find all the informations about our experiments for our paper in the [EuroSys'15](http://eurosys2015.labri.fr/) conference [here](https://github.com/Spirals-Team/bitwatts/wiki/EuroSys\'\ 15).

BitWatts is built as an extension of [PowerAPI](https://github.com/Spirals-Team/powerapi).
BitWatts' architecture is thus the same as PowerAPI. For more details, please check the [PowerAPI's doc](https://github.com/Spirals-Team/powerapi/wiki).
We developed this solution to build software-defined power meters for virtualized environments.
It works well on Linux (kernel > 3.0).
For virtualized environments, it works with [qemu-KVM](http://wiki.qemu.org/KVM).
[VirtioSerial](http://fedoraproject.org/wiki/Features/VirtioSerial) is used for establishing the connexion between host and VMs.
[JeroMQ](https://github.com/zeromq/jeromq) is used for distributed scenarios.
