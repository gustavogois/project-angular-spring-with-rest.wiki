# SOFEA

In this architecture, all presentation logic, all rendering, are on client, not in the server. 
In a traditional architecture, all the html´s, javascripts and CSS´s, besides other elements, are downloaded from the server for the client, many times. In a SOFEA architecture, all these downloads are done only one time, in the first time. From this moment on, these elements will no longer be trafficked between client and server, only the datas will be.
All communication with server are treated with web services ([REST](https://github.com/gustavogois/project-angular-spring-with-rest/wiki/REST) or SOAP). In this project we'll use [REST](https://github.com/gustavogois/project-angular-spring-with-rest/wiki/REST).  

![SOFEA](https://github.com/gustavogois/project-angular-spring-with-rest/wiki/images/sofea.png)

SOFEA can be considered a synonym of Single Page Application. Why?  

![SOFEA](https://github.com/gustavogois/project-angular-spring-with-rest/wiki/images/spa.png)

  
Notice that this way we don't underuse the client and don't overload the server side.

```
Attention: do not confuse style architecture with framework. SOFEA or SPA is a style architecture, while some frameworks as React or Angular implements this style architecture.
```

**Some benefits of SOFEA:**

- **More organized programming model**: It's possible to have a team just for the client-side and another for the server-side. In this project, for example, I began developing the server-side, and in the end I developed the client side.
- **Scalability**: service has less work and simply processes the business logic. The backend is stateless, that is, is much more easier increase server's quantity, for example.
- **Better user response and low latency (better user experience)**: after the app is download, just data travels.
- **Interoperability**: easy integration with many platforms. Clients don't matter for the service language. In this example, you can use any other client (Java, Android, ...) you prefer: we won't have any change in our server!
- **Higher ROI is possible**: you can reuse more services.

# References

- www.algaworks.com.br
- https://dzone.com/articles/service-oriented-front-end-architecture-sofea