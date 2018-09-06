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

DB preparation
--------------

#### _DB creation_
First thing first, let's create 3 different databases named **_multidb1_**, **_multidb2_**; and **_multidb3_**. In this case, I use the **_`pgAdmin 4`_** panel to create DBs -- 

* multidb1
* multidb2
* multidb3

All are running on my local machine uisng 
* IP -- **_127.0.0.1_** 
  * _Domain name can also be used like __example.com___
* Port -- **_5432_**
* username -- **_postgres_** 
* password -- **_root_**

#### _Table creation_
Now, let's populate a schema for a table named **_PERSONS_** as follows and execute this query on **multidb1** DB. Finally repeat the process for other 2 databases --
    
    create table PERSONS (
	    id serial,
	    first_name character varying(50),
	    last_name character varying(50),
	    email character varying(50),
	    gender character varying(50)
    );

#### _Dummy data insertion_
Now, let's populate some (let say 1000 rows) dummy data and insert them on every databases. For this purpose, we will use [mockaroo](https://www.mockaroo.com/) website (don't forget to download the newly generated data in _`.sql`_ format ). Here are first 5 rows of _`PERSONS`_ table that `mockaroo` have created for me --

    insert into PERSONS (id, first_name, last_name, email, gender) values (1, 'Donald', 'Watkins', 'dwatkins0@sfgate.com', 'Male');
    insert into PERSONS (id, first_name, last_name, email, gender) values (2, 'Angela', 'Hall', 'ahall1@hostgator.com', 'Female');
    insert into PERSONS (id, first_name, last_name, email, gender) values (3, 'Victor', 'Jacobs', 'vjacobs2@slate.com', 'Male');
    insert into PERSONS (id, first_name, last_name, email, gender) values (4, 'Raymond', 'Jenkins', 'rjenkins3@rediff.com', 'Male');
    insert into PERSONS (id, first_name, last_name, email, gender) values (5, 'Dorothy', 'Larson', 'dlarson4@elegantthemes.com', 'Female');

Now, change at least first row for **_multidb2_** and **_multidb3_** (because we will observe detail about the first person from all the databases as for testing!!). 

DNS preparation
---------------
I was using my `windows PC` while making this project. DNS can be set by adding the following lines of codes to **_`C:\Windows\System32\drivers\etc\hosts`_** -- 

    127.0.0.1    maindatabase.multidbtut.com
    127.0.0.1    seconddatabase.multidbtut.com
    127.0.0.1    thirddatabase.multidbtut.com

Let's clear the DNS cache and reactive it by applying command as follows -- 

    ipconfig /flushdns
    ipconfig /displaydns

Our initial target was to deploy a single application that will access 3 different databases and shows the result depending on the URL. 

    Searching string in URL            Target accessed database
    -----------------------------------------------------------
    main                               multidb1
    second                             multidb2
    third                              multidb2

Creating `multidbspring` project
--------------------------------
There are many ways to create a spring project/application. But springboot makes the process much much easier even compared to IDE (like IntelliJ IDEA, Netbeans, Eclipse). **_Springboot_** introduces [SPRING INITIALIZR](https://start.spring.io/) to create any project from the scratch. Any build tool (_`maven`_ or _`gradle`_) can be used for this purpose. But at first, we will use maven and then we will convert it into gradle (or vice-versa). So, no more discussion and let's dive into the processes ...

![Spring Initializr](https://cdn-images-1.medium.com/max/1000/1*GRzFLT2uGpmQO4f8TAqbnQ.png)

Go to [SPRING INITIALIZR](https://start.spring.io/) and then do followings --

Specify 

* build tool, language and springboot version -- **_Maven Project_**, **_Java_**; and **_1.5.15_**
* Group and Artifact -- **_com.maxpro_** and **_multidbspring_**
* Search for dependencies -- **_JPA_**, **_Rest Repositories_**; and **_PostgreSQL_**.

and Generate project. Now download and unzip to it your project location. 

`multidbspring` project structure
---------------------------------
We used Intellij IDEA for this project and look a bit at the project structure. Here `com.maxpro` is the main package. Let's start adding some code to this project. In this project, we will try to follow MVC (_**M**odel_ _**V**iew_ _**C**ontroller_) pattern to build this project successful. We will organize everything as follows (of course under main package e.g. `com.maxpro`) --

* **_models_**-- holds all the model/entity class(es) directly connected with a table of a database
* **_views_**-- we will describe this later if we need it!
* **_controllers_** -- **_`rest`_** contains all the necessary controllers of this project.
* **_config_** -- contains the configurations related to the 3 DBs of this project. and
* **_utils_** -- indicates all the usable utilities for this project.

We need another directory `docx/database` to put the database and/or table structure (query) that is implemented on this application as described on DB preparation, Table creation and Dummy data insertion section of this project.

Configuring the project 
-----------------------
Let's have a close look at the **_`.pom`_** file. The database(s) will be connected at the runtime. So, we need to configure 4 files before running this project and those are --

* database.properties
* DatabaseMain.java
* DatabaseSecond.java
* DatabaseThird.java

Here is the code snipet for `database.properties` located project root directory --

    #Main Database Connection
    main.db.driver=org.postgresql.Driver
    main.db.url=jdbc:postgresql://127.0.0.1:5432/multidb1
    main.db.username=postgres
    main.db.password=root
    
    #Second Database Connection
    second.db.driver=org.postgresql.Driver
    second.db.url=jdbc:postgresql://127.0.0.1:5432/multidb2
    second.db.username=postgres
    second.db.password=root

    #Third Database Connection
    third.db.driver=org.postgresql.Driver
    third.db.url=jdbc:postgresql://127.0.0.1:5432/multidb3
    third.db.username=postgres
    third.db.password=root

    #Hibernate Configurations
    hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
    hibernate.show_sql=false
    hibernate.format_sql=false
    entitymanager.packages.to.scan=com.maxpro
    connection.release_mode=auto

All 3 DB config files (___DatabaseMain.java___, ___DatabaseSecond.java___; and ___DatabaseThird.java___) access these infos by loading `database.properties`. So, this is not necessary to change 3 DB files. Just need to change following --

* `Driver` -- (main.db.driver, second.db.driver; and third.db.driver)
  * PostgreSQL -- org.postgresql.Driver
  * MySQL -- com.mysql.jdbc.Driver
* `URL` -- `jdbc:postgresql://<ip_or_domain>:<port>/<db>`
  * `<ip_or_domain>` -- put IP or Domain
    * 127.0.0.1
    * maindatabase.multidbtut.com
  * `<port>` -- port used by the DB
    * 5432 -- for PostgreSQL
    * 3306 -- for MySQL
  * `<db>` -- the name of DB
    * multidb1
    * multidb2
    * multidb3
* `username` -- DB username
* `password` -- DB password

Converting `maven` to `gradle` project
--------------------------------------
`Maven` project must have a config file named `pom.xml` where `Gradle` project has `build..gradle`. In our case, `pom.xml` is created by [SPRING INITIALIZR](https://start.spring.io/). Then we convert this project into a gradle project by creating `build.gradle` containing --

    buildscript {
        ext {
            springBootVersion = '1.4.3.RELEASE'
        }
        repositories {
            mavenCentral()
        }
        dependencies {
            classpath("org.springframework.boot:spring-boot-gradle-plugin:${springBootVersion}")
        }
    }

    apply plugin: 'java'
    apply plugin: 'eclipse'
    apply plugin: 'org.springframework.boot'

    jar {
        baseName = 'multidbspring'
        version = '0.0.1-SNAPSHOT'
    }

    sourceCompatibility = 1.8

    repositories {
        mavenCentral()
    }

    dependencies {
        compile('org.springframework.boot:spring-boot-starter-data-jpa')
        compile('org.springframework.boot:spring-boot-starter-data-rest')

        runtime('org.postgresql:postgresql')
        testCompile('org.springframework.boot:spring-boot-starter-test')
    }

    bootRun {
        systemProperties System.properties
    }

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

Conclusion
----------
A proverb goes that _**Knowledge is power**_. I always warmly welcome you to share your knowledge with me and others to make things easy and better enough to understand and implement as it should be. Please let me know if you find anything wrong with this simple but essential step for me as well as others.

***

```
BOOM you are good to go!
(-_-)
$ Happy Coding!!
(-_-) 
Cheel <==> Cheer
```