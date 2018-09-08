***
< Previous | [Creating multidbspring project](https://github.com/engrjislam/multidbspring/wiki/Creating-multidbspring-project)
***

`multidbspring` project structure
---------------------------------
We used Intellij IDEA for this project and look a bit at the project structure. Here `com.maxpro` is the main package. Let's start adding some code to this project. In this project, we will try to follow MVC (_**M**odel_ _**V**iew_ _**C**ontroller_) pattern to build this project successful. We will organize everything as follows (of course under main package e.g. `com.maxpro`) --

* **_models_**-- holds all the model/entity class(es) directly connected with a table of a database
* **_views_**-- we will describe this later if we need it!
* **_controllers_** -- **_`rest`_** contains all the necessary controllers of this project.
* **_config_** -- contains the configurations related to the 3 DBs of this project. and
* **_utils_** -- indicates all the usable utilities for this project.

We need another directory `docx/database` to put the database and/or table structure (query) that is implemented on this application as described on DB preparation, Table creation and Dummy data insertion section of this project.

***
Next | [Configuring the project](https://github.com/engrjislam/multidbspring/wiki/Configuring-the-project) >
***