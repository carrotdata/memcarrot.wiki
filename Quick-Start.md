
# Memcarrot - The Memcached 2.0 You've Been Waiting For

Memcarrot is a caching server fully compatible with the Memcached protocol, offering superior memory utilization (with memory overhead as low as 6 bytes per object), real-time data compression for keys and values, efficient handling of expired items, zero internal and external memory fragmentation, intelligent data tiering, and complete persistence support.

## Quick Overview of Features

- **SmartReal Compression** - Server-side, real-time data compression (both keys and values) with a compression algorithm that continuously adapts to the current workload. It is up to 5.4x more memory efficient than using client-side compression with `Memcached`. We have conducted a series of memory benchmark tests, which you can find in our [membench](https://github.com/carrotdata/membench) repository.
- **True Data Tiering** - With only 11 bytes of in-memory metadata overhead (including expiration time), virtually any object can be efficiently stored on SSD. This makes it the most memory-efficient disk-based cache available today. Unlike `Memcached extstore` or `Redis` Enterprise, `Memcarrot` does not keep keys in RAM, significantly reducing RAM requirements to support the data index.
- **Multitiering** - Supports hybrid (RAM -> SSD) and tandem (RAM -> compressed RAM) configurations. 
- **Highly Configurable** - Users can customize cache admission policies (important for SSD), promotion policies (from victim cache back to the parent cache), eviction policies, and throughput controllers. Additional customizable components include memory index formats, internal GC recycling selectors, data writers, and data readers.
- **AI/ML Ready** - Custom cache admission and eviction policies can leverage sophisticated machine learning models tailored to specific workloads.
- **CacheGuard Protected** - Combines a cache admission policy with a scan-resistant cache eviction algorithm, significantly reducing SSD wear and increasing longevity.
- **Low SSD Write Amplification (DWA) and Cache Level Write Amplification (CLWA)** - With estimates of DLWA = 1.1 at 75% SSD usage, and 1.8 at 100%, even nearly full SSDs do not incur significant DLWA.
- **Low RAM Overhead for Cached Items** - Overhead ranges from 8 bytes per item for both RAM and SSD, including expiration support. The overhead depends on the index format used. Several index formats, both with and without expiration support, are provided out of the box.
- **Low Meta Overhead in RAM** - For example, managing 10M data items in `Memcarrot` requires less than 1MB of Java heap and less than 100MB of Java off-heap memory for metadata. To keep index data for 5B objects in memory 55GB of RAM is required, this is roughly 11 bytes per object.
- **Fragmentation and slab calcification free** storage engine. No more periodic server restarts are reqired to fight these problems (as for Redis amd Memcached)
- **Multiple Eviction Algorithms** - Available out of the box, including Segmented LRU (default), LRU, and FIFO. Segmented LRU is a scan-resistant algorithm. Eviction policies are pluggable, allowing customers to implement their own.
- **Scalability** - Supports multiple terabytes of storage, up to 256TB, with only 11 bytes of RAM overhead per cached item for disk storage.
- **Efficient Expired Item Eviction** - Designed for applications requiring expiration support.
- **Warm Restart** - Allows cache data to survive a full server reboot. Data saving and loading are very fast, dependent only on available disk I/O throughput (GBs per second).
- **Memcached Support** - Currently supports the text protocol only, including all data commands like `cas`, `stats`, and `version`. There is no support for Memcached-specific server commands (as they are not needed). We are working on improving compatibility with `Memcached`, so stay tuned.
- **Carrot Cache Powered** - See [Carrot Cache](https://github.com/carrotdata/carrot-cache) for more information and additional features.

## Requirements

- Java 11+
- JAVA_HOME set
- Supported platforms: Linux (amd64, aarch64) + glibc 2.31+, MacOS Sonoma(x86_64, aarch64)

## Installation

- Download the deployment bundle from the [Releases](https://github.com/carrotdata/memcarrot/releases) page.
- Unpack it into a directory of your choice.

## Operation

- To start the server:
  ```bash
   ./bin/memcarrot.sh start
  ```
- To stop the server:
  ```bash
  ./bin/memcarrot.sh stop
  ```
Log file directory is `./logs`. Log system `log4j2` configuration file - `log4j2.xml` is located in `./conf` directory. Please refer to [`log4j2`](https://logging.apache.org/log4j/2.x/index.html) documentation on how to configure the logging system.
 
## How to Build from Source

If your platform is not supported yet, you can build binaries from the source code.

### Requirements

- Java 11+
- Git
- Maven 3.x
- gcc

### Building Memcarrot from Source

- Follow the steps to build `Carrot Cache` locally: [Carrot Cache](https://github.com/carrotdata/carrot-cache)
- Clone and build `Memcarrot`:
  ```bash
  git clone https://github.com/carrotdata/memcarrot.git
  cd memcarrot
  mvn package -DskipTests
  ```

## Memcarrot configuration

All server configuration parameters are contained in `conf/memcarrot.cfg`. This is the default location of this file.
`Memcarrot` includes a few unique configuration options, but the majority of its supported configuration settings are inherited from its core library, `carrot-cache`. To fully understand and optimize `Memcarrot`, it’s essential to familiarize yourself with these foundational configuration options provided by `carrot-cache`. For detailed descriptions and guidance on these settings, please refer to the `carrot-cache` documentation: [Carrot-Cache Documentation](https://github.com/carrotdata/carrot-cache/wiki/Overview).

By leveraging the extensive configuration options available in `carrot-cache`, you can fine-tune `Memcarrot` to meet the specific demands of your application, ensuring optimal performance, scalability, and reliability.

### Memcarrot-specific configuration options

```bash
#################################################################################
# Memcarrot configuration
################################################################################
#
# Server port
server.port=11211

#
# Server host
server.address=localhost

#
# Worker pool size (default: Available CPU cores/ 2)
workers.pool.size=1

#
# I/O buffer size (a.k.a maximum key-value size supported)
kv.size.max=4194304

#
# TCP Send/Receive buffer size
#
tcp.buffer.size=32768
```

### Example 1 

In-memory cache, maximum size = 16GB, data segment size = 16MB, compression enabled, cache name = "L1", port = 123, host = 0.0.0.0

```bash
# Server port
server.port=123
# Server host
server.address=0.0.0.0

cache.names=L1
cache.types=memory
L1.cache.compression.enabled=true
L1.data.segment.size=16777216
L1.storage.size.max=17179869184
```

### Example 2

 Disk cache, maximum size = 100GB, data segment size = 64MB, compression enabled, cache name = "L2", port = 123, host = 0.0.0.0

```bash
# Server port
server.port=123
# Server host
server.address=0.0.0.0

cache.names=L2
cache.types=file
L2.cache.compression.enabled=true
L2.data.segment.size=67108864
L2.storage.size.max=107374182400
```

### Example 3

Hybrid cache (memory -> disk), both with compression enabled

```bash
# Server port
server.port=123
# Server host
server.address=0.0.0.0

cache.names=L1,L2
cache.types=memory,file

L1.cache.compression.enabled=true
L1.data.segment.size=16777216
L1.storage.size.max=17179869184

L2.cache.compression.enabled=true
L2.data.segment.size=67108864
L2.storage.size.max=107374182400
```

### Example 4

Tandem cache (memory -> compressed memory)

```bash
# Server port
server.port=123
# Server host
server.address=0.0.0.0

cache.names=L1,L2
cache.types=memory,memory

L1.data.segment.size=16777216
L1.storage.size.max=17179869184

L2.cache.compression.enabled=true
L2.data.segment.size=67108864
L2.storage.size.max=107374182400
```

## Memcached protocol support

- **Version**: text only
- **Commands**: All data commands, as well as `quit`, `version` and `stats` without parameters, `flush_all` is not supported yet.

## How to get `Memcarrot` metrics

Command `stats` without parameters returns full list of supported metrics and their values.

```bash

$ echo "stats\r" | nc server port
```

Example of output for in memory cache with a logical name 'cache`:

```bash
STAT cache:type MEMORY
STAT cache:max_memory 8589934592
STAT cache:allocated_memory 5795990272
STAT cache:used_memory 5783981898
STAT cache:raw_data_size 26599511367
STAT cache:index_size 158845696
STAT cache:allocated_size_ratio 0.6747420728206635
STAT cache:used_size_ratio 0.6733441140968353
STAT cache:active_dataset_size 5558015666
STAT cache:active_dataset_size_ratio 0.99999789999622
STAT cache:items 9999982
STAT cache:active_items 9999961
STAT cache:total_puts 10000000
STAT cache:total_inserts 9999979
STAT cache:total_updates 21
STAT cache:total_deletes 0
STAT cache:total_gets 8000000
STAT cache:total_hits 7999984
STAT cache:is_hybrid false
STAT cache:gets 8000000
STAT cache:writes 10000000
STAT cache:hit_ratio 0.999998
STAT cache:overall_hit_ratio 0.999998
STAT cache:total_bytes_written 26599511367
STAT cache:avg_write_rate 362.38958313805716
STAT cache:total_avg_write_rate 362.38958313805716
STAT cache:bytes_written 26599511367
STAT cache:bytes_read 21283063639
STAT cache:total_bytes_read 21283063639
STAT cache:avg_read_rate 289.9587309564863
STAT cache:total_avg_read_rate 289.9587309564863
STAT cache:gc_bytes_written 0
STAT cache:gc_avg_write_rate 0.0
STAT cache:gc_number_of_runs 0
STAT cache:gc_bytes_scanned 0
STAT cache:gc_bytes_freed 0
STAT cache:io_avg_read_duration 0
STAT cache:io_avg_read_size 2660
STAT cache:compression_enabled true
STAT cache:compression_codec ZSTD
STAT cache:compression_level 3
STAT cache:compression_dictionary_enabled true
STAT cache:compression_dictionary_size 1048576
STAT cache:compressed_size 5558027338
STAT cache:compression_block_size 8192
STAT cache:compression_keys_enabled true
STAT cache:compression_ratio 4.589295378134134
END
```

Example of output for hybrid cache (L1 - memory, L2 - disk):

```bash
STAT L1:type MEMORY
STAT L1:max_memory 8589934592
STAT L1:allocated_memory 2164186112
STAT L1:used_memory 2162892112
STAT L1:raw_data_size 8648777359
STAT L1:index_size 50257664
STAT L1:allocated_size_ratio 0.25194451212882996
STAT L1:used_size_ratio 0.25188418198376894
STAT L1:active_dataset_size 2063108602
STAT L1:active_dataset_size_ratio 0.9999996926373742
STAT L1:items 3253498
STAT L1:active_items 3253532
STAT L1:total_puts 3253584
STAT L1:total_inserts 3253602
STAT L1:total_updates 1
STAT L1:total_deletes 0
STAT L1:total_gets 0
STAT L1:total_hits 0
STAT L1:is_hybrid true
STAT L1:victim_cache_name L2
STAT L1:gets 0
STAT L1:writes 3254265
STAT L1:hit_ratio NaN
STAT L1:overall_hit_ratio NaN
STAT L1:total_bytes_written 8655058680
STAT L1:avg_write_rate 330.17320709228517
STAT L1:total_avg_write_rate 330.1752038192749
STAT L1:bytes_written 8655391525
STAT L1:bytes_read 0
STAT L1:total_bytes_read 0
STAT L1:avg_read_rate 0.0
STAT L1:total_avg_read_rate 0.0
STAT L1:gc_bytes_written 0
STAT L1:gc_avg_write_rate 0.0
STAT L1:gc_number_of_runs 0
STAT L1:gc_bytes_scanned 0
STAT L1:gc_bytes_freed 0
STAT L1:io_avg_read_duration 0
STAT L1:io_avg_read_size 0
STAT L1:compression_enabled true
STAT L1:compression_codec ZSTD
STAT L1:compression_level 3
STAT L1:compression_dictionary_enabled true
STAT L1:compression_dictionary_size 1048576
STAT L1:compressed_size 2063791528
STAT L1:compression_block_size 8192
STAT L1:compression_keys_enabled true
STAT L1:compression_ratio 3.9690262574150506
STAT L2:type DISK
STAT L2:max_memory 80589934592
STAT L2:allocated_memory 67379200
STAT L2:used_memory 67379200
STAT L2:raw_data_size 0
STAT L2:index_size 270336
STAT L2:allocated_size_ratio 8.360746331551012E-4
STAT L2:used_size_ratio 8.360746331551012E-4
STAT L2:active_dataset_size 0
STAT L2:active_dataset_size_ratio 1.0
STAT L2:items 0
STAT L2:active_items 0
STAT L2:total_puts 0
STAT L2:total_inserts 0
STAT L2:total_updates 0
STAT L2:total_deletes 0
STAT L2:total_gets 0
STAT L2:total_hits 0
STAT L2:is_hybrid false
STAT L2:gets 0
STAT L2:writes 0
STAT L2:hit_ratio NaN
STAT L2:overall_hit_ratio NaN
STAT L2:total_bytes_written 0
STAT L2:avg_write_rate 0.0
STAT L2:total_avg_write_rate 0.0
STAT L2:bytes_written 0
STAT L2:bytes_read 0
STAT L2:total_bytes_read 0
STAT L2:avg_read_rate 0.0
STAT L2:total_avg_read_rate 0.0
STAT L2:gc_bytes_written 0
STAT L2:gc_avg_write_rate 0.0
STAT L2:gc_number_of_runs 0
STAT L2:gc_bytes_scanned 0
STAT L2:gc_bytes_freed 0
STAT L2:io_avg_read_duration 0
STAT L2:io_avg_read_size 0
STAT L2:compression_enabled true
STAT L2:compression_codec ZSTD
STAT L2:compression_level 3
STAT L2:compression_dictionary_enabled true
STAT L2:compression_dictionary_size 1048576
STAT L2:compressed_size 0
STAT L2:compression_block_size 8192
STAT L2:compression_keys_enabled true
STAT L2:compression_ratio 0.0
END
```

## Docker images

`Carrot Data` provides docker images in the Docker Hub repository for `amd64` and `arm64` platforms.

Pull `amd64` image:

```bash
docker pull carrotdata/memcarrot:latest-amd64
```

Pull `arm64` image:

```bash
docker pull carrotdata/memcarrot:latest-arm64
```

These images have the following default configurations:

```bash
# Memcarrot - specific
server.address=0.0.0.0
server.port=11211
workers.pool.size=2
tcp.buffer.size=8192

# Inherited from carrot cache
storage.size.max=4g
index.format.impl=com.carrotdata.cache.index.SubCompactBaseNoSizeWithExpireIndexFormat
recycling.selector.impl=com.onecache.core.controllers.MinAliveRecyclingSelector
tls.supported=true
save.on.shutdown=true
compression.enabled=true
vacuum.cleaner.interval=30
```

`Memcarrot` allows configuration properties to be overridden via environment variables, enabling easy configuration of Docker containers.
Example: start `Memcarrot` docker container with maximum cache size `16GB` and worker pool size - 8:

```bash
docker network create --driver bridge memcarrot_network
docker run --network memcarrot_network -d \
  --name "memcarrot" \
  -p 11211:11211 \
  -e workers.pool.size=8 \
  -e storage.size.max=16g \
  "carrotdata/memcarrot:latest-amd64"
```

Alternatively, you can provide an environment configuration file to the `docker run` command using the `--env-file` option:

```bash
docker network create --driver bridge memcarrot_network
docker run --network memcarrot_network -d \
  --name "memcarrot" \
  --env-file /path/to/env.list \
  -p 11211:11211 \
  "carrotdata/memcarrot:latest-amd64"
```

This method allows you to easily pass multiple environment variables to your container in one go, without manually specifying each variable. The environment file should contain key-value pairs in the format `KEY=VALUE`, with each variable on a new line. For example:

```bash
workers.pool.size=8
storage.size.max=16g
```

Using an environment configuration file is especially useful when dealing with complex setups that require numerous configuration options. It helps keep your `docker run` commands cleaner and more manageable, and it ensures that your environment variables can be versioned and shared across different environments (e.g., development, staging, production).

## Persistence

By default, `memcarrot` does not save data to disk upon server shutdown. To enable persistence, modify the following configuration setting:

```bash
save.on.shutdown=true
```

> **Note**: In the configuration file included with the `memcarrot` installation bundle, this option is already enabled.

When you shut down `memcarrot`—either by running `bin/memcarrot.sh stop` or by sending a SIGTERM (`kill pid`) signal—`memcarrot` saves all cache content and metadata to the `./data` directory. On the next startup, it will automatically load the data from the disk. If you want a fresh start, simply delete the entire `./data` directory before starting the server again.
