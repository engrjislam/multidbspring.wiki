***
< Previous | [Configuring the project](https://github.com/engrjislam/multidbspring/wiki/Configuring-the-project)
***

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

***
Next | [Running the project](https://github.com/engrjislam/multidbspring/wiki/Running-the-project) >
****