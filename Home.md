Create and Share Your First Docker Image : 
https://deis.com/blog/2015/creating-sharing-first-docker-image/
***

AngularJS project structure - using Node,npm,grunt-cli : 
http://manuel.kiessling.net/2014/06/09/creating-a-useful-angularjs-project-structure-and-toolchain/
***
HTTP Status Codes : 
http://www.restapitutorial.com/httpstatuscodes.html
***
Run MYSQL in docker
https://www.youtube.com/watch?v=vO7MNTXxbZ0
***
Add SONAR for code analysis : 
### STEP1 : build.gradle 
 buildscript {
    ext {
        springBootVersion = '1.4.3.RELEASE'
    }
    repositories {
        mavenCentral()
        maven {
            url "https://plugins.gradle.org/m2/"
        }
    }
    dependencies {
        classpath("org.springframework.boot:spring-boot-gradle-plugin:${springBootVersion}")
        classpath "org.sonarsource.scanner.gradle:sonarqube-gradle-plugin:2.5"
    }
}
apply plugin: 'org.sonarqube'


#### STEP 2 : Run from command line :
./gradlew sonarqube 
-Dsonar.host.url=http://localhost:9000 
-Dsonar.login=fde58f9f303bea671be4c89d993bd2d2cc1935ac
***
Setting up Angular 2 project from scratch : 
https://dzone.com/articles/setting-up-your-first-angular-2-project
***
