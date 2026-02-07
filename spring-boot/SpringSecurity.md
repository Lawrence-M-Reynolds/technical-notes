
I'm making my way through this article:

https://docs.spring.io/spring-security/reference/servlet/architecture.html#servlet-securityfilterchain

Baseed on what I've written below so far, is my understanding correct?

## Filters

In a web application you will have a number of filters:
https://docs.oracle.com/javaee/6/api/index.html?javax/servlet/http/package-summary.html

Consisting of a number of filters:
javax.servlet.Filter

The last of which invokes the resoure - the servlet in most cases.

Filters an perform different functions that need to be carried out for all requests. These may be security related, such as blocking them in certain cases. Or maybe just to prepare some data within the request for particular framework that's being used.

In the case of SpringBoot, filters defined in the spring bean container can be included in this chain. But the process is complicated by the fact that the servlet container may have started before the spring bean container. This isn't the case with the embedded tomcat server as the application context will have finished creating all of the singleton beans before starting the server. But it's still possible that the application may be deployed as war to an independent instance of tomcat.

For this reason the handing of how the beans are added must assume that the servlet container may already be started. There are two mechanisms to do this. 

### Direct Configuration programtically
During the component scan process, beans that extend the Filter interface are registered programatically with the tomcat filter chain using a FilterRegistrationBean. Because the tomcat API only allows you to add filters these filters are fixed and cannot be changed.

### Using the DelegatingFilterProxy
The **DelegatingFilterProxy** (in *spring-boot-starter-web*) is an impelementation of the Filter interface that utilises the delegate pattern. When invoked it passes the invocation onto its delegate Filter instance. 

There are two main reasons for using this strategy:
- This strategy allows the delegate filter beans to be switched out at runtime. 
- Some filters may need work together in a chain and are more complicated than normal filters, with a lot more dependencies that may delay their initialisation. These dependencies may include databases or other connnections for example. DelegatingFilterProxy can then lazy load the delegat filter chain lazily once the beans are ready in the spring context.

The **FilterChainProxy** is often used to then delgate once again to the appropriate filterchain that it contains. 

The most common example of this is the security filters. These have a complicated set of dependencies (to look up users for examplem) and there will be many that run in sequence that rely on one another. In this case the FilterChainProxy will invoke the appropriate **SecurityFilterChain** (in spring-boot-starter-security)


test change