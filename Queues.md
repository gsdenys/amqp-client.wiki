Queues store and forward messages. Queues can be configured in the server or created at runtime. Queues must be attached to at least one exchange in order to receive messages from publishers.

Queues have properties that define how they behave. There is a set of mandatory properties and a map of optional ones:

* __Name (_queue_):__ The name of queue;
* __Durable (_durable_):__ The queue will survive a broker restart;
* __Exclusive (_exclusive_):__ Used by only one connection and the queue will be deleted when that connection closes;
* __Auto-delete (_auto\_delete_):__ Queue that has had at least one consumer is deleted when last consumer unsubscribes;
* __Passive (_passive_):__ Bit to tell the server to reply with Declare-Ok if the queue already exists with the same name, and raise an error if not.
* __No Wait (_no_wait_):__ If set, the server will not respond to the method. The client should not wait for a reply method.

## Let's Code ##

Our nexts steps is create and manipulate a queue over AMQP protocol. The nexts section will present some source code using this library.

### Create new Queue ###

The code bellow shows how to create a new queue named 'xpto', durable and with bit auto_delete as `true`.

```lua
-- Import the AMQP Client Library
local amqp = require("amqp")

-- Define the connection URL and Port 
local host = "127.0.0.1"
local port = 5672

-- Connect to AMQP server
local ctx = amqp:new({
    role = "producer",
    user = "admin",
    password = "admin"
})
local ok, err = ctx:connect("127.0.0.1",5672)
local ok, err = ctx:setup()

-- Create a new queue with name 'xpto', durable and 
-- with bit auto delete as true
local ok, err = amqp.queue_declare(ctx,{
    queue = "xpto",
    durable = true,
    auto_delete = false,
    typ = "direct"
})

-- Finalize proccess and close connection
ctx:teardown()
ctx:close()
```

### Bind Queue ###

The code bellow bind the 'xpto' queue redirecting the message from 'amq.direct' exchange to this queue when the routing key is 'potato'.

```lua
-- Import the AMQP Client Library
local amqp = require("amqp")

-- Define the connection URL and Port 
local host = "127.0.0.1"
local port = 5672

-- Connect to AMQP server
local ctx = amqp:new({
    role = "producer",
    user = "admin",
    password = "admin"
})
local ok, err = ctx:connect("127.0.0.1",5672)
local ok, err = ctx:setup()

-- Bind an the amq.direct to the 'xpto'queue with
-- the routing key 'potato'
local ok, err = amqp.queue_bind(ctx,{
	exchange = "amq.direct",
	queue = "xpto",
	routing_key = "potato"
})

-- Finalize proccess and close connection
ctx:teardown()
ctx:close()
```

### Unbind Queue ###

The code bellow unbind the 'xpto' queue with redirecting message from the 'amq.direct' exchange when the routing key is 'potato'.

```lua
-- Import the AMQP Client Library
local amqp = require("amqp")

-- Define the connection URL and Port 
local host = "127.0.0.1"
local port = 5672

-- Connect to AMQP server
local ctx = amqp:new({
    role = "producer",
    user = "admin",
    password = "admin"
})
local ok, err = ctx:connect("127.0.0.1",5672)
local ok, err = ctx:setup()

-- Unbind the amq.direct to the 'xpto' queue  with
-- the routing key 'potato'
local ok, err = amqp.queue_unbind(ctx,{
	exchange = "amq.direct",
	queue = "xpto",
	routing_key = "potato"
})

-- Finalize proccess and close connection
ctx:teardown()
ctx:close()
```

### Delete Queue ###

The code bellow will delete the 'xpto' queue.

```lua
-- Import the AMQP Client Library
local amqp = require("amqp")

-- Define the connection URL and Port 
local host = "127.0.0.1"
local port = 5672

-- Connect to AMQP server
local ctx = amqp:new({
    role = "producer",
    user = "admin",
    password = "admin"
})
local ok, err = ctx:connect("127.0.0.1",5672)
local ok, err = ctx:setup()

-- Delete the 'xpto' queue
local ok, err = amqp.queue_delete(ctx,{
	queue = "xpto",
})

-- Finalize proccess and close connection
ctx:teardown()
ctx:close()
```