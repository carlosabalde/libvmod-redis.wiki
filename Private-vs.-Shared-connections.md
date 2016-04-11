When using the VMOD and calling ``.db()`` you choose between using 'private connections' or 'shared connections'. 

When using **private connections** Redis connections are local to each Varnish worker thread. This is great because each worker has its own local connections (i.e. there is not extra thread contention when executing Redis queries); however, depending on the workload of your Varnish servers, and the number of different Redis instances you need to access to from your VCL, that number of connections could be too much.

Using **shared connections** is the alternative: Redis connections are shared between all Varnish workers threads using one or more pools. Obviously this adds extra thread contention, which may seriously harm the performance of your caching layer if the pools are not correctly dimensioned. On the other hand, this way you can limit the number of Redis connections created by the VMOD.

@davidfb and me crunched some numbers that may help you understand the performance differences between private and shared connections. Please, beware **this is not a serious benchmark**, but it's definitely something which your may want to consider.

Scenario
========

- Ubuntu Trusty, Intel Core i3-3220 CPU @ 3.30GHz × 4 (64 bits), 7.5GB RAM.
- Varnish Cache 4.0.3 (default configuration).
- Redis 3.0.6 (single server & persistence disabled).
- Warming up + ``siege -q -b -c 400 -t 60S http://192.168.4.104:6081/``

Results
=======

- First row shows performance metrics when no Redis queries are executed.

| Shared conns | Max ctxs | # Varnish workers | # Redis conns | HTTP reqs / sec |  Blocked workers |
| :----------: | -------: | ----------------: | ------------: | --------------: | ---------------: |
| -            | -        | 769               | -             | 10471           | -                |
| NO           | 1        | 804               | 803           | 8182            | -                |
| YES          | 1000     | 804               | 405           | 8172            | 0                |
| YES          | 500      | 811               | 406           | 8201            | 0                |
| YES          | 400      | 803               | 400           | 8169            | 0                |
| YES          | 300      | 805               | 300           | 8239            | 1299K            |
| YES          | 200      | 800               | 200           | 8103            | 1354K            |
| YES          | 100      | 801               | 100           | 8152            | 1675K            |
| YES          | 50       | 799               | 50            | 8428            | 1664K            |
| YES          | 25       | 811               | 25            | 8725            | 1840K            |
| YES          | 10       | 794               | 10            | 9153            | 1876K            |
| YES          | 5        | 810               | 5             | 9244            | 1845K            |
| YES          | 4        | 804               | 4             | 9133            | 2035K            |
| YES          | 3        | 744               | 3             | 8824            | 2063K            |
| YES          | 2        | 685               | 2             | 7711            | 1689K            |
| YES          | 1        | 551               | 1             | 4933            | 1077K            |

VCL
===

```
vcl 4.0;

import std;
import redis;

backend default {
    .host = "127.0.0.1";
    .port = "80";
}

sub vcl_init {
    #new db = redis.db("127.0.0.1:6379", 500, 0, 0, 0, false, 1, false, 0);
    #new db = redis.db("127.0.0.1:6379", 500, 0, 0, 0, true, 1000, false, 0);
    #new db = redis.db("127.0.0.1:6379", 500, 0, 0, 0, true, 500, false, 0);
    #new db = redis.db("127.0.0.1:6379", 500, 0, 0, 0, true, 400, false, 0);
    #new db = redis.db("127.0.0.1:6379", 500, 0, 0, 0, true, 300, false, 0);
    #new db = redis.db("127.0.0.1:6379", 500, 0, 0, 0, true, 200, false, 0);
    #new db = redis.db("127.0.0.1:6379", 500, 0, 0, 0, true, 100, false, 0);
    #new db = redis.db("127.0.0.1:6379", 500, 0, 0, 0, true, 50, false, 0);
    #new db = redis.db("127.0.0.1:6379", 500, 0, 0, 0, true, 25, false, 0);
    #new db = redis.db("127.0.0.1:6379", 500, 0, 0, 0, true, 10, false, 0);
    #new db = redis.db("127.0.0.1:6379", 500, 0, 0, 0, true, 5, false, 0);
    #new db = redis.db("127.0.0.1:6379", 500, 0, 0, 0, true, 4, false, 0);
    #new db = redis.db("127.0.0.1:6379", 500, 0, 0, 0, true, 3, false, 0);
    #new db = redis.db("127.0.0.1:6379", 500, 0, 0, 0, true, 2, false, 0);
    #new db = redis.db("127.0.0.1:6379", 500, 0, 0, 0, true, 1, false, 0);
}

sub vcl_recv {
    return (synth(200, "OK"));
}

sub vcl_synth {
    if (req.url == "/stats") {
        synthetic(db.stats());
    } else {
        db.command("SET");
        db.push("foo");
        db.push("Hello world!");
        db.execute();
        if (!db.reply_is_status()) {
            std.syslog(6, "500");
            set resp.status = 500;
        }
        db.free();

        db.command("GET");
        db.push("foo");
        db.execute();
        if (!db.reply_is_string()) {
            std.syslog(6, "501");
            set resp.status = 501;
        }
        db.free();

        db.command("EVAL");
        db.push({"
            redis.call('SET', KEYS[1], ARGV[1]);
            redis.call('EXPIRE', KEYS[1], ARGV[2]);
        "});
        db.push("1");
        db.push("bar");
        db.push(req.xid);
        db.push("1");
        db.execute();
        if (!db.reply_is_nil()) {
            std.syslog(6, "502");
            set resp.status = 502;
        }
        db.free();

        synthetic("");
    }

    return (deliver);
}
```
