***
< Previous | [DB preparation](https://github.com/engrjislam/multidbspring/wiki/DB-preparation)
***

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

***
Next | [Creating multidbspring project](https://github.com/engrjislam/multidbspring/wiki/Creating-multidbspring-project) >
***