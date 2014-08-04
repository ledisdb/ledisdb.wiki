# Benchmark

## Environment

Mac mini Mid 2011

- Processor  2.3 GHz Intel Core i5
- Memory  8 GB 1333 MHz DDR3
- Software  OS X 10.9.4 (13E28)
- SSD 128 GB



## Configuration

- redis: close save and aof

- ssdb: close binlog manually below:

```
void BinlogQueue::add_log(char type, char cmd, const leveldb::Slice &key){
    tran_seq ++;
    //Binlog log(tran_seq, type, cmd, key);
    //batch.Put(encode_seq_key(tran_seq), log.repr());
}
```

- leveldb：

```
compression       = false
block_size        = 32KB
write_buffer_size = 64MB
cache_size        = 500MB
````


## Use Redis-Benchmark tool

### Redis 2.8

	$ redis-benchmark -p  6379   -n 50000 -t set,incr,get,lpush,lpop,lrange,mset -q  

```
SET: 35790.98 requests per second
GET: 38080.73 requests per second
INCR: 37341.30 requests per second
LPUSH: 30469.22 requests per second
LPOP: 30138.64 requests per second
LPUSH (needed to benchmark LRANGE): 33852.40 requests per second
LRANGE_100 (first 100 elements): 13123.36 requests per second
LRANGE_300 (first 300 elements): 6421.78 requests per second
LRANGE_500 (first 450 elements): 5177.06 requests per second
LRANGE_600 (first 600 elements): 4052.52 requests per second
MSET (10 keys): 25680.53 requests per second
```

### SSDB latest stable

	$ redis-benchmark -p 8888   -n 50000 -t set,incr,get,lpush,lpop,lrange,mset -q                                     

```
SET: 28490.03 requests per second
GET: 28264.55 requests per second
INCR: 27639.58 requests per second
LPUSH: 29342.72 requests per second
LPOP: 27624.31 requests per second
LPUSH (needed to benchmark LRANGE): 28851.70 requests per second
LRANGE_100 (first 100 elements): 935.94 requests per second
LRANGE_300 (first 300 elements): 356.72 requests per second
LRANGE_500 (first 450 elements): 244.56 requests per second
LRANGE_600 (first 600 elements): 181.29 requests per second
MSET (10 keys): 20449.90 requests per second
```


### LedisDB with goleveldb 

	$ redis-benchmark -p  6380   -n 50000 -t set,incr,get,lpush,lpop,lrange,mset -q                                     

```
SET: 27307.48 requests per second
GET: 29797.38 requests per second
INCR: 26867.28 requests per second
LPUSH: 22441.65 requests per second
LPOP: 23212.63 requests per second
LPUSH (needed to benchmark LRANGE): 24618.42 requests per second
LRANGE_100 (first 100 elements): 6460.78 requests per second
LRANGE_300 (first 300 elements): 2608.24 requests per second
LRANGE_500 (first 450 elements): 1881.54 requests per second
LRANGE_600 (first 600 elements): 1318.25 requests per second
MSET (10 keys): 14351.32 requests per second
```

### LedisDB with leveldb

	$ redis-benchmark -p  6380   -n 50000 -t set,incr,get,lpush,lpop,lrange,mset -q                                     

```
SET: 27442.37 requests per second
GET: 22094.56 requests per second
INCR: 18982.54 requests per second
LPUSH: 22624.43 requests per second
LPOP: 20807.32 requests per second
LPUSH (needed to benchmark LRANGE): 25601.64 requests per second
LRANGE_100 (first 100 elements): 7850.53 requests per second
LRANGE_300 (first 300 elements): 3296.20 requests per second
LRANGE_500 (first 450 elements): 2390.86 requests per second
LRANGE_600 (first 600 elements): 1849.25 requests per second
MSET (10 keys): 19936.21 requests per second
```


### LedisDB with rocksdb

	$ redis-benchmark -p  6380   -n 50000 -t set,incr,get,lpush,lpop,lrange,mset -q                                     

```
SET: 26638.25 requests per second
GET: 30102.35 requests per second
INCR: 25113.01 requests per second
LPUSH: 19833.40 requests per second
LPOP: 20424.84 requests per second
LPUSH (needed to benchmark LRANGE): 21294.72 requests per second
LRANGE_100 (first 100 elements): 7336.76 requests per second
LRANGE_300 (first 300 elements): 2961.73 requests per second
LRANGE_500 (first 450 elements): 2227.87 requests per second
LRANGE_600 (first 600 elements): 1767.60 requests per second
MSET (10 keys): 19455.25 requests per second
```

### LedisDB with lmdb

	$ redis-benchmark -p  6380   -n 50000 -t set,incr,get,lpush,lpop,lrange,mset -q                                     

```
SET: 26852.85 requests per second
GET: 29761.91 requests per second
INCR: 27027.03 requests per second
LPUSH: 26096.03 requests per second
LPOP: 24084.78 requests per second
LPUSH (needed to benchmark LRANGE): 24875.62 requests per second
LRANGE_100 (first 100 elements): 7399.73 requests per second
LRANGE_300 (first 300 elements): 3150.60 requests per second
LRANGE_500 (first 450 elements): 2514.84 requests per second
LRANGE_600 (first 600 elements): 1892.22 requests per second
MSET (10 keys): 20764.12 requests per second
```


## Use Ledis-Benchmark tool

### Redis 2.8

	$ ledis-benchmark -n 3000 -port=6379                                                                  

```
set: 27012.73 requests per second
incr: 34305.81 requests per second
get: 31517.71 requests per second
rpush: 30526.88 requests per second
lrange: 29262.62 requests per second
lrange: 19338.99 requests per second
lrange: 11744.58 requests per second
lpop: 31329.47 requests per second
hset: 28329.03 requests per second
hget: 27937.09 requests per second
hincrby: 30105.63 requests per second
hdel: 28547.79 requests per second
zadd: 29335.08 requests per second
zincrby: 27166.90 requests per second
zrange: 31169.20 requests per second
zrangebyscore: 24487.11 requests per second
zrevrange: 28239.99 requests per second
zrevrangebyscore: 28556.51 requests per second
zrem: 30771.39 requests per second
```

### SSDB latest stable

	$ ledis-benchmark -n 3000 -port=8888                                                                  

```
set: 23921.63 requests per second
incr: 23618.85 requests per second
get: 24696.15 requests per second
rpush: 25596.02 requests per second
lrange: 7171.08 requests per second
lrange: 1762.47 requests per second
lrange: 1002.22 requests per second
lpop: 25992.80 requests per second
hset: 26805.23 requests per second
hget: 23396.95 requests per second
hincrby: 25858.99 requests per second
hdel: 25756.50 requests per second
zadd: 26697.49 requests per second
zincrby: 20424.08 requests per second
zrange: 6129.14 requests per second
zrangebyscore: 5979.09 requests per second
zrevrange: 256.82 requests per second
zrevrangebyscore: 229.75 requests per second
zrem: 25855.00 requests per second
```

### LedisDB with goleveldb 

	$ ledis-benchmark -n 3000 -port=6380                                                                                

```
set: 25429.22 requests per second
incr: 24246.74 requests per second
get: 27537.03 requests per second
rpush: 23023.43 requests per second
lrange: 17994.29 requests per second
lrange: 8379.71 requests per second
lrange: 4911.44 requests per second
lpop: 22619.82 requests per second
hset: 24508.36 requests per second
hget: 25552.39 requests per second
hincrby: 22600.28 requests per second
hdel: 21110.74 requests per second
zadd: 18951.49 requests per second
zincrby: 21061.80 requests per second
zrange: 671.16 requests per second
zrangebyscore: 632.90 requests per second
zrevrange: 59.08 requests per second
zrevrangebyscore: 20.38 requests per second
zrem: 22026.00 requests per second
```

### LedisDB with leveldb

	$ ledis-benchmark -n 3000 -port=6380                                                                                

```
set: 24077.37 requests per second
incr: 24395.03 requests per second
get: 21779.10 requests per second
rpush: 22922.70 requests per second
lrange: 17567.00 requests per second
lrange: 8601.56 requests per second
lrange: 5115.64 requests per second
lpop: 22971.71 requests per second
hset: 24242.79 requests per second
hget: 26686.95 requests per second
hincrby: 22310.29 requests per second
hdel: 22090.89 requests per second
zadd: 21119.30 requests per second
zincrby: 21736.81 requests per second
zrange: 3222.83 requests per second
zrangebyscore: 3180.91 requests per second
zrevrange: 118.70 requests per second
zrevrangebyscore: 44.19 requests per second
zrem: 21997.11 requests per second
```

### LedisDB with rocksdb

	$ ledis-benchmark -n 3000 -port=6380                                                                                

```
set: 25269.10 requests per second
incr: 24289.25 requests per second
get: 27176.58 requests per second
rpush: 23541.83 requests per second
lrange: 18287.84 requests per second
lrange: 8381.75 requests per second
lrange: 5082.11 requests per second
lpop: 21977.15 requests per second
hset: 24360.25 requests per second
hget: 28050.94 requests per second
hincrby: 23032.09 requests per second
hdel: 21171.07 requests per second
zadd: 19556.10 requests per second
zincrby: 21915.17 requests per second
zrange: 5386.90 requests per second
zrangebyscore: 5199.97 requests per second
zrevrange: 127.89 requests per second
zrevrangebyscore: 115.12 requests per second
zrem: 21335.86 requests per second
```

### LedisDB with lmdb

	$ ledis-benchmark -n 3000 -port=6380                                                                                

```
set: 23987.90 requests per second
incr: 24791.43 requests per second
get: 25447.90 requests per second
rpush: 23869.03 requests per second
lrange: 17630.86 requests per second
lrange: 8507.26 requests per second
lrange: 5115.74 requests per second
lpop: 22000.95 requests per second
hset: 23354.64 requests per second
hget: 27072.38 requests per second
hincrby: 24027.73 requests per second
hdel: 23240.89 requests per second
zadd: 21555.89 requests per second
zincrby: 23618.73 requests per second
zrange: 25097.35 requests per second
zrangebyscore: 25103.04 requests per second
zrevrange: 24617.92 requests per second
zrevrangebyscore: 23822.57 requests per second
zrem: 23467.32 requests per second
```

## Conclusion

1) `LedisDB` is little slower than `Redis` or `SSDB`, some reasons may cause it:

  + Go is fast, but not faster than c/c++.
  + LedisDB uses `cgo` to call leveldb, a big cost.

2)  **Rocksdb** is not faster than what we expect, maybe the reason of not appropriate configuration.
    Even of the developers of Rocksdb  admitted that [they don't fully understand the effect of each  configuration change.](https://github.com/facebook/rocksdb/wiki/RocksDB-Tuning-Guide#final-thoughts)

3)  Generally, among the storage engines supported by ledisdb, **lmdb** performs better than the other threes, espeically zrange* operations.


However, **LedisDB is still an alternative NoSQL in production for you.**