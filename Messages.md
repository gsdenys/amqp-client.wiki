Before starts reading this page certify yourself if you're already familiar with ___Queue___ and ___Exchange___. If not, you can read more ant this wiki in the ___Queue___ and ___Exchange___ pages.

Basically there is two kinds of elements to interact with messages: the __Publisher__ and the __Consumer__. the first one publish the date to an exchange and the second consume the data from a queue.

## Let's Code ##

The next sections will show you, with examples, how to works with messages using this AMQP 0.9.1 library.

### Publisher ###

The code bellow publish a _Hello World_ message in the exchange _amq.topic_ with the routing key _test_. Note that the queue just will receive the message if there is a bind to this configuration.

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

The code bellow shows how to start a loop to consume the queue _test_. Note that is necessary to create a callback to act each time there is a message in the queue.

```lua
-- Import the AMQP Client Library
local amqp = require "amqp"
local inspect = require('inspect')

-- Define the connection URL and Port 
local host = "127.0.0.1"
local port = 5672

-- Connect to AMQP server
local ctx = amqp:new({
    role = 'consumer',
    exchange = '',
    queue = 'test',
    ssl = false,
    user = 'admin',
    password = 'admin',
    no_ack = false,
    durable = true,
    auto_delete = false,
    consumer_tag = '',
    exclusive = false,
    properties = {}
})
local ok, err = ctx:connect(host, port)

-- Define a callback for consumer
ctx.opts.callback = function(f)
    print(inspect(f))
end

-- Start consume loop
ok, err = ctx:consume()
```