# Architecture

This project utilizes an architecture known as **SOFEA** (Service-Oriented Front-End Architecture). In this architecture, all presentation logic, all rendering, are on client, not in the server. 
In a traditional architecture, all the html´s, javascripts and CSS´s, besides other elements, are downloaded from the server for the client, many times. In a SOFEA architecture, all these downloads are done only one time, in the first time. From this moment on, these elements will no longer be trafficked between client and server, only the datas will be.
All communication with server are treated with web services (REST or SOAP). In this project we'll use REST.  

![SOFEA](https://github.com/gustavogois/project-angular-spring-with-rest/wiki/images/sofea.jpg)

SOFEA can be considered a synonym of Single Page Application. Why?  

![SOFEA](https://github.com/gustavogois/project-angular-spring-with-rest/wiki/images/spa.png)

  
Notice that this way we don't underuse the client and don't overload the server side.

What made this happen were the maturity of the SOA (Service Oriented Architecture) and browse evolution.

# References

- www.algaworks.com.br
- https://dzone.com/articles/service-oriented-front-end-architecture-sofea
- https://pt.slideshare.net/kunalashar/sofea-service-oriented-front-end-architecture-next-gen-web-architecture-for-the-cloud-era