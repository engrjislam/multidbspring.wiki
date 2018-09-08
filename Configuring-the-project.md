***
< Previous | [Project structure](https://github.com/engrjislam/multidbspring/wiki/Project-structure)
***

Configuring the project 
-----------------------
Let's have a close look at the **_`.pom`_** file. The database(s) will be connected at the runtime. So, we need to configure 4 files before running this project and those are --

* database.properties
* DatabaseMain.java
* DatabaseSecond.java
* DatabaseThird.java

Here is the code snippet for `database.properties` located project root directory --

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

***
Next | [Converting `maven` to `gradle` project](https://github.com/engrjislam/multidbspring/wiki/Converting-maven-to-gradle-project) >
***