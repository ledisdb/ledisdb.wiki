LedisDB now supports multi database as backend.

Using redis-benchmark:

```
redis-benchmark -n 10000 -t set,incr,get,lpush,lpop,lrange,mset -q
```

## LevelDB

```
SET: 32573.29 requests per second
GET: 33222.59 requests per second
INCR: 32786.88 requests per second
LPUSH: 33222.59 requests per second
LPOP: 29325.51 requests per second
LPUSH (needed to benchmark LRANGE): 33003.30 requests per second
LRANGE_100 (first 100 elements): 9727.63 requests per second
LRANGE_300 (first 300 elements): 3926.19 requests per second
LRANGE_500 (first 450 elements): 2752.55 requests per second
LRANGE_600 (first 600 elements): 2027.99 requests per second
MSET (10 keys): 22883.29 requests per second
```

## GoLevelDB

```
SET: 39840.64 requests per second
GET: 37453.18 requests per second
INCR: 34843.21 requests per second
LPUSH: 37174.72 requests per second
LPOP: 40160.64 requests per second
LPUSH (needed to benchmark LRANGE): 40983.61 requests per second
LRANGE_100 (first 100 elements): 15600.62 requests per second
LRANGE_300 (first 300 elements): 8382.23 requests per second
LRANGE_500 (first 450 elements): 6101.28 requests per second
LRANGE_600 (first 600 elements): 4826.25 requests per second
MSET (10 keys): 28328.61 requests per second
```

## LMDB

```
SET: 31948.88 requests per second
GET: 32573.29 requests per second
INCR: 32258.06 requests per second
LPUSH: 32573.29 requests per second
LPOP: 32679.74 requests per second
LPUSH (needed to benchmark LRANGE): 33222.59 requests per second
LRANGE_100 (first 100 elements): 10131.71 requests per second
LRANGE_300 (first 300 elements): 4111.84 requests per second
LRANGE_500 (first 450 elements): 2962.96 requests per second
LRANGE_600 (first 600 elements): 2174.86 requests per second
MSET (10 keys): 32362.46 requests per second
```

## RocksDB

```
SET: 31347.96 requests per second
GET: 33333.33 requests per second
INCR: 32573.29 requests per second
LPUSH: 32362.46 requests per second
LPOP: 29498.53 requests per second
LPUSH (needed to benchmark LRANGE): 32679.74 requests per second
LRANGE_100 (first 100 elements): 9661.84 requests per second
LRANGE_300 (first 300 elements): 3806.62 requests per second
LRANGE_500 (first 450 elements): 2830.46 requests per second
LRANGE_600 (first 600 elements): 2048.34 requests per second
MSET (10 keys): 17953.32 requests per second
```