## Repository setup

* Clone the repo and switch to remote branch Assignment_2  
   `git checkout Assignment_2`

## Starting the UI server

* `docker run -d -p 8090:8090 skariyat/nodeui`

## Starting RabbitMQ docker container

* `docker run -d --hostname my-rabbit --name some-rabbit -p 6060:15672 -p 5672:5672 -p 5671:5671 rabbitmq:3-management`

## Starting the Flask service

* `docker run -d -p 5000:5000 --link some-rabbit:rabbitmq skariyat/flaskservice`

## Starting the Java service

* `docker run -d -p 9090:8080 --link some-rabbit:rabbitmq skariyat/javaservice`

## Starting the API gateway
> Note: currently not dockerized
* Go to apigateway folder and run the following command
* `npm install express-gateway`
* `npm start`
* This will start the api gateway.

## MySQL docker container
> TODO

## Accessing the services and UI
* UI should be accessible at `http://localhost:7070/index.html`
* Flask microservice: `http://localhost:5000/flask/<sometext>`
* Java microservice:  `http://localhost:8080/JavaMicroservice/webapi/sendmessage/<sometext>`


