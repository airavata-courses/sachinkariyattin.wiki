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

