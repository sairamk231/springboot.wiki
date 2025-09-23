Welcome to the JRTP wiki!
# **Java Real time tools:**

1. Maven : Build Automation tools
2. Gradle : Build Automation tools
3. Project Lombok: To generate getters and setters
4. Logging tools: how to implement logs using Log4J, Logback, Logstash, SLF4J
5. Log Monitoring: Splunk, ELK stack, PuttY & Winscp.
6. JUnit with Mocking: Testing (Easy Mock, power mock, Mockito)
7. Jacocco: code coverage-> industry standard 80%
8. Sonar Qube: for code review
9. Nexus Repository server: To store build artifacts - Jars and wars
10. Git Hub (source code repository server)
11. Bit Bucket (source code repository server)
12. JIRA (project management tool and bug tracking tool)
13. JMETER (performance testing tool)
14. POSTMAN (API testing software)
15. Swagger (API documentation)
16. JENKINS (CI CD): It is CI CD software which is used to automate application build and deployment process.
17. Docker (Containerization platform - package application code + application dependencies): It is used to package application code and dependencies for easy execution of the application.
18. Kubernetes: It is an orchestration platform which is used to manage Docker containers.
19. Apache Kafka (Messaging queue): It is used to exchange the Messages among the applications
20. Redis server (Distributed cache):
21. Reports Generation: Apache POI & open pdf.
----------------------------------------------------------------------------------
MAVEN::
1. Maven is an open source software given by apache organizatin.
2. It is used to automate build process of java applications.
3. It can perform below activities.
   > create initial project folder structure.
   > download required dependencies (ex: spring,hibernate,kafka,Junit,redis etc.)
   > adding dependencies to build path
   > Junit execution (unit test cases execution)
   > project packaging (jar or war)
4. Maven is called as Build Tool for Java Application.

Main Objectives:
1. Archetype selection: what type of project you need to create (standalone or web). FYI- for standalone we use jar and for web project we have to use war
2. Group ID: Represents company name/ project name
3. Artifact ID: Represents project name/ module name
4. version: represents version of the project whether it is a snapshot or release project. snapshot means under development. release means development completed.
5. packaging: jar or war
6. pom.xml: project object model (pom)
7. dependencies: Jars that are required to develop our project.
   Ex: Spring, Hibernate, Kafka, Redis, JUnit etc.
8. Maven Goals: To perform Build activities (mvn clean, mvn compile, mvn test,...)
9. Maven plugins: Every maven goal is associated with a plugin. plugin performs actual build operation when we execute maven goal like clean goal(delete target folder), install goal, compile goal(compile java classes), test goal(unit test classes), mvn sonar goal for code review, mvn package (jar or file)
10. Maven Repositories(3)- local, remote and central repository

to get dependencies from local repo- create a java class and do the build using install goal and we can find it in the .m2 repo as a pom file. This whole concept is called shared library.
---------------------------------------------------------------------------------
Installation steps:
1. Download & Install java software.
2. Add JAVA_HOME in environment variables (upto JDK directory)
3. set path for java upto "Jdk/bin" directory
4. Download Maven software
5. Extract the Maven Zip file
6. Add M2_HOME in environment variables upto 'Maven' directory
7. Set path for Maven (upto Maven/bin directory)

*To provide instructions to the OS we are adding the installed location path in environment variables.

---------------------------------------------------------------------------------
we can create standalone application using maven in CLI(command line) or in IDE 
we can create web application using maven in IDE

create maven project from IDE and observe folder structure:
src/main/java: project source code we should here
src/main/resources: configuration files we should write here (xml, yml property files)
src/test/java: Unit test code we should write here (JUNIT)
src/test/resources: Unit testing related configuration files.
target: .class file will be created here
pom.xml: Maven configuration file (here we can add the dependencies that is either from local repo (C://user/uname/.m2) or central repo (https://mvnrepository.com/)) or from remote repository (IT companies maintain this)

<exclusion>: exclude dependency means if we add spring-context dependency, in this dependency there are lot of child dependencies we dont want any child dependency. so to remove this we use exclusion, if we place all unwanted dependencies then in future we may get out of memory exceptions.

clean goal: clears the target folder (clean install)
-> maven install goal is used to install shared libraries into maven repositories (local or remote)
Note: shared libraries nothing but the libraries which we want to use in multiple projects

-> shared libraries will access as a dependency
---------------------------------------------------------------------------------

Maven Multi Module Project:
> create maven project with 'packaging' type as pom (this will act as parent object)
> Inside parent project we can create child projects (child projects are called as maven modules)
> one parent project can contain multiple childs (multiple modules)
> right click on parent project-> new-> maven-> maven module-> create it.
Note: Observe 'parent project' pom.xml and 'module project' pom.xml


