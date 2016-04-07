# Infrastructure activity summary
![cluster load average](http://bioinformatics.danforthcenter.org/ganglia/stacked.php?m=load_one&c=Bioinformatics&r=hour&st=1460067771&host_regex=)
A detailed view of the current and historical Danforth Center Bioinformatics infrastructure usage can be viewed on [ganglia](http://bioinformatics.danforthcenter.org/ganglia/?c=Bioinformatics).

# Server summary

| Server   | CPUs | Threads | RAM (GB) | Scratch (GB) | Services                            |
| -------- | ---- | ------- | -------- | ------------ | ----------------------------------- |
| apollo   | 4    | 4       | 4        | 0            | ssh, globus, condor_schedd          |
| basestar | 4    | 4       | 4        | 0            | condor_collector, condor_negotiator |
| aerilon  | 40   | 80      | 256      | 1024         | condor_startd                       |
| pallas   | 56   | 112     | 512      | 318          | condor_startd                       |
| pegasus  | 40   | 80      | 256      | 1024         | condor_startd                       |
| tauron   | 40   | 80      | 256      | 1024         | condor_startd                       |
| thanatos | 56   | 112     | 512      | 318          | condor_startd                       |