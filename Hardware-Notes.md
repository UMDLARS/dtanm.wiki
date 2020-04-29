DTANM is designed to be relatively lightweight, but due to the container model that we run, it still takes a few seconds to judge each attack, and doesn't parallelize well when disk bound.

### Fall 2019 we ran this on an Alienware x51 r1:
* CPU: Intel Core i5-3330 (4 cores, 4 threads)
* 8GB RAM
* Linux: Ubuntu Server
* Disk: ST1000DM003-1CH1 -- 1TB Seagate spinny drive

This wound up being pretty slow. We started with one worker thread and saw average timings of about 5 seconds per scoring event. This scaled slightly negatively: Adding a second thread slightly more than doubled the execution time per task, and so slightly reduced task throughput. We think that made sense, given that we were disk-bound in the first place.

### Spring 2020 we ran this in a Proxmox VM:
* 30x AMD EPYC 7301 cores (we never touched more than 2-3)
* 16 GB RAM (also fairly overkill)
* SATA SSD-backed storage

This was quite a bit faster than the other machine, primarily because of the SSD. Scoring times averaged about one and a half seconds per task, ramping up to closer to 1.8 seconds per task with 8 scoring threads. This was more than adequate for our needs, as it generally kept the queue less than 5 seconds long, but could have been scaled further.

### Further testing on a development machine:
* Ryzen 7 1700
* 16GB RAM
* NVMe SSD

produced substantially better times, with consistently <1s build times

TODO: scaling with threads?