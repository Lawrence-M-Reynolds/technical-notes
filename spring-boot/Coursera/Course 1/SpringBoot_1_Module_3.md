# MVC
## Rough notes

- @RequestParam
Use this when there is a small number of paramters and you don't need to use the spring validation. Otherwise see

- @Controller
-> For servlets that redirect to a view

- ModelMap
Can be passed as parameter for session properties and properties to be passed to a view.

- @SessionAttributes("name")
-> The parameters define what will persist in the modelMap as a session property.

- A client side redirect to another controller method can be achieved using "redirect:{url_of_controller_method}"
- A server side redirect to another controller method can be achieved using "forward:{url_of_controller_method}"

## Server setup
Required library: **tomcat-embed-core** (included with **spring-boot-starter-web**)
-> This is for the embedded webserver. 

Required library: **tomcat-embed-jasper**
-> This is for JSPs. It won't be needed when moving away from jsps so is marked as provided in this course. This is because JSPs can't be served from a jar, they have to be deployed from a war to a real instance of tomcat.


## Validation
dependency:
spring-boot-starter-validation

Create a bean that holds all of the parameter fields.
Add that as the parameter to the controller method(s) in place of the @RequestParam parameters.
Annotatit with @Valid

In the bean there are various annotations you can use on each field:
- @Size

### JSP
in the form jsp you need spring's form tag library.

The form tag then goes from "<form>" to "<form:form>"
You add the attribute 'modelAttribute="{BeanName}"'

For each field in the form, change the tag from "<input>" to "<form:input>", and
also add the attribute 'path="{NameOfFieldInBean}"'.

For error messages add another element:
<form:errors path="{NameOfFieldInBean}" cssClass="text-warning">

###

2-way binding: this refers to the value set in the controller to the bean (eg default value) and then the
setting of the value to the bean via the post submission of the form.

You can then pass a "BindingResult" instance as a param.
This can be checked for errors.

## Security
Required library: **spring-boot-starter-security**

Just by adding this dependency you can only get to the login page for any url.

In the logs is a password for development use. 
You can login with this with ther username "user".

To manage real logins (in memory) you can use tghe **InMemoryUserDetailsManager**. 
You create this via @Configuration/@Bean.
Create a **PasswordEncoder** bean in the same way for encryption.

### Getting security details
You can retrieve logged in user details using **SecurityContextHolder**.

## Datbases
Required library: **spring-boot-starter-data-jpa**
Required library: **com.h2database, h2** (or whatever db you want to use)

Check the logs for the URL's 
h2 console: /h2-console

Database url is given but it will change on each restart.
It can be fixed with the property *spring.database.url*