When using the VMOD and calling ``redis.init()`` you choose between using 'private contexts' or 'shared contexts'. 

When using **private contexts** Redis connections (i.e. contexts) are local to each Varnish worker thread. This is great because each worker has its own local connections (i.e. there is not extra thread contention when executing Redis queries); however, depending on the workload of your Varnish servers, and the number of different Redis instances you need to access to from your VCL, that number of connections could be too much.

Using **shared contexts** is the alternative: Redis connections are shared between all Varnish workers threads using one or more pools. Obviously this adds extra thread contention, which may seriously harm the performance of your caching layer if the pools are not correctly dimensioned. On the other hand, this way you can limit the number of Redis connections created by the VMOD.

@davidfb and me crunched some numbers that may help you understand the performance differences between private and shared contexts. Please, beware **this is not a serious benchmark**, but it's definitely something which your may want to consider.

Scenario
========

- Ubuntu Trusty, Intel Core i3-3220 CPU @ 3.30GHz × 4 (64 bits), 7.5GB RAM.
- Varnish Cache 3.0.6 (default configuration).
- Redis 2.8.18 (persistence disabled).
- Warming up + ``siege -q -b -c 400 -t 60S http://192.168.4.197:6081/``

Results
=======

- First row shows performance metrics when no Redis queries are executed.

| Shared ctxs | Max ctxs | # Varnish workers | # Redis conns | HTTP reqs / sec | 
| :---------: | -------: | ----------------: | ------------: | --------------: |
| -           | -        | 85                | -             | 9124            |
| NO          | 1        | 372               | 372           | 8860            |
| YES         | 1000     | 359               | 358           | 8895            |
| YES         | 500      | 384               | 383           | 8553            |
| YES         | 400      | 366               | 365           | 8977            |
| YES         | 300      | 368               | 300           | 8966            |
| YES         | 200      | 364               | 200           | 8980            |
| YES         | 100      | 350               | 100           | 9154            |
| YES         | 50       | 353               | 50            | 9142            |
| YES         | 25       | 367               | 25            | 9283            |
| YES         | 10       | 345               | 10            | 9042            |
| YES         | 5        | 337               | 5             | 8978            |
| YES         | 4        | 348               | 4             | 9048            |
| YES         | 3        | 369               | 3             | 8952            |
| YES         | 2        | 409               | 2             | 8611            |
| YES         | 1        | 428               | 1             | 5875            |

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
    #redis.init("main", "127.0.0.1:6379", 500, 0, false, 1);
    #redis.init("main", "127.0.0.1:6379", 500, 0, true, 1000);
    #redis.init("main", "127.0.0.1:6379", 500, 0, true, 500);
    #redis.init("main", "127.0.0.1:6379", 500, 0, true, 400);
    #redis.init("main", "127.0.0.1:6379", 500, 0, true, 500);
    #redis.init("main", "127.0.0.1:6379", 500, 0, true, 200);
    #redis.init("main", "127.0.0.1:6379", 500, 0, true, 100);
    #redis.init("main", "127.0.0.1:6379", 500, 0, true, 50);
    #redis.init("main", "127.0.0.1:6379", 500, 0, true, 25);
    #redis.init("main", "127.0.0.1:6379", 500, 0, true, 10);
    #redis.init("main", "127.0.0.1:6379", 500, 0, true, 5);
    #redis.init("main", "127.0.0.1:6379", 500, 0, true, 4);
    #redis.init("main", "127.0.0.1:6379", 500, 0, true, 3);
    #redis.init("main", "127.0.0.1:6379", 500, 0, true, 2);
    #redis.init("main", "127.0.0.1:6379", 500, 0, true, 1);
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