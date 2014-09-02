
These benchmark measures LedisDB performance using leveldb and rocksdb as storage engine respectively.



## Setup

All of the benchmarks are run on the same machine. Here are the details of the test setup:

+ Mac mini Mid 2011
+ Processor 2.3 GHz Intel Core i5
+ Memory 8 GB 1333 MHz DDR3
+ Software OS X 10.9.4 (13E28)
+ SSD 128 GB

System configuration:

+ ulimit -n 16380  ( for max open files)

Configuration of both  Leveldb and  Rocksdb   inside LedisDB:

```

[leveldb]
compression = false
block_size = 32768
write_buffer_size = 67108864
cache_size = 524288000
max_open_files = 102400
```

Notice: 

+ the leveldb version is the modified one by siddontang, [details]( https://github.com/siddontang/ledisdb/wiki/leveldb-source-modification)
+ rocksdb compiles using  `make shared_lib` .



## Test Results

### Write performance tests

Here we only make tests for K/V, ZSet , which we use in our production environment mostly.

Descriptions:

1. For K/V data structure,  100 million keys; each key is of size 8 bytes, each value is of size 100 bytes.
2. For ZSet, a key with 100 million score/member pairs; both score and member share the same size of 8 bytes.
3. Both of the above two data structures, use 50 clients  to insert data simultaneously.
4. Both of the above two data structures, share the almost same data size  of 18GB (no data compaction).

What we care about:

1. Time consuming
2. I/O
3. CPU & Memory usage

#### Results:


1. Time consuming 

+ KV 

```
LedisDB-leveldb:   4177s
LedisDB-rocksdb: 5706s
```

+ ZSet:

```
LedisDB-leveldb: 11679s
LedisDB-rocksdb: 12587
```



Bar chart of time consuming:

![](http://i.imgur.com/NiTYIy5.jpg)



Line chart of time-consuming of  LedisDB-leveldb and LedisDB-rocksdb (every 10million keys):

![](http://i.imgur.com/zc5Nn8y.jpg)



Line chart of requests of   LedisDB-leveldb and LedisDB-rocksdb (every 10million keys):


![](http://i.imgur.com/wHyT1pG.jpg)


CPU USAGE：

+ LedisDB-leveldb

![ LedisDB-leveldb](http://i.imgur.com/ORkspkJ.jpg)
 
+ LedisDB-rocksdb

![LedisDB-rocksdb](http://i.imgur.com/rlaSVAH.jpg)


MEMORY USAGE：

+ LedisDB-leveldb

![LedisDB-leveldb](http://i.imgur.com/rlaSVAH.jpg)

+ LedisDB-rocksdb

![LedisDB-rocksdb](http://i.imgur.com/INYUzh9.jpg)

I/O:

+ LedisDB-leveldb

![](http://i.imgur.com/0NNrbDw.jpg)
 
+ LedisDB-rocksdb

![](http://i.imgur.com/LSC5LBY.jpg)


### Read performance tests


Descriptions:

1. The data we test for is from the write performance part.
2. For K/V, Scan the entire db to get all the K/V keys, and then `get` the value.
3. For ZSet, `zrange` all the member with limit-counting, and then ‘zscore’ every member.


What we care about:

1. Time consuming
2. I/O
3. CPU & Memory usage


#### Results


##### K/V

```
LedisDB-leveldb:  12,409s, average 8,058 keys/s
LedisDB-rocksdb:  12,767s, average 7,832 keys/s
```

CPU Usage:


![](http://i.imgur.com/ppLFLOx.jpg)



Memory Usage:


![](http://i.imgur.com/OL1SH47.jpg)




I/O:

+ LedisDB-leveldb-kv

![](http://i.imgur.com/GmkTgze.jpg)


+ LedisDB-rocksdb-kv

![](http://i.imgur.com/08MwvMu.jpg)



---


##### ZSet



```
LedisDB-leveldb:  7, 378s, average 13, 550 member/sec
LedisDB-rocksdb:  7, 683, average 13, 015 member/sec
```


CPU Usage:

![](http://i.imgur.com/oMf7eqW.jpg)





MEMORY Usage:

![](http://i.imgur.com/SAhQVpq.jpg)



I/O:

+ LedisDB-leveldb-zset

![](http://i.imgur.com/sF3Jz0h.jpg)


+ LedisDB-rocksdb-zset

![](http://i.imgur.com/xYOohOF.jpg)



## Summary


1. The write performance of LedisDB-leveldb is faster than LedisDB-rocksdb.
2. The read performance of LedisDB-leveldb is faster than LedisDB-rocksdb, but LedisDB-rocksdb’s seems more smoothly.
3. Both the performance of the above two DBs are acceptable for our pruduction.  