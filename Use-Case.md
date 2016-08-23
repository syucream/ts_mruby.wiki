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

TBD...

## Header rewriting (It can replace [Header Rewrite Plugin](https://trafficserver.readthedocs.io/en/latest/admin-guide/plugins/header_rewrite.en.html), maybe...)

TBD...

## Regexp base reverse proxy rule (It can replace [Regex Remap Plugin](https://trafficserver.readthedocs.io/en/latest/admin-guide/plugins/regex_remap.en.html), maybe...)

TBD...

## Flexible overriding configuratrions (It can replace [Configuration Remap Plugin](https://trafficserver.readthedocs.io/en/latest/admin-guide/plugins/conf_remap.en.html), maybe...)

TBD...

## Change to maintenance mode with Redis

???

## Markdown Web Page

???

## Output Filter Convering Markdown to HTML

## Image resizer

TBD...
