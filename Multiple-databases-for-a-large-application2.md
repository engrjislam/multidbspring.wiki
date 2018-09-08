# How multiple databases can be used for a large application?
The main idea behind this application is to show how multiple databases can be used for a large application (though this application is quite small but the idea could be the same!). In the application, we will grab data from different databases by looking some part from the URL. 

Table of contents
-----------------
* [Initial setup](https://github.com/engrjislam/multidbspring/wiki/Multiple-databases-for-a-large-application#initial-setup)
* [DB preparation](https://github.com/engrjislam/multidbspring/wiki/Multiple-databases-for-a-large-application#db-preparation)
  * [DB creation](https://github.com/engrjislam/multidbspring/wiki/Multiple-databases-for-a-large-application#db-creation)
  * [Table creation](https://github.com/engrjislam/multidbspring/wiki/Multiple-databases-for-a-large-application#db-creation)
  * [Dummy data insertion](https://github.com/engrjislam/multidbspring/wiki/Multiple-databases-for-a-large-application#dummy-data-insertion)
* [DNS preparation](https://github.com/engrjislam/multidbspring/wiki/Multiple-databases-for-a-large-application#dns-preparation)
* [Creating multidbspring project](https://github.com/engrjislam/multidbspring/wiki/Multiple-databases-for-a-large-application#creating-multidbspring-project)
* [multidbspring project structure](https://github.com/engrjislam/multidbspring/wiki/Multiple-databases-for-a-large-application#multidbspring-project-structure)
* [Configuring the project](https://github.com/engrjislam/multidbspring/wiki/Multiple-databases-for-a-large-application#configuring-the-project)
* [Converting `maven` to `gradle` project](https://github.com/engrjislam/multidbspring/wiki/Multiple-databases-for-a-large-application#converting-maven-to-gradle-project)
* [Running the project](https://github.com/engrjislam/multidbspring/wiki/Multiple-databases-for-a-large-application#running-the-project)
* [References](https://github.com/engrjislam/multidbspring/wiki/Multiple-databases-for-a-large-application#references)
* [Conclusion](https://github.com/engrjislam/multidbspring/wiki/Multiple-databases-for-a-large-application#conclusion)


Initial setup 
----------------
Let's have a look at the initial plan to build this project

* Springboot
* PostgreSQL






Running the project
-------------------
To run this project you must have --
* Maven -- check if installed or not by `mvn --version`
* Gradle -- check if installed or not by `gradle --version` 

Let's run the project with 
* Maven -- `mvn spring-boot:run`
* Gradle -- `gradle bootRun`

References
----------
1. [Multi Database Application with Spring Boot](https://medium.com/@paulushc/multi-database-application-with-spring-boot-777aaf5a1e4e)
2. [Using multiple datasources with Spring Boot and Spring Data 💈 ⇄🌱 ⇄ 💈](https://medium.com/@joeclever/using-multiple-datasources-with-spring-boot-and-spring-data-6430b00c02e7)

That's all ...