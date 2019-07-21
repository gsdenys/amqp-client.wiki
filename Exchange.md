An exchange accepts messages from a producer application and routes them to message queues. They can be thought of as the "mailboxes" of the AMQP world. Unlike some other messaging middleware products and protocols, in AMQP, messages are not published directly to queues. Messages are published to exchanges that route them to queue(s) using pre-arranged criteria called bindings.

There are multiple exchange types in the AMQP 0.9.1 specification, each with its own routing semantics. Custom exchange types can be created to deal with sophisticated routing scenarios (e.g. routing based on geolocation data or edge cases) or just for convenience.

Read more about exchange at [Ruby Bunny Page](http://rubybunny.info/articles/exchanges.html)

## Using Exchange ##

Our nexts steps is understend how to manipulate exchanges over AMQP protocol, and the nexts section will show us a way to start

### Create an Exchange ###

 