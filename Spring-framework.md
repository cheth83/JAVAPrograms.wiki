To understand about **Servlet Container** - Servlet context, **Spring Container** - Application context, Dispatcher servlet, Servlet filter, etc https://mossgreen.github.io/Servlet-Containers-and-Spring-Framework/  
**Spring Web Applications** - two types of container, each of which is configured and initialised differently.  
**IOC container**: responsible for instantiating, configuring, and assembling the aforementioned beans. There will be one **ApplicationContext** per application.  
**MVC Container**: each DispatcherServlet has its own WebApplicationContext, which inherits all the beans already defined in the root WebApplicationContext. These inherited beans can be overridden in the servlet-specific scope, and you can define new scope-specific beans local to a given Servlet instance.  

Web Container is same Servlet container (tomcat, Jetty, Netty, Undertow). Web server (Apache, JBoss, WebSphere, Windows IIS, Nginx) is different.  

Article explains the **evolution of Servlets from blocking to Async to Non-blocking to reactive** https://dzone.com/articles/understanding-spring-reactiveclient-to-server-comm  


### Spring Fundamentals
Spring was conceived to reduce or replace some of the complexity/complex configuration of earlier Java Enterprise Edition development.  
Spring can be used with or without EJBs, but it's usually used without EJB's. This is an important point because Spring enabled us to do Enterprise development without using an application server. A lot of people don't realise that Tomcat really isn't an application server, it's just a web server. This is one of the reasons that Tomcat has taken over for the Java development standard container. It's easy to use, it's lightweight, and until Spring, you either weren't using enterprise features, or you had to use more complex, harder to use application servers.   
Spring is also completely POJO-based.  
Spring also uses AOP and Proxies to apply things like transactions to your code to get those cross-cutting concerns out of your code. So, your code should actually be smaller and more lightweight from using Spring.  

**Inversion of control - design process of externalising the construction & management of your objects.**  
**Dependency injection - A technique whereby one object supplies the dependencies of another object.**  
Spring framework takes the role of injecting dependency configured in xml or annotation configuration or java configuration through Constructor injection or Setter/property injection or auto-wiring.  

Dependency injection is one form of the broader technique of Inversion of Control.  
Allows the high-level code to receive the lower level code. Ex: controller class calling service class.  
Helps in loosely coupling  

When application starts, it initialises all beans, like connecting to database, if there is any error, it throws at this time and application won't start. This is good, because if there is a problem, we would know at the beginning itself instead of having issues at run time.  


**XML configuration**  
To separate code & configuration (separation of concerns), spring first started with xml configuration.  
Advantage of separating code & configuration is, configuration can be changed to use different bean or so without changing application or recompiling it.  
ApplicationContext.xml (name can be anything) should be placed in src/main/resources/name_can_be_anything.xml folder and this xml configuration will have Beans defined.  
Beans are classes, they are just POJO's which are defined inside application context, replacing keyword new.  
Beans can be defined either as Setter or Constructor injection.  
Beans can also be Autowired - byName, byType, constructor, no (can't be auto wired).  

**Annotation configuration**  
Define annotations like @Component, @Service, @Respository then autowire them through,  
Member Injection, Setter Injection, Constructor Injection  
No configuration needs to be done in ApplicationContext.xml for Annotation configuration, like it's required for XML configuration but component scanner schema definition should be added in xml file.  

**Java configuration**  
Instead of configuring in xml, beans can be configured in Java file using @Configuraiton annotation and wire Beans using setter and constructor injection.  
Auto wiring can also be used with @Autowired annotation. @ComponentScan  needs to be added config class with package name looking for beans.  

Spring container is also known as Application context. Beans are configured in xml/annotation/in Java file. Beans can be retrieved from Spring container/Application context.  

**Bean Scopes**  
Singleton - this is default. Creates one instance per spring container. Can also say one per JVM but JVM can run more than one spring container.  
Prototype - creates new instance each time you create an object.  
Web scopes (used in spring mvc) - request, session, GlobalSession.  

**Web/Servlet containers**  
Tomcat - widely used, specification based.  
Jetty - less market share than tomcat, performance based. Backed by Google and others.  
Netty  


**Spring Data**  
Spring data is a collection of data-access projects that share a common programming model (across different database types like relational, document, graph dbs etc).  
Ex: repository interface is a same/common programming model for different databases like spring JPA, spring mongodb, spring couchbase, etc  

If Java application needs to access SQL data, it uses JPA/JDBC driver. If it has to access mongo db data, it uses mongo db driver. Queries for each different databases are different and there is no common query/programming model across databases. Spring data abstracts that out and share common interface across different db's, so the way you access data will be similar no matter which db you use.  

Spring data Commons is the interface, Spring data jpa/MongoDB/Couchbase are implementations specific to respective db's  

**Spring Data abstractions**  
**CRUD** -> basic operations like save, findAll, delete, etc kind of queries.  
**Derived queries/Query DSL** -> query generated by Spring data based on method signature. Methods should be created in repository interface.  
@Query(JPQL) -  
@Query(SQL, nativeQuery=true) -  
Pagination & Sorting -> should extend dbName_PagingAndSortingRepository Interface and use findAll(). We can also add pagination and sorting parameters to derived queries as well to take advantage of auto generation of queries by spring data.  
Transactions -> ACID compliant, all transaction takes place or none. If some transaction happens & if there is a failure, what ever transactions happens will be rolled back.  
Auditing, etc  

**ORM (Object Relational Mapping)** - maps software objects to database table.  
**JPA (Java Persistence API)** - is the specification for ORM & also an ORM.  
**Hibernate** - provides framework for mapping an object oriented domain model to a relational database. is a ORM that implements JPA and provides some extra functionality as well like Hibernate Search (Full text search service), Hibernate OGM (for NoSQL storage), Hibernate validator (for request param or body validator).  

JPQL(Java Persistence Query Language)/HQL(Hibernate Query Language) - is an Object Oriented Query Language similar to SQL, but instead of operating on the Table & Columns, JPQL/HQL works with Persistent Objects and their Properties.  

Only with Spring repositories JPA (without Spring data), in the repository class, you need to define method for each query you need and write query using Entity Manager. This is not writing query directly but one level of abstraction.  

When application starts-up, Spring Data JPA recognises JPA repositories and automatically generates implementation. That's why in Spring Data JPA we just use interface and don't provide implementation.  

