Before starts reading this page certify yourself if you're already familiar with ___Queue___ and ___Exchange___. If not, you can read more ant this wiki in the ___Queue___ and ___Exchange___ pages.

Basically there is two kinds of elements to interact with messages: the __Publisher__ and the __Consumer__. the first one publish the date to an exchange and the second consume the data from a queue.

## Let's Code ##

The next two sections will show how to create a __Publisher__ and __Consumer__ using this AMQP 0.9.1 library.

### Publisher ###


```lua
local amqp = require "amqp"

local host = "127.0.0.1"
local port = 5672

local ctx = amqp:new({
    role = 'producer',
    exchange = 'amq.topic',
    routing_key = 'test',
    ssl = false,
    user = 'admin',
    password = 'admin',
    no_ack = false,
    durable = true,
    auto_delete = true,
    consumer_tag = '',
    exclusive = false,
    properties = {}
})
    
local ok1, err1 = ctx:connect(host, port)
local ok2, err2 = ctx:setup()
local ok3, err3 = ctx:publish("Hello world!")

ctx:teardown()
ctx:close()
```

### Consumer ###


```lua

```