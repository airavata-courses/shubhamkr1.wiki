
Microservices interaction with multiple languages

I have used Nodejs, Python with Flask and Java to create three microservices. They transfer data among themselves using JSON format. I have created UI using jquery and AJAX. UI calls api server. API server send request to nodejs which call python which in turn calls java service. Some data is also passed in between the services. I have tested it on Windows 7 64-bit and Ubuntu 16.04 64 bit(VM).


Architechture diagram Link
<https://imgur.com/a/MQ2zj/>

Description: API server is calling all three services. "Nodejs" service is fetching item name from SQLite3 database and calling python service. Python service takes item name argument and call java service. Java service is returning hello to UI. Each service append a string to the request send to UI. Python service also appends item_name json object send to it through nodejs. 

Test on Windows 7 or Linux

Please install the following

1. Nodejs from https://nodejs.org/en/.
2. Python 2.7.x
3. Flask latest version from http://flask.pocoo.org/
4. JDK version 8
5. Maven

After python installation , run following-
 *  pip install requests


After node installation , run following-
 *  npm install sqlite3
 *  npm install request

To test individual services, please run all services, as one service is calling another.

Steps for Node server

1. Go to node_microservice folder.
2. Run index.js file

node index.js

Terminal would show message -
  Example app listening on port 3000!
  api url = http://localhost:3000/service1

Steps for Python server

1. Go to python_microservice folder
2. Run hello.py
3. python hello.py

   api url = http://localhost:5000/calculate/items=john

Steps for Java Spring server

1. Go to java_microservice folder.
2. Run following command.
   
   mvn clean install

3. Go to target folder.

   java -jar Invoice-0.0.1-SNAPSHOT.jar

   api url = http://localhost:8080/invoice This sends hello response

Steps to run UI on server
1. Go to UI folder
2. run following command 
   python UIserver.py
3. Open browser and type http://localhost:5555/

Steps to run API server
1. Go to api_server folder
2. Run the following command
   node apiserver.js

It runs on port 20000.

To test all services, please run all servers and then use User Interface to test the working of services. 