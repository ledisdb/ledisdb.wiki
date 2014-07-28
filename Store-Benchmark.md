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
SET: 32679.74 requests per second
GET: 32786.88 requests per second
INCR: 32894.74 requests per second
LPUSH: 32467.53 requests per second
LPOP: 29239.77 requests per second
LPUSH (needed to benchmark LRANGE): 31948.88 requests per second
LRANGE_100 (first 100 elements): 7855.46 requests per second
LRANGE_300 (first 300 elements): 3294.89 requests per second
LRANGE_500 (first 450 elements): 2326.66 requests per second
LRANGE_600 (first 600 elements): 1775.57 requests per second
MSET (10 keys): 17730.50 requests per second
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
