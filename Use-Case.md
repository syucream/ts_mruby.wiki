# Use Case

There are some examples on `example/` directory.

## Hello world

* unified_hello.rb

```ruby
if server_name == "NGINX"
  Server = Nginx
elsif server_name == "Apache"
  Server = Apache
elsif server_name == "ApacheTrafficServer"
  Server = ATS
end

Server::rputs "Hello #{Server::module_name}/#{Server::module_version} world!"
# mod_mruby => "Hello mod_mruby/0.9.3 world!"
# ngx_mruby => "Hello ngx_mruby/0.0.1 world!"
# ts_mruby  => "Hello ts_mruby/0.0.1 world!"
```

* remap.config

```
map /test http://127.0.0.1/ @plugin=ts_mruby.so @pparam=etc/trafficserver/unified_hello.rb
```

## Load balancing

* Randomize a target host of ATS origin server.

```ruby
backends = [
  "127.0.0.1:8001",
  "127.0.0.1:8002",
  "127.0.0.1:8003",
]
upstream = ATS::Upstream.new
upstream.server = backends[rand(backends.length)]
```

## Header rewriting (An alternative of [Header Rewrite Plugin](https://trafficserver.readthedocs.io/en/latest/admin-guide/plugins/header_rewrite.en.html))

```ruby
r = ATS::Request.new
conn = ATS::Connection.new
r.headers_in["X-ATS-Plugin"] = "ts_mruby"
r.headers_in["X-Forwarded-For"] = conn.remote_ip
r.headers_in.delete("Cookie")
```

## Regexp base reverse proxy rule (An alternative of [Regex Remap Plugin](https://trafficserver.readthedocs.io/en/latest/admin-guide/plugins/regex_remap.en.html))

TBD...

## Flexible overriding configuratrions (An alternative of [Configuration Remap Plugin](https://trafficserver.readthedocs.io/en/latest/admin-guide/plugins/conf_remap.en.html))

TBD...

## Change to maintenance mode with Redis

Ready to write ...

## Markdown Web Page

???

## Output Filter Convering Markdown to HTML

## Image resizer

See https://github.com/syucream/ts_mruby/tree/master/examples/resizer
