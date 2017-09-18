# Jenkins
* Go to [http://149.165.157.130:10080](http://149.165.157.130:10080) to access the Jenkins home page.
* Username: `jenkinsuser`  Password: `btown123` 
* Click on 'Build now' option of the Docker Deploy job.
* The build steps are given below (you can look at the Jenkins console output for more details)  
      * Pull the code from the git repository(current).  
      * Build individual modules (for eg: `mvn clean install`)  
      * Build the docker containers for each module.  
      * Finally deploy the docker containers after post build.  
* Once the build is successful, the UI can be accessed here [http://149.165.157.130:7070/index.html](http://149.165.157.130:7070/index.html)
* This setup uses RabbitMQ for communication and MySQL for storing data. RabbitMQ is deployed as a docker container on the same host. MySQL is deployed on host `149.165.157.125:3306`.

## Services
* UI: [http://149.165.157.130:7070/index.html](http://149.165.157.130:7070/index.html)
* Microservice 1: [http://149.165.157.130:7070/flask/sometext](http://149.165.157.130:7070/flask/sometext)
* Microservice 2:  [http://149.165.157.130:7070/JavaMicroservice/webapi/sendmessage/sometext](http://149.165.157.130:7070/JavaMicroservice/webapi/sendmessage/sometext) (_Note_: Displays a blank page)
* Microservice 3: [http://149.165.157.130:7070/JavaMicroservice/webapi/register](http://149.165.157.130:7070/JavaMicroservice/webapi/register) (Database results)
* Microservice 3: [http://149.165.157.130:7070/JavaMicroservice/webapi/register/reg/sas](http://149.165.157.130:7070/JavaMicroservice/webapi/register/reg/sas) (Database update)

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

## Starting RabbitMQ docker container
    docker run -d --hostname my-rabbit --name some-rabbit -p 6060:15672 -p 5672:5672 -p 5671:5671 rabbitmq:3-management

## Starting the Flask service
    docker pull skariyat/flaskservice
    docker run -d -p 5000:5000 --link some-rabbit:rabbitmq skariyat/flaskservice`

## Starting the Java service
    docker pull skariyat/javaservice
    docker run -d -p 9090:8080 --link some-rabbit:rabbitmq skariyat/javaservice

## Starting the API gateway
* Go to apigateway folder and run the following command
* `npm install express-gateway`
* `npm start`
* This will start the api gateway.

## MySQL 
* MySQL is deployed on host `149.165.157.125:3306`. Docker containers communicate with the same host. No additional config is needed.

## Accessing the services and UI
* UI should be accessible at `http://localhost:7070/index.html`
* Flask microservice: `http://localhost:5000/flask/<sometext>`
* Java microservice:  `http://localhost:8080/JavaMicroservice/webapi/sendmessage/<sometext>`


