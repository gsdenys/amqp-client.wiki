This library works with socket connections, that provides methods for a client to establish a network connection to a server, and for both peers to operate the connection thereafter. The used socket can be [NGINX](https://www.nginx.com) socket, [cqueues](https://luarocks.org/modules/daurnimator/cqueues) socket or [luasocket](https://luarocks.org/modules/luasocket/luasocket) socket. So, you needs to have one of this libraries installed.

AMQP 0.9.1 connections are typically long-lived and uses TCP for reliable delivery. Connections use authentication and can be protected using TLS. When an application no longer needs to be connected to the server, it should gracefully close its AMQP 0.9.1 connection instead of abruptly closing the underlying TCP connection.


## Let's Code ##

The code bellow shows how to create an AMQP Connection using this library.

```lua
-- Import the AMQP Client Library
local amqp = require("amqp")

-- Define the connection URL and Port 
local host = "127.0.0.1"
local port = 5672

-- Pepare to connect to AMQP server
local ctx = amqp:new({
    role = 'producer',
    exchange = 'amq.topic',
    routing_key = 'xpto',
    ssl = false,
    user = 'admin',
    password = 'admin'
})
local ok, err = ctx:connect(host, port)
print("Connection Created:", ok, "Errors:", err)

local ok, err = ctx:setup()
print("Connection setup:", ok, "Errors:", err)
```