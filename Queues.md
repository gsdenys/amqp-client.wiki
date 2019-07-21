
## Let's Code ##

### Create new Queue ###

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