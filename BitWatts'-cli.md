## CLI

The CLI is available [here](https://github.com/Spirals-Team/bitwatts/releases/download/1.0/bitwatts-cli-1.0.tgz).

### How to use?
* Unzip the archive, add the required configuration in ```./conf``` folder.
* Use the cli as described above, don't forget to configure correctly the modules:
```
./bitwatts-cli modules [cpu-simple|cpu-dvfs|libpfm-core|libpfm-core-proces|powerspy|virtio, ...]
                       monitor --frequency [ms] --targets [pid, ..., app, ...)|all]
                               --agg [max|min|geomean|logsum|mean|median|stdev|sum|variance]
                               --[console,file [filepath],chart,virtio [pid:port, ...]]
               duration [s]
```

### Use case