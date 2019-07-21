An exchange accepts messages from a producer application and routes them to message queues. They can be thought of as the "mailboxes" of the AMQP world. Unlike some other messaging middleware products and protocols, in AMQP, messages are not published directly to queues. Messages are published to exchanges that route them to queue(s) using pre-arranged criteria called bindings.

There are multiple exchange types in the AMQP 0.9.1 specification, each with its own routing semantics. Custom exchange types can be created to deal with sophisticated routing scenarios (e.g. routing based on geolocation data or edge cases) or just for convenience.

Each exchange have their routing algorithm that can be of four type as showed bellow:

* __direct:__ Deliver messages to queues based on the message routing key;
* __fanout:__ Route messages to all of the queues that are bound to it and the routing key is ignored;
* __topic:__ Route messages to one or many queues based on matching between a message routing key and the pattern that was used to bind a queue to an exchange;
* __header:__ Routing messages based on multiple attributes that are more easily expressed as message headers than a routing key

This library provide beyond the routing algorithms, the possibility to use the others parameters as showed bellow:

* __Name (_exchange_):__ The string name of Exchange; 
* __Type (_tpy_):__ The type of exchange in string format (direct, fanout, topic or headers);
* __Durability (_durable_):__ boolean to define if queues are persisted to disk and thus survive broker restarts; 
* __Auto Delete (_auto\_delete_):__ Boolean to define if the exchange needs to be removed when the last queue bound to it is unbound;
* __Passive (_passive_):__ Boolean to tell the server to reply with Declare-Ok if the exchange already exists with the same name, and raise an error if not.
* __Internal (_internal_):__ If set, the exchange may not be used directly by publishers, but only when bound to other exchanges;
* __No Wait (_no\_wait_):__ If set, the server will not respond to the method. The client should not wait for a reply method.

## Let's Code ##

Our nexts steps is create the exchange manipulate code over AMQP protocol, and the nexts section will present some source code using this library.

### Create a new Exchange ###

The code bellow shows how to create a new _direct_ exchange with name _'art.xpto'_, _durable_ and with bit _auto\_delete_ as `true`.   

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

-- Create a new direct exchange with name 'topic.xpto', 
-- durable and with bit auto delete as true
local ok, err = amqp.exchange_declare(ctx,{
    exchange = "drt.xpto",
    durable = true,
    auto_delete = true,
    typ = "direct"
})

-- Finalize proccess and close connection
ctx:teardown()
ctx:close()
```

### Bind an Exchange ###

The code bellow bind an '_amq.direct_' exchange redirecting the message to the '_drx.xpto_' exchange with when the routing key is '_potato_' (the '_drx.xpto_' exchange needs to exist)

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

-- Bind the 'amq.direct' to the 'drx.xpto' exchange with
-- the routing key 'potato' (the 'drx.xpto' exchange needs to exist)
local ok, err = amqp.exchange_bind(ctx,{
        source = "amq.direct",
        destination = "drt.xpto",
        routing_key = "potato"
})

-- Finalize proccess and close connection
ctx:teardown()
ctx:close()
```

### Unbind Exchange ###

The code bellow unbind the '_amq.direct_' exchange redirecting the message to the '_drx.xpto_' exchange with when the routing key is '_potato_'.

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

-- Unbind an the amq.direct to the 'drx.xpto'exchange with
-- the routing key 'potato'
local ok, err = amqp.exchange_unbind(ctx,{
        source = "amq.direct",
        destination = "drt.xpto",
        routing_key = "potato"
})

-- Finalize proccess and close connection
ctx:teardown()
ctx:close()
```

### Delete Exchange ###

The code bellow will delete the '_amq.direct_' exchange.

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

-- Delete the 'drx.xpto'exchange
local ok, err = amqp.exchange_delete(ctx,{
        exchange = "drt.xpto",
})

-- Finalize proccess and close connection
ctx:teardown()
ctx:close()
```