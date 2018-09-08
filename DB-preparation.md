
***
< Previous | [Prerequisites](https://github.com/engrjislam/multidbspring/wiki/Prerequisites)
***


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

***
Next| [DNS preparation](https://github.com/engrjislam/multidbspring/wiki/DNS-preparation) >
***