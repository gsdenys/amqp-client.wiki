This library works with socket connections, that provides methods for a client to establish a network connection to a server, and for both peers to operate the connection thereafter. The used socket can be [NGINX](https://www.nginx.com) socket, [cqueues](https://luarocks.org/modules/daurnimator/cqueues) socket or [luasocket](https://luarocks.org/modules/luasocket/luasocket) socket. So, you needs to have one of this libraries installed.

AMQP 0.9.1 connections are typically long-lived and uses TCP for reliable delivery. Connections use authentication and can be protected using TLS. When an application no longer needs to be connected to the server, it should gracefully close its AMQP 0.9.1 connection instead of abruptly closing the underlying TCP connection.


## Let's Code ##

