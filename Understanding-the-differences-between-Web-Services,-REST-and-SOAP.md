Web Services is one way of [systems integration](https://github.com/gustavogois/project-angular-spring-with-rest/wiki/Systems-Integration). There are some other, you can read [here](https://github.com/gustavogois/project-angular-spring-with-rest/wiki/Systems-Integration) if you want. Through this technology, one application can invoke another application to execute simple or complex tasks, even that these applications use different technologies, like languages or environments. That is, Web Services makes their resources available so that any client application can operate and extract the resources provided by the Web Service.

And REST and SOAP? Do you know that REST should not be compared with SOAP? It makes more sense compare SOAP with HTTP... Unfortunately, there are a lot of misinformation and misconceptions around Web Services, Rest and SOAP. Let´s see.

First of all, **SOAP is a protocol while REST is a style architecture**. The main difference between SOAP and REST is the degree of coupling between client and server implementations. A SOAP client works like a custom desktop application, tightly coupled to the server. There's a rigid contract between client and server, and everything is expected to break if either side changes anything. You need constant updates following any change, but it's easier to ascertain if the contract is being followed

A REST client is more like a browser. It's a generic client that knows how to use a protocol and standardized methods, and an application has to fit inside that. You don't violate the protocol standards by creating extra methods, you leverage on the standard methods and create the actions with them on your media type. If done right, there's less coupling, and changes can be dealt with more gracefully. A client is supposed to enter a REST service with zero knowledge of the API, except for the entry point and the media type. In SOAP, the client needs previous knowledge on everything it will be using, or it won't even begin the interaction.

You can see more details about REST [here](https://github.com/gustavogois/project-angular-spring-with-rest/wiki/REST).

# References

- https://stackoverflow.com/questions/19884295/soap-vs-rest-differences