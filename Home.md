# Tips for Spring boot used with spring batch (JavaConfig) and Spring integration 

# # 1. How spring boot work ?
```java
https://geowarin.github.io/understanding-spring-boot.html
```

# # 2. Spring boot failing to start because no database is provided

```java

                Error starting ApplicationContext. To display the auto-configuration report re-run your application with 'debug' enabled.
2016-11-20 12:29:04.581 ERROR 9464 --- [           main] o.s.b.d.LoggingFailureAnalysisReporter   : 

***************************
APPLICATION FAILED TO START
***************************

Description:

Cannot determine embedded database driver class for database type NONE
```


1. In pom.xml:  add yaur database dependencies. (HSQL db for the testing purpose can resolve yaur issue)  
2. Disable  the datasource auto-configation: If you prefer to configure it yaurself . Add this line in yaur spring bootstrap class: 
```java

                @EnableAutoConfiguration(exclude = {DataSourceAutoConfiguration.class, 
                                                    DataSourceTransactionManagerAutoConfiguration.class, 
                                                    HibernateJpaAutoConfiguration.class})
```

You have however to configure yaur @Primary datasource in case of multi-datasources case.

# # 3. Spring boot failing: NoUniqueBeanDefinitionException: No qualifying bean of type

- Missing configuration somehow 
- @Primary keyword missing often  for specific bean where autoconfiguration is enabled. 


# # 4 No datasoucre found for Spring batch 

Add primary datasource where all the spring bacth metadata will be stored.  

# # 5. Transaction Management Spring boot
```java

http://docs.spring.io/spring-framework/docs/4.2.x/spring-framework-reference/html/transaction.html

http://www.codingpedia.org/jhadesdev/how-does-spring-transactional-really-work/

https://github.com/spring-projects/spring-boot/issues/5423
 ```

# # 6. Spring boot DEBUG 
```java
http://docs.spring.io/spring-boot/docs/current/reference/html/using-boot-auto-configuration.html

 ```

# # 6. Creating your own auto-configuration

```java
http://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-developing-auto-configuration.html


 ```

