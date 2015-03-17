The purpose of this figure is to show the accuracy of BitWatts to estimate the power consumption of a whole system only by stressing the processor.
We used the [PARSEC](http://parsec.cs.princeton.edu/overview.htm) benchmarks suite (version 2.1 for compatibility reasons) that is designed to stress all the features available in modern processors.
Power estimations are compared with power measurements (PowerSpy).

These figures were drawn for the i3 and the Xeon processors.

All the required scripts to launch the experiments, to process the data and to draw the charts are available in the [CLI](https://github.com/Spirals-Team/bitwatts/wiki/EuroSys'-15-cli) archive inside the scripts folder (`scripts/figure8-9`).

To launch the experiment:
* Edit the configuration file `conf/bitwatts.conf`
* Execute: `sudo ./bin/bitwatts --experiment figure9`

It should create an experiment data folder as configured.

To process data:
* Copy the experiment data folder in `scripts/figure9`
* Go inside this directory
* Execute: `python process.py [experiment-data-path] [idle-power]`

It should create a results folder `errors-data`.

To draw the chart:
* Execute: `gnuplot figure9.gp`

It should create an eps file `figure9.eps`.
