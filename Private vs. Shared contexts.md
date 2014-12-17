When using the VMOD and calling ``redis.init()`` you choose between using 'private contexts' or 'shared contexts'. 

When using **private contexts** Redis connections (i.e. contexts) are local to each Varnish worker thread. This is great because each worker has its own local connections (i.e. there is not extra thread contention when executing Redis queries); however, depending on the workload of your Varnish servers, and the number of different Redis instances you need to access to from your VCL, that number of connections could be too much.

Using **shared contexts** is the alternative: Redis connections are shared between all Varnish workers threads using one or more pools. Obviously this adds extra thread contention, which may seriously harm the performance of your caching layer if the pools are not correctly dimensioned. On the other hand, this way you can limit the number of Redis connections created by the VMOD.

@davidfb and me crunched some numbers that may help you understand the performance differences between private and shared contexts. Please, beware **this is not a serious benchmark**, but it's definitely something which your may want to consider.

Scenario
========

- Ubuntu Trusty, Intel Core i3-3220 CPU @ 3.30GHz × 4 (64 bits), 7.5GB RAM.
- Varnish Cache 3.0.6 (default configuration).
- Redis 2.8.18 (persistence disabled).

Results
=======

Remote server
-------------

- First row shows performance metrics when no Redis queries are executed.
- ``ab -k -n 1000000 -c 400 http://192.168.4.197:6081/``

| Shared ctxs | Max ctxs | # Varnish workers | # Redis conns | HTTP reqs / sec | msec / HTTP req |
| :---------: | -------: | ----------------: | ------------: | --------------: | --------------: |
| -           | -        | 65                | -             | 8418            | 47.517          |
| NO          | 1        | 347               | 347           | 8108            | 49.336          |
| YES         | 1000     | 290               | 290           | 7789            | 51.355          |
| YES         | 500      | 252               | 252           | 7908            | 50.580          |
| YES         | 400      | 218               | 218           | 7935            | 50.408          |
| YES         | 300      | 204               | 204           | 8173            | 48.944          |
| YES         | 200      | 222               | 200           | 7606            | 52.587          |
| YES         | 150      | 218               | 150           | 8088            | 49.454          |
| YES         | 100      | 216               | 100           | 8095            | 49.413          |
| YES         | 50       | 205               | 50            | 8281            | 48.305          |
| YES         | 25       | 192               | 25            | 8515            | 46.978          |
| YES         | 13       | 192               | 13            | 8004            | 49.975          |
| YES         | 6        | 207               | 6             | 7872            | 50.810          |
| YES         | 3        | 244               | 3             | 8271            | 48.363          |
| YES         | 2        | 325               | 2             | 7943            | 50.362          |
| YES         | 1        | 434               | 1             | 5851            | 68.370          |

Local server
------------

- First row shows performance metrics when no Redis queries are executed.
- ``ab -k -n 2000000 -c 400 http://127.0.0.1:6081/``

| Shared ctxs | Max ctxs | # Varnish workers | # Redis conns | HTTP reqs / sec | msec / HTTP req |
| :---------: | -------: | ----------------: | ------------: | --------------: | --------------: |
| -           | -        | 105               | -             | 25993           | 15.389          |
| NO          | 1        | 201               | 201           | 14617           | 27.366          |
| YES         | 1000     | 193               | 186           | 14002           | 28.568          |
| YES         | 500      | 191               | 183           | 13971           | 28.631          |
| YES         | 400      | 201               | 194           | 13959           | 28.655          |
| YES         | 300      | 206               | 179           | 14059           | 28.452          |
| YES         | 200      | 227               | 201           | 13925           | 28.725          |
| YES         | 150      | 196               | 150           | 14053           | 28.465          |
| YES         | 100      | 195               | 100           | 13932           | 28.711          |
| YES         | 50       | 188               | 50            | 14609           | 27.381          |
| YES         | 25       | 180               | 25            | 14373           | 27.830          |
| YES         | 13       | 285               | 13            | 13698           | 29.203          |
| YES         | 6        | 432               | 6             | 12643           | 31.637          |
| YES         | 3        | 455               | 3             | 10523           | 38.012          |
| YES         | 2        | 450               | 2             | 8962            | 44.635          |
| YES         | 1        | 447               | 1             | 5582            | 71.663          |

VCL
===

```
import std;
import redis;

backend default {
    .host = "127.0.0.1";
    .port = "80";
}

sub vcl_init {
    redis.init("main", "127.0.0.1:6379", 500, 0, false, 1);
}

sub vcl_recv {
    redis.command("SET");
    redis.push("foo");
    redis.push("Hello world!");
    redis.execute();
    if (!redis.reply_is_status()) {
        std.syslog(6, "500");
        error 500;
    }
    redis.free();

    redis.command("GET");
    redis.push("foo");
    redis.execute();
    if (!redis.reply_is_string()) {
        std.syslog(6, "501");
        error 501;
    }
    redis.free();

    redis.command("EVAL");
    redis.push({"
        redis.call('SET', KEYS[1], ARGV[1]);
        redis.call('EXPIRE', KEYS[1], ARGV[2]);
    "});
    redis.push("1");
    redis.push("bar");
    redis.push(req.xid);
    redis.push("1");
    redis.execute();
    if (!redis.reply_is_nil()) {
        std.syslog(6, "502");
        error 502;
    }
    redis.free();

    error 200;
}

sub vcl_error {
    synthetic "";
    return (deliver);    
}
```