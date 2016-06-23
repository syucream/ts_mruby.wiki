# Note

Some items have below labels:

* `[apache]` means this class/method works similar behavior to `mod_mruby`
* `[ngx]` means this class/method works similar behavior to `ngx_mruby`
* `[ex]` means this class/method is experimental yet

# Class for ts_mruby

- [Kernel Class](https://github.com/syucream/ts_mruby/wiki/Class-and-Method#kernel-class)
- [ATS Class](https://github.com/syucream/ts_mruby/wiki/Class-and-Method#ats-class)
- [ATS::Request Class](https://github.com/syucream/ts_mruby/wiki/Class-and-Method#atsrequest-class)
- [ATS::Connection Class](https://github.com/syucream/ts_mruby/wiki/Class-and-Method#atsconnection-class)
- ATS::Headers_in Class
- ATS::Headers_out Class: TDB
- ATS::Upstream Class: TDB

## Kernel Class

### Method

#### get_server_class

XXX Unsupported yet.

#### server_name [apache][ngx]

get server software name
```ruby
if server_name == "NGINX"
  Server = Nginx
elsif server_name == "Apache"
  Server = Apache
elsif server_name == "ApacheTrafficServer"
  Server = ATS
end
```

## ATS Class

### Method

#### ATS.rputs

create response text
```ruby
ATS.rputs "hello ts_mruby world!"
```

#### ATS.echo

create response text which is terminated with a newline
```ruby
ATS.echo "hello ts_mruby world!"
```
is equal to
```ruby
ATS.rputs "hello ts_mruby world!¥n"
```

#### ATS.return

return ATS status code
```ruby
return ATS::HTTP_SERVICE_UNAVAILABLE
```

#### ATS.send_header

alias ``ATS.return``

#### ATS.errlogger

logging to error.log

```ruby
ATS.errlogger ATS::LOG_ERR, "ts_mruby error!"
```

#### ATS.module_name

```ruby
ATS.echo ATS.module_name #=> ts_mruby
```

#### ATS.module_version

```ruby
ATS.echo ATS.module_version #=> 0.0.1
```

#### ATS.trafficserver_version

```ruby
ATS.echo ATS.trafficserver_version #=> Apache Traffic Server 5.0.0
```

#### ATS.redirect

```ruby
ATS.redirect "https://github.com/syucream/ts_mruby", Nginx::HTTPMOVED_PERMANENTLY
```


## ATS::Request Class

### Method

#### ATS::Request#scheme [ngx]
#### ATS::Request#content_type= [ngx]
#### ATS::Request#content_type [ngx]
#### ATS::Request#request_line [ngx]
#### ATS::Request#request_line= [ngx]

XXX Unsupported.

#### ATS::Request#uri

```ruby
r = ATS::Request.new

# curl -v http://192.168.12.9:8001/hello?a=1
ATS.echo r.uri #=> /hello
```

#### ATS::Request#uri=

set string to uri

#### ATS::Request#unparsed_uri

```ruby
r = ATS::Request.new

# curl -v http://192.168.12.9:8001/hello?a=1
ATS.echo r.unparsed_uri #=> /hello?a=1
```

#### ATS::Request#unparsed_uri=

set string to unparsed_uri

#### ATS::Request#method

```ruby
r = ATS::Request.new

# curl -v http://192.168.12.9:8001/hello?a=1
ATS.echo r.method #=> GET
```

#### ATS::Request#method=

XXX Unsupported.

#### ATS::Request#protocol

```ruby
r = ATS::Request.new

# curl -v http://192.168.12.9:8001/hello?a=1
ATS.echo r.protocol #=> HTTP/1.1
```

#### ATS::Request#protocol=

XXX Unsupported.

#### ATS::Request#args

```ruby
r = ATS::Request.new

# curl -v http://192.168.12.9:8001/hello?a=1
ATS.echo r.args #=> a=1
```

#### ATS::Request#args=
set string to args

#### ATS::Request#headers_in[]

```ruby
r = ATS::Request.new
ATS.rputs r.headers_in["User-Agent"] #=> curl/7.29.0
```

#### ATS::Request#headers_in[]=

```ruby
r = ATS::Request.new

ATS.rputs r.headers_in["User-Agent"] #=> curl/7.29.0
r.headers_in["User-Agent"] = "test-agent"
ATS.rputs r.headers_in["User-Agent"] #=> test-agent
```

#### ATS::Request#headers_in.all

```ruby
r = ATS::Request.new

r.headers_in.all.keys.each do |k|
  Server.echo "#{k}: #{r.headers_in[k]}"
end
# => $ curl -v http://192.168.12.9:8001/hello?a=1
# => Host: 192.168.12.9:8001
# => User-Agent: curl/7.29.0
# => Accept: */*
```

#### ATS::Request#headers_out[]
#### ATS::Request#headers_out[]=
#### ATS::Request#headers_out.all

XXX Unsupported.


## ATS::Connection Class

### Method

#### ATS::Connection#remote_ip

```ruby
c = ATS::Connection.new

# $ curl -v http://192.168.12.9:8001/hello?a=1
ATS.echo c.remote_ip # => 192.168.12.9
```

#### ATS::Connection#remote_port

```ruby
c = ATS::Connection.new

# $ curl -v http://192.168.12.9:8001/hello?a=1
ATS.echo c.remote_ip # => 54430
```

#### ATS::Connection#local_ip

```ruby
c = ATS::Connection.new

# $ curl -v http://192.168.12.9:8001/hello?a=1
ATS.echo c.remote_ip # => 192.168.12.9
```

#### ATS::Connection#local_port

```ruby
c = ATS::Connection.new

# $ curl -v http://192.168.12.9:8001/hello?a=1
ATS.echo c.remote_ip # => 8001
```