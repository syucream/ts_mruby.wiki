# Directives to use ts_mruby

ts_mruby provides two loading methods, global plugin and remap plugin.

## global plugin

If you expect that ts_mruby effects all of requests/responses, you use it as global plugin by modifying [plugin.config](https://trafficserver.readthedocs.io/en/latest/admin-guide/files/plugin.config.en.html).
You can write this config below format:
```
ts_mruby.so etc/trafficserver/unified_hello.rb
```

## remap plugin

If you expect that ts_mruby effects specified requests/responses, you use it as remap plugin by modifying [remap.config](https://trafficserver.readthedocs.io/en/latest/admin-guide/files/remap.config.en.html).
You can write this config below format:
```
# Effect only accesses to /test
map /test http://127.0.0.1/ @plugin=ts_mruby.so @pparam=etc/trafficserver/unified_hello.rb
```