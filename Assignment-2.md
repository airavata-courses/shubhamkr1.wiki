Project is still under progress.

I have implemented Rabbitmq communication between API server and node service, node and python service & python to API server.They are working on local machine.
I have dockerized API server, node and python services. Currently services are not accessible from inside docker.

Architecture diagram-
<https://imgur.com/LwMufEr>

Dependencies (if run on local machine)-
 1. Rabbitmq
 2. Docker

You can download the code from assignment 2 branch, 
 1. Go to Assignment2/node_rabbitmq
 2. Run following to build image-

  ``` docker build -t nodeimage:v1 .``` 
 3. Run following to run 

  ``` docker run -p 3000:3000 nodeimage```

For python service
 1. Go to Assignment2/python_microservice
 2. Run following to build image-

   ```docker build -t pythonimage:v1 . ```
 3. Run following to run 

   ```docker run -p 5000:5000 pythonimage```
 
For API server
 1. Go to Assignment2/api-server
 2. Run following to build image-

   ```docker build -t api_image:v1 . ```
 3. Run following to run 

   ```docker run -p 20000:20000 api_image:v1```
 
To access UI
 1. Go to Assignment2/UI
 2. Run the following 

    ```python UIserver.py```
 
Enter any string in textbox  and press send button. UI send the text to API which sends it to node service using Rabbitmq, then it is further send to python service via queue and then python send result back to API server. API finally send message to UI.
  
 