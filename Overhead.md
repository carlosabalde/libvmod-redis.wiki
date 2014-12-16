
Results
=======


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
