Welcome to the Rest-Jersey-api-programs wiki!


# `* rest api:

# representational state transfer 

HTTP protocol


### HTTP methods:

* GET
* PUT
* DELETE 
* POST

* post:
* ### update
* ### create

referenece link:
c
localhost link:
http://localhost:8080/Restwebservice/rest/hello?id=100

add jersey Jars:*
https://jersey.github.io/download.html


youtube link:
https://www.youtube.com/watch?v=5jQSat1cKMo


### java class:

p`ackage Test;`

`import javax.ws.rs.GET;`
`import javax.ws.rs.Path;`
`import javax.ws.rs.QueryParam;`


`@Path("/hello")`
`public class hello {`

	`@GET`
	
	`public String sayHello(@QueryParam("amount") int amount)`
	`{`
		`System.out.println("name is"+amount);`
	`String response = null;`
	
	`if(amount>1000)`
	`{`
		`System.out.println("yes");`
	`}`
	`else`
	`{`
		`System.out.println("no");`
	`}`
	`return response;`
		
		
	`}`
`}`


`web.xml:`

`<?xml version="1.0" encoding="UTF-8"?>`
`<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://java.sun.com/xml/ns/javaee" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd" version="3.0">`
  `<display-name>Jersey REST Service</display-name>`


 `<servlet>  `
    `<servlet-name>Jersey REST Service</servlet-name>  `
    `<servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>  `
    `<init-param>  `
        `<param-name>jersey.config.server.provider.packages</param-name>  `
        `<param-value>src</param-value>  `
    `</init-param>  `
    `<load-on-startup>1</load-on-startup>  `
  `</servlet>  `
  `<servlet-mapping>  `
    `<servlet-name>Jersey REST Service</servlet-name>  `
    `<url-pattern>/rest/*</url-pattern>  `
  `</servlet-mapping>  `
`</web-app>   `

```


### rest:

* six contains:
* unifrom interface
* stateless
* client-server
* cacheable
* layered system
* code on demand


### http verbs:

* GET
* PUT
* POST 
* DELETE

### HTTP response:

* 200 ok
* 201 created
* 202 accepted
* 400 bad request
* 502 bad gateway

### wsdl:
web service description language

types->string
message
porttye
byinding


### three rules:

* service provider
* service requestor
* service registry

### service transport:

* http 
* ftp
* smtp
* beep

### annotations:

get
put
post
delete
path
param