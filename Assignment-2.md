## Design

[[https://github.com/airavata-courses/sachinkariyattin/blob/Assignment_2/Assignment%202/images/design.PNG]]

### Microservice 1 (Flask)
 This Microservice takes the input from the user and appends "Flas" string to it and sends it to Microservice 2. This is developed using Flask framework.

### Microservice 2 (REST)
  This receives the input and appends the string "AppendedbyJavaMicroservice" and sends it to the next microservice. This is developed using Java

### Microservice 3 (Registry)
  This microservice stores the received input in the MySQL database and also fetches all the data stored in the database.

### API Gateway (express-gateway)
  More about Express Gateway on http://www.express-gateway.io . This has been configured to expose all the microservices

### UI (Angular JS)
  The UI is developed using the Angular JS 1.x. It is run using the simple Node.js server instance 

# Jenkins
* Go to [http://149.165.157.130:10080](http://149.165.157.130:10080) to access the Jenkins home page.
> Send me an email for Jenkins username and password (skariyat@indiana.edu) 
* Click on 'Build now' option of the **Docker Deploy** job.
* The build process involves the following steps (you can look at the Jenkins console output for more details)  
      * Pull the code from the git repository(current).  
      * Build individual modules (for eg: `mvn clean install`)  
      * Build the docker containers for each module.  
      * Finally deploy the docker containers after post build.  
* Once the build is successful, the UI can be accessed here [http://149.165.157.130:7070/index.html](http://149.165.157.130:7070/index.html)
* This setup uses RabbitMQ for communication and MySQL for storing data. RabbitMQ and MySQL are deployed on the host `149.165.157.125:3306`.

## Services
* UI: [http://149.165.157.130:7070/index.html](http://149.165.157.130:7070/index.html)
* Microservice 1: [http://149.165.157.130:7070/flask/sometext](http://149.165.157.130:7070/flask/sometext)
* Microservice 2:  [http://149.165.157.130:7070/JavaMicroservice/webapi/sendmessage/sometext](http://149.165.157.130:7070/JavaMicroservice/webapi/sendmessage/sometext) (_Note_: Displays a blank page)
* Microservice 3: [http://149.165.157.130:7070/JavaMicroservice/webapi/register](http://149.165.157.130:7070/JavaMicroservice/webapi/register) (Database results)
* Microservice 3: [http://149.165.157.130:7070/JavaMicroservice/webapi/register/reg/sometext](http://149.165.157.130:7070/JavaMicroservice/webapi/register/reg/sometext) (Database update)

## Testing
* Go to the UI ([http://149.165.157.130:7070/index.html](http://149.165.157.130:7070/index.html)) and enter any string and click on 'Submit'.  
* Click on 'Display' to see the output.
* The input string will be appended by another string by each microservice and finally stored in the database. 
* Note: If you don't see the output for the entered string when you click on 'Display', Go to [http://149.165.157.130:7070/JavaMicroservice/webapi/sendmessage/sometext](http://149.165.157.130:7070/JavaMicroservice/webapi/sendmessage/sometext) and then check again. Going to that URL will manually trigger the RabbitMQ receive() function.

### Example Input and output
 Input - `Hello`   
 Output - `HelloFlasAppendedbyJavaMicroservice`


# Manually deploying the containers

## Repository clone

* Clone the repo and switch to remote branch Assignment_2  
   `git checkout Assignment_2`

## Starting the UI server
    docker pull skariyat/nodeui 
    docker run -d -p 8090:8090 skariyat/nodeui

## Starting the Flask service
    docker pull skariyat/flaskservice
    docker run -d -p 5000:5000 skariyat/flaskservice

## Starting the Java service
    docker pull skariyat/javaservice
    docker run -d -p 9090:8080 skariyat/javaservice

## Starting the API gateway
* Go to apigateway folder and run the following command
* `npm install express-gateway`
* `npm start`
* This will start the api gateway.

## MySQL 
* MySQL is deployed on host `149.165.157.125:3306`. Docker containers communicate with the same host. No additional config is needed.


