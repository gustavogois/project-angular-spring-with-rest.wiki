First of all, if you think that Web Services, REST and SOAP are the same thing, or, if you don't know very well what are the differences, read [this](https://github.com/gustavogois/project-angular-spring-with-rest/wiki/Understanding-the-differences-between-Web-Services,-REST-and-SOAP) before.

**Fundamental REST Principles**

- Client-Server Communication: all applications built in the RESTful style must also be client-server in principle.
- Stateless: each client request to the server requires that its state be fully represented. The server must be able to completely understand the client request without using any server context or server session state. It follows that all state must be kept on the client.
- Cacheable: cache constraints may be used, thus enabling response data to be marked as cacheable or not-cacheable. Any data marked as cacheable may be reused as the response to the same subsequent request.
- Uniform Interface: all components must interact through a single uniform interface. This also means that implementation changes can be made in isolation. Such changes, will not affect fundamental component interaction because the uniform interface is always unchanged. One disadvantage is that you are stuck with the interface. If an optimization could be provided to a specific service by changing the interface, you are out of luck as REST prohibits this. On the bright side, however, REST is optimized for the web, hence incredible popularity of REST over HTTP!

# References:

- https://stackoverflow.com/questions/19884295/soap-vs-rest-differences