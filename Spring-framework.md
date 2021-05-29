To understand about **Servlet Container** - Servlet context, **Spring Container** - Application context, Dispatcher servlet, Servlet filter, etc https://mossgreen.github.io/Servlet-Containers-and-Spring-Framework/  
**Spring Web Applications** - two types of container, each of which is configured and initialized differently.  
**IOC container**: responsible for instantiating, configuring, and assembling the aforementioned beans. There will be one **ApplicationContext** per application.  
**MVC Container**: each DispatcherServlet has its own WebApplicationContext, which inherits all the beans already defined in the root WebApplicationContext. These inherited beans can be overridden in the servlet-specific scope, and you can define new scope-specific beans local to a given Servlet instance.  

Web Container is same Servlet container (tomcat, Jetty, Netty, Undertow). Web server (Apache, JBoss, WebSphere, Windows IIS, Nginx) is different.  

Article explains the **evolution of Servlets from blocking to Async to Non-blocking to reactive** https://dzone.com/articles/understanding-spring-reactiveclient-to-server-comm  
