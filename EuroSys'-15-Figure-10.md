The purpose of this figure is to show the accuracy of BitWatts at process-level.
The [PARSEC](http://parsec.cs.princeton.edu/overview.htm) benchmarks suite was used as the [Figure 8/9](EuroSys'-15-Figure-8-and-9).
We used two benchmarks of this suite for this experiment.
Power estimations are compared with power measurements (PowerSpy).

This figure was drawn on the Xeon processor.

All the required scripts to launch the experiments, to process the data and to draw the charts are available in the [CLI](https://github.com/Spirals-Team/bitwatts/wiki/EuroSys'-15-cli) archive inside the scripts folder (`scripts/figure10`).

To launch the experiment:
* Edit the configuration file `conf/bitwatts.conf`
* Execute: `sudo ./bin/bitwatts --experiment figure10`

It should create an experiment data folder located as configured.

To process data:
* Copy the experiment's data folder in `scripts/figure10`
* Go inside this directory
* Execute: `python process.py [experiment-data-path][idle-power]``

It should create a results folder `results`.

To draw the chart:
* Execute: `gnuplot figure10.gp`

It should create an eps file `figure10.eps`
