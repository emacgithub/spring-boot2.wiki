# Steps to create spring-boot app using intellij

Below you can either follow the video instructions on how to create a simple Spring Boot application using Spring MVC or you can follow the written tutorial

## Video tutorial
You can follow along with this [video](https://www.youtube.com/watch?v=upJ-Sm5WtYY&feature=youtu.be) on how to create a base spring-boot application using Spring MVC or you can follow the steps below

## Written tutorial
1. Create a new project in IntelliJ
   [[images/intellij-spring-1.png]]

2. Select Spring Initializer
    [[images/intellij-spring-2.png]]

3. Choose Type of Gradle Project
   [[images/intellij-spring-3.png]]

4. Choose Spring Web for Spring MVC features
   [[images/intellij-spring-4.png]]

5. Choose Project location.  Where you want the project code to reside.
   [[images/intellij-spring-5.png]]

6. Create a HelloController RestController in the same directory the DemoApplication java class is located.
   * Add @RestController annotation to the HelloController class
   * Create a "/hello" RequestMapping method.  This maps the url http://localhost:8080/hello to the sayHello method
   [[images/intellij-spring-6.png]]

7. Start the Spring-Boot application thru intellij
   * Click on the green arrow next to the DemoApplication class to build and run the spring boot app
   [[images/intellij-spring-7.png]]

8. Hit our rest service using the /hello endpoint
   [[images/intellij-spring-8.png]]