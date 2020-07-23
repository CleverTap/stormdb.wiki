StormDB was benchmarked against RocksDB (one which we all love and use). RocksDB was chosen as it appeared to be the fastest before we came up with StormDB.

# Environment
## Hardware
- AWS EC2 m6g.4xlarge (64 GB RAM, 16 vCPU)
- AWS Graviton2 ARM 64-bit

## Software
### JVM
```
openjdk version "1.8.0_252"
OpenJDK Runtime Environment (build 1.8.0_252-b09)
OpenJDK 64-Bit Server VM (build 25.252-b09, mixed mode)
```

### Additional
- JMH was used to produce these results

# Results
We ran a small benchmark for **100 million** **4 byte keys** with **28 byte values**, and the results are shown below:

### Iteration
<img src="https://raw.githubusercontent.com/CleverTap/stormdb/master/static/iteration_28_bytes_100m.svg"/>

### Random
<img src="https://raw.githubusercontent.com/CleverTap/stormdb/master/static/random_28_bytes_100m.svg"/>
