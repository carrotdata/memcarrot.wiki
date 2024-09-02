
### Configuration

Hardware: MacOS Studio, 64GB RAM, SSD: 1TB
OS: Ubuntu Linux 22.04 (Parallels VM) 

### Memory usage 

See [```membench```](https://github.com/carrotdata/membench) for benchmark description.

Table 1. RAM Usage and load throughput. Each result cell contains three numbers: number of objects loaded, server memory usage at the end of a benchmark run and average load throughput in records per second

| Server | airbnb | amazon_product_reviews | arxiv | dblp | github | ohio | reddit | spotify | twitter | twitter_sentiments |
| :---: | :---: | :---: | :---: | :---: | :--: | :---: | :---: | :---: | :---: | :---: |
| Memcarrot 0.11 | 20M, 8.38GB, 356K | 40M, 8.9GB, 535K | 20M, 10.8GB, 302K | 50M, 6.2GB, 680K | 40M, 3.0GB, 734K | 100M, 4.16GB, 805K | 10M, 3.33GB, 368K | 40M, 4GB, 655K | 10M, 5.4GB, 293K | 50M, 5.11GB, 755K |
| memcached 1.6.29 | 20M, 19.4GB, 518K | 40M, 18.23GB, 576K | 20M, 20.44GB, 521K | 50M, 18.7GB, 670K | 40M, 14.2GB, 582K | 100M, 18.9GB, 644K | 10M, 13.0GB, 419K | 40M, 22.0GB, 556K | 10M, 11.7GB, 426K | 50M, 16.4GB, 726K |

> Client-side compression was used in the ```memcached``` benchmarks. Codec - zlib, level = 3

Picture 1. Memory usage in GB.
![Memory usage in GB](https://github.com/carrotdata/membench/blob/main/assets/memory.png)

Picture 2. Load throughput in Kops
![Load throughput in Kops](https://github.com/carrotdata/membench/blob/main/assets/perf.png)

### Performance

See [```memtier_benchmark```](https://github.com/RedisLabs/memtier_benchmark) 

**Memcarrot 0.11**

![Memcarrot results](https://github.com/carrotdata/memcarrot/blob/main/assets/memcarrot.png)

**Memcached 1.6.29**

![Memcached results](https://github.com/carrotdata/memcarrot/blob/main/assets/memcached.png)

As you can see from these results, `Memcarrot` (compression was on) has a similar performance to `Memcached`: 535Kops vs 539Kops.


