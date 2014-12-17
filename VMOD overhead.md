VCL is a domain-specific language designed to define Varnish request handling and caching policies. VMODs are extensions useful to extend what you can do using VCL; for example, accessing to a key-value database like Redis. However, **it's important to understand the implications of using a VMOD, specially how a VMOD can degrade the performance of your caching layer**.

@davidfb and me crunched some numbers that may help you understand the impact of integrating queries to a Redis database in your VCL logic. Please, beware **this is not a serious benchmark**, but it's definitely something which your may want to consider.

Scenario
========

- Ubuntu Trusty, Intel Core i3-3220 CPU @ 3.30GHz × 4 (64 bits), 7.5GB RAM.
- Varnish Cache 3.0.6 (default configuration).
- Redis 2.8.18 (persistence disabled).
- Redis VMOD using private contexts.
- ``ab -k -n 2000000 -c 400 http://127.0.0.1:6081/``

Results
=======

HTTP reqs / sec
---------------

| # cmds  | SET      | GET      | EVAL     |
| :-----: | -------: | -------: | -------: |
|    0    | 29028    | 29028    | 29028    |
|    1    | 21551    | 21831    | 20164    |
|    2    | 19130    | 19394    | 16688    |
|    4    | 15481    | 15976    | 10275    |

msec / HTTP req
---------------

| # cmds  | SET      | GET      | EVAL     |
| :-----: | -------: | -------: | -------: |
|    0    | 13.779   | 13.779   | 13.779   |
|    1    | 18.560   | 18.322   | 19.837   |
|    2    | 20.909   | 20.624   | 23.969   |
|    4    | 25.838   | 25.036   | 38.928   |

VCL
===

```
import redis;

backend default {
    .host = "127.0.0.1";
    .port = "80";
}

sub vcl_init {
    redis.init("main", "127.0.0.1:6379", 500, 0, false, 1);
}

sub vcl_recv {
    #redis.command("SET");
    #redis.push("foo");
    #redis.push("Hello world!");
    #redis.execute();
    #redis.free();

    #redis.command("GET");
    #redis.push("foo");
    #redis.execute();
    #redis.free();

    #redis.command("EVAL");
    #redis.push({"
    #    redis.call('SET', KEYS[1], ARGV[1]);
    #    redis.call('EXPIRE', KEYS[1], ARGV[2]);
    #"});
    #redis.push("1");
    #redis.push("foo");
    #redis.push(req.xid);
    #redis.push("1");
    #redis.execute();
    #redis.free();

    error 200;
}

sub vcl_error {
    synthetic "";
    return (deliver);    
}
```
