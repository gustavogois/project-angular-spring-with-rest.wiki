# System's Integration

There are some ways of systems integration:

- **Point-to-Point (app-to-app)**: is basically connect many applications with each other, with many hand-coding. Obviously, this approach has problems because of scalability.
- **Middleware (plumbing)**: consists of use some software systems that offer runtime services for communications, integration application execution, monitoring and operations, for make enterprise application development easier. Can be classified based on domains, wich are defined by the types of resources that are incorporated: cloud integration, B2B integration, application integration and data integration. Some standard middleware categories include: ESBs (Enterprise Service Buses), TP (Transaction Processing monitors), DCE (Distributed Computing Environment), RPC (Remote Procedure Call), ORBs (Object Request Brokers), Message passing and Database acess systems. One example of message-oriented middleware, much used, is `IBM's MQ Series`, for example. Major players include BEA, IBM, Tibco, among others.
- **Business Process Management (BPM)**: is a relatively recent concept. AMR Research defines BPM as "software that integrates data, applications and people together through a commom business process". It is common to confuse BPM with a BPM suite (BPMS). BPM is a professional discipline done by people, whereas a BPMS is a technological suite of tools designed to help the BPM professionals accomplish their goals. BPM should also not be confused with an application or solution developed to support a particular process. Suites and solutions represent ways of automating business processes, but automation is only one aspect of BPM.
- **Web Services**: It is a standards-based technology that let disparate systems talk to each other over the Internet or Internet protocol-based networks, regardless of platform or language. REST is a kind of a web service, like SOAP, but there are many differences between them. Read [this](https://github.com/gustavogois/project-angular-spring-with-rest/wiki/Understanding-the-differences-between-Web-Services,-REST-and-SOAP) to see these differences.

# References

- http://www.cio.com/article/2440631/infrastructure/four-approaches-to-systems-integration.html
- https://www.techopedia.com/definition/28054/integration-middleware
- https://en.wikipedia.org/wiki/Business_process_management