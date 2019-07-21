An exchange accepts messages from a producer application and routes them to message queues. They can be thought of as the "mailboxes" of the AMQP world. Unlike some other messaging middleware products and protocols, in AMQP, messages are not published directly to queues. Messages are published to exchanges that route them to queue(s) using pre-arranged criteria called bindings.

There are multiple exchange types in the AMQP 0.9.1 specification, each with its own routing semantics. Custom exchange types can be created to deal with sophisticated routing scenarios (e.g. routing based on geolocation data or edge cases) or just for convenience.

Each exchange have their routing algorithm that can be of four type as showed bellow:

* __direct:__ Deliver messages to queues based on the message routing key;
* __fanout:__ Route messages to all of the queues that are bound to it and the routing key is ignored;
* __topic:__ Route messages to one or many queues based on matching between a message routing key and the pattern that was used to bind a queue to an exchange;
* __header:__ Routing messages based on multiple attributes that are more easily expressed as message headers than a routing key

Exchanges have several attributes associated with them:

* __Name__ - The name of Exchange; 
* __Type (_tpy_)__ - The type of exchange (direct, fanout, topic, headers or some custom type);
* Durability
* Whether the exchange is auto-deleted when no longer used
* Other metadata (sometimes known as X-arguments)

Read more about exchange at [Ruby Bunny Page](http://rubybunny.info/articles/exchanges.html)

## Using Exchange ##

Our nexts steps is understend how to manipulate exchanges over AMQP protocol, and the nexts section will show us a way to start

### Create an Exchange ###




```lua
local amqp = require("amqp")
local ctx = amqp:new({
    role = "producer",
    exchange = "amq.topic",
    routing_key = 'xpto',
    ssl = false,
    user = "admin",
    password = "admin"
})

local ok, err = ctx:connect("127.0.0.1",5672)
local ok, err = ctx:setup()

-- Create a new Exchange named 'topic.xpto'
local ok, err = amqp.exchange_declare(ctx,{
    exchange = "topic.xpto",
    passive = false,
    durable = true,
    internal = false,
    auto_delete = true
})
			
ctx:teardown()
ctx:close()
```