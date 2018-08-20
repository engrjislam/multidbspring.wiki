# Welcome to the multidbspring wiki!

The main idea behind this application is to show how multiple databases can be used for a large application (though this application is quite small but the idea could be the same!). In the application, we will grab data from different databases by looking some part from the URL. 

***

# Table of contents
* [Initial setup](https://github.com/engrjislam/multidbspring/wiki#initial-setup)
* [DB preparation](https://github.com/engrjislam/multidbspring/wiki#db-preparation)
  * [DB creation](https://github.com/engrjislam/multidbspring/wiki#db-creation)
  * [Table creation](https://github.com/engrjislam/multidbspring/wiki#db-creation)
  * [Dummy data insertion](https://github.com/engrjislam/multidbspring/wiki#dummy-data-insertion)
* [DNS preparation](https://github.com/engrjislam/multidbspring/wiki#dns-preparation)
* [Creating multidbspring project](https://github.com/engrjislam/multidbspring/wiki#creating-multidbspring-project)
* [multidbspring project structure](https://github.com/engrjislam/multidbspring/wiki#multidbspring-project-structure)

***

## Initial setup 

Let's have a look at the initial plan to build this project

* Springboot
* PostgreSQL

***

## DB preparation

#### _DB creation_
First thing first, let's create 3 different databases named **_multidb1_**, **_multidb2_**; and **_multidb3_**. In this case, I use the **_`pgAdmin 4`_** panel to create DBs -- 

* multidb1
* multidb2
* multidb3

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

***

## DNS preparation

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

***

## Creating `multidbspring` project

There are many ways to create a spring project/application. But springboot makes the process much much easier even compared to IDE (like IntelliJ IDEA, Netbeans, Eclipse). **_Springboot_** introduces [SPRING INITIALIZR](https://start.spring.io/) to create any project from the scratch. Any build tool (_`maven`_ or _`gradle`_) can be used for this purpose. But at first, we will use maven and then we will convert it into gradle (or vice-versa). So, no more discussion and let's dive into the processes ...

![Spring Initializr](https://cdn-images-1.medium.com/max/1000/1*GRzFLT2uGpmQO4f8TAqbnQ.png)

Go to [SPRING INITIALIZR](https://start.spring.io/) and then do followings --

Specify 

* build tool, language and springboot version -- **_Maven Project_**, **_Java_**; and **_1.5.15_**
* Group and Artifact -- **_com.maxpro_** and **_multidbspring_**
* Search for dependencies -- **_JPA_**, **_Rest Repositories_**; and **_PostgreSQL_**.

and Generate project. Now download and unzip to it your project location. 

***

## `multidbspring` project structure

We used Intellij IDEA for this project and look a bit at the project structure. Here `com.maxpro` is the main package. Let's start adding some code to this project. In this project we will try to follow MVC (_**M**odel_ _**V**iew_ _**C**ontroller_) pattern to build this project successful. We will organize everything as follows (of course under main package e.g. `com.maxpro`) --

* **_models_**-- holds all the model/entity class(es) directly connected with a table of a database
* **_views_**-- we will describe this later if we need it!
* **_controllers_** -- **_`rest`_** contains all the necessary controllers of this project.
* **_config_** -- contains the configurations related to the 3 DBs of this project. and
* **_utils_** -- indicates all the usable utilities for this project.

We need another directory `docx/database` to put database and/or table structure (query) that is implemented on this application as descripbe on DB preparation, Table creation and Dummy data insertion section of this project.