***
< Previous | [DNS preparation](https://github.com/engrjislam/multidbspring/wiki/DNS-preparation) 
***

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

***
Next | [Project structure](https://github.com/engrjislam/multidbspring/wiki/Project-structure) >
***