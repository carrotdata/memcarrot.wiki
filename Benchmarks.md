
### Configuration

Hardware: MacOS Studio, 64GB RAM, SSD: 1TB
OS: Ubuntu Linux 22.04 (Parallels VM) 

### Memory usage 

See [```membench```](https://github.com/carrotdata/membench) for benchmark description.

Table 1. RAM Usage and load throughput. Each result cell contains three numbers: number of objects loaded, server memory usage at the end of a benchmark run and average load throughput in records per second

| Server | airbnb | amazon_product_reviews | arxiv | dblp | github | ohio | reddit | spotify | twitter | twitter_sentiments |
| :---: | :---: | :---: | :---: | :---: | :--: | :---: | :---: | :---: | :---: | :---: |
| Memcarrot 0.15 | 20M, 8.38GB, 356K | 40M, 8.9GB, 535K | 20M, 10.8GB, 302K | 50M, 6.2GB, 680K | 40M, 3.0GB, 734K | 100M, 4.16GB, 805K | 10M, 3.33GB, 368K | 40M, 4GB, 655K | 10M, 5.4GB, 293K | 50M, 5.11GB, 755K |
| memcached 1.6.29 (lib) | 20M, 19.4GB, 518K | 40M, 18.23GB, 576K | 20M, 20.44GB, 521K | 50M, 18.7GB, 670K | 40M, 14.2GB, 582K | 100M, 18.9GB, 644K | 10M, 13.0GB, 419K | 40M, 22.0GB, 556K | 10M, 11.7GB, 426K | 50M, 16.4GB, 726K |
| Redis 7.2.5 (zlib)| 20M, 20.4GB, - | 40M, 19.3GB, - | 20M, 21.5GB, - | 50M, 20.0GB, - | 40M, 15.9GB, - | 100M, 23.8GB, - | 10M, 15.2GB, - | 40M, 23.4GB, - | 10M, 12.7GB, - | 100M, 20.3GB, - |
| memcached 1.6.29 (no comp)| 20M, 30.3GB, 518K | 40M, 25.5GB, 576K | 20M, 35.9GB, 521K | 50M, 25.2GB, 670K | 40M, 36.8GB, 582K | 100M, 18.9GB, 644K | 10M, 32.3.0GB, 419K | 40M, 39.8GB, 556K | 10M, 28.9GB, 426K | 100M, 16.4GB, 726K |

> Client-side compression was used in the ```memcached``` and `Redis` benchmarks. Codec - zlib, level = 3

Picture 1. Memory usage in GB.
![Memory usage in GB](https://github.com/carrotdata/membench/blob/main/assets/memory.png)

Picture 2. Load throughput in Kops
![Load throughput in Kops](https://github.com/carrotdata/membench/blob/main/assets/perf.png)

### Performance

See [```memtier_benchmark```](https://github.com/RedisLabs/memtier_benchmark) 

**Memcarrot 0.15**

![Memcarrot results](https://github.com/carrotdata/memcarrot/blob/main/assets/memcarrot.png)

**Memcached 1.6.29**

![Memcached results](https://github.com/carrotdata/memcarrot/blob/main/assets/memcached.png)

As you can see from these results, `Memcarrot` (with compression on) has a similar performance to `Memcached`: 535Kops vs 539Kops and comparable tail latencies: 0.95ms vs 0.79ms for p99.9.

### Data snapshots

Both **Memcarrot** and **Redis** support data snapshots, with **Memcarrot** currently offering snapshots on shutdown only, while work is ongoing for real-time snapshots similar to **Redis**'s RDB snapshots. Data snapshots are a powerful feature that opens up new possibilities for system administrators, such as cache data backups, warm server restarts (where the cache is preloaded with data), and data cloning to quickly spin up read replicas. 

The most important aspect of data snapshots? Performance. The time it takes to create a snapshot and restore the cache from it is critical—speed matters. In this benchmark, we measure the performance of data snapshots in **Memcarrot** and **Redis** by evaluating the time taken to save, load, and restart servers using datasets from the [`membench`](https://www.github.com/carrotdata/membench) repository.

In-memory dataset sizes for both **Memcarrot** and **Redis** are provided in Table 1. All server configurations are identical to those used in the memory and performance tests:  

- **Memcarrot**: `compression.enabled=true`, `compression.level=3`, `compression.codec=ZSTD`, `save.on.shutdown=true`
- **Redis**: Tested with default server settings, client-side compression=zlib, level=3

Table 2. Snapshot save time (in seconds)
   
| Server | airbnb | amazon_product_reviews | arxiv | dblp | github | ohio | reddit | spotify | twitter | twitter_sentiments |
| :---: | :---: | :---: | :---: | :---: | :--: | :---: | :---: | :---: | :---: | :---: |
| Memcarrot 0.15 | 1.7 | 1.8 | 2.4 | 1.4 | 0.6 | 0.7 | 0.8 | 0.8 | 1.2  | 1.1 |
| Redis 7.2.5 (zlib)| 101.5 | 143 | 115| 148 | 109 | 149 | 78 | 145 | 67 | 140 |
| Speedup | 59.7 | 79.4 | 47.9 | 105.7 | 181.6 | 212.9 | 97.5 | 181.3 | 55.8 | 127.3 |

Table 3. Snapshot load time (in seconds)
   
| Server | airbnb | amazon_product_reviews | arxiv | dblp | github | ohio | reddit | spotify | twitter | twitter_sentiments |
| :---: | :---: | :---: | :---: | :---: | :--: | :---: | :---: | :---: | :---: | :---: |
| Memcarrot 0.15 | 2.6 | 2.7 | 3.4 | 1.9 | 0.8 | 0.9 | 1.1 | 1.2 | 1.8  | 1.4 |
| Redis 7.2.5 (zlib)| 36 | 54 | 39.5 | 68 | 50 | 90.0 | 22.4 | 49 | 22 | 86 |
| Speedup | 13.8 | 20 | 11.6 | 35.8 | 62.5 | 100.0 | 20.4 | 40.8 | 12.2 | 61.4 |

Table 4. Server restart time (in seconds). Save on shutdown followed by load on startup.
   
| Server | airbnb | amazon_product_reviews | arxiv | dblp | github | ohio | reddit | spotify | twitter | twitter_sentiments |
| :---: | :---: | :---: | :---: | :---: | :--: | :---: | :---: | :---: | :---: | :---: |
| Memcarrot 0.15 | 4.3 | 4.5 | 5.8 | 3.3 | 1.4 | 1.6 | 1.9 | 2.0 | 3.0  | 2.5 |
| Redis 7.2.5 (zlib)| 137.5 | 197 | 154.5 | 216 | 159 | 239.0 | 100.4 | 194 | 89 | 226 |
| Speedup | 32.0 | 43.8 | 26.6 | 65.5 | 113.6 | 149.3 | 52.8 | 97.0 | 29.7 | 90.4 |

Picture 3. Snapshot performance (in seconds) on logarithm scale.

![Snapshot performance](https://github.com/carrotdata/memcarrot/blob/main/assets/snapshots.png)

Memcarrot outperforms Redis in snapshot operations by an astonishing 27–149x across all 10 datasets. This is why we proudly call our snapshots Ultra Fast Snapshots.