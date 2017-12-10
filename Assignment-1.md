## Design

[[https://github.com/airavata-courses/sachinkariyattin/blob/master/Assignment%201/images/design.PNG]]

## Installation and Configuration steps
* Install Flask:
  
  `pip install Flask`
* Download glassfish 
  http://download.oracle.com/glassfish/5.0/promoted/latest-glassfish.zip
  * unzip it to a folder after downloading
  * Go to bin/asadmin and execute the following command
   `./asadmin create-domain --user admin --instanceport 10080 domain2 `
  * After successful domain creation, start the domain
    `./asadmin start-domain domain2` 
* Install Node.js
  https://nodejs.org/en/download/
* Install JDK
  http://www.oracle.com/technetwork/java/javase/downloads/index.html
* Download Maven
  https://maven.apache.org/download.cgi 
* Install MySQL
  * https://dev.mysql.com/downloads/file/?id=471661
  * Once installed, create database with name "registry" (username: root, password: 1234567)
  * If you want to give different credentials, go to *Assignment 1\JavaMicroservice\src\main\java\com\sachin\services\RegistryService.java* and edit the username and password.
  * Connect to "registry" database and create table "logservice" with column name "messages varchar(50)"

## Starting the Microservices
* Flask Microservice
  * Go to Assignment 1\flask folder and execute the following command
  `python flaskservice.py`
  * It should start running on http://localhost:5000
* Java Microservice
  * Go to "Assignment 1\JavaMicroservice"
  * Run the following command to build `mvn clean install`
  * Once the build is successful, goto http://localhost:4848 (glassfish admin console)
  * Click on "Deploy an Application" --> Choose the .war (JavaMicroservice\target\JavaMicroservice.war) and select type 
    "Web Application" --> Set "Context Root" to "JavaMicroservice" and click on OK.
  * Once deployed, click on "launch"
* Deploying the UI
  * Go to UI folder
  * Execute `npm install connect serve-static`
  * Execute `node server.js`
* API Gateway
  * Go to apigateway folder
  * Install API Gateway with the following command `npm install -g express-gateway`
  * Execute `npm start`
  * This will start the API gateway

Once the services are started, you should be able to access the UI with the following URL `http://localhost:8080/index.html`

Enter a message and click on "Submit"  
Click on "Display" to see the entered message with appended string (try to reload the page if you don't see any output, due to some latency with MySQL)

## Example Input and output
 Input - `Hello`   
 Output - `HelloFlasAppendedbyJavaMicroservice`



 

    

  