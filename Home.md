# Final Report

![Apache Airavata](http://airavata.apache.org/assets/img/airavata-brand.png)

Following report lists my contributions to Apache Airavata as part of the Science Gateway Architecture Fall 2017 course. The details of the assignments and problems that I worked on throughout the course are given below. For more details, please refer the links given in each of the assignment section.

## Assignment 3
 
### Problem Statement :

Create CLI for Airavata Launch experiment API
The goal was to create simple client side code in Python to Launch experiment.

**JIRA** - https://issues.apache.org/jira/browse/AIRAVATA-2530

### Solution method :

I checked the Airavata API documentation to know about the API functions, required arguments and return type.  I also checked for argument parser libraries available in python. I chose to work with argparse library as it had better documentation and working examples. I tried working with click but it did not work in some cases. Python code was created which communicates with Airavata API and launches experiment given experiment anme and username as parameters.

Git Repo – https://github.com/shubhamkr1/airavata-CLI/tree/master

### Evaluation :
Tested on Jetstream VM using Ubuntu 16.04 OS.

### Related Wiki :
https://github.com/airavata-courses/shubhamkr1/wiki/Assignment-3

## Assignment 4

### Problem Statement :

Create CLI tool to export Application Catalog information

In the Browse Application Modules page, the App Catalog section list all the Modules, Interface and Deployment used to create experiment on that Gateway Instance. Currently, all these details are either created or added manually. The goal here was to automate this process by exporting these details into a JSON file which then can be imported into new installation.

**JIRA**- https://issues.apache.org/jira/browse/AIRAVATA-2559

### Solution method :
I checked the related API functions and data structure used for Application Modules, Interface and Deployment objects. I consulted Marcus for technical details, code related issues and some idea on how to create objects and import them.

### Evaluation :
I tested the code on new Gateway Instance. I imported the Applicatio Catalog details from https://dev.testdrive.airavata.org/ and imported into http://dev.apptestdrive.airavata.org/.

Pull Request : https://github.com/apache/airavata/pull/147

### Related communication:
Following the archive link to discussion in mailing list for this assignment –
https://lists.apache.org/thread.html/e0919efcbfa4e5b210503d04f738ccab412efa6164826b6f740553a2@%3Cdev.airavata.apache.org%3E

### Related Wiki :
https://github.com/airavata-courses/shubhamkr1/wiki/Assignment-4

## Assignment 5

### Problem Statement : Add Group Visibility field in UserGroup Entity of Sharing Service

The goal was to add the Group Visibility enum type field where PRIVATE value is 1, PUBLIC value is 2, in UserGroup Entity of Sharing Service.

**JIRA** - https://issues.apache.org/jira/browse/AIRAVATA-2592

### Solution method :
I read the documentation for Sharing service and model used to implement this here - http://airavata.readthedocs.io/en/latest/Sharing-Introduction/. I read the code present in Sharing Server and sample client  code and understood the flow of Sharing service. I modified thrift files and created sample java client to test this.

### Evaluation :
I tried testing this locally. I made a Java client that retrieved UserGroup record. But Sharing server in Airavata gave error when Java client was also running locally.

**Pull request** : https://github.com/apache/airavata/pull/145

### Related Communication :
https://lists.apache.org/thread.html/5a9a4202733de9f19696cca0fcd8d0a8ecf07a804524c230e7356296@%3Cdev.airavata.apache.org%3E

https://lists.apache.org/thread.html/623c9c01542f0576a639345c10eb48246776337253dbc4b0c1033b1e@%3Cdev.airavata.apache.org%3E

### Related Wiki:
https://github.com/airavata-courses/shubhamkr1/wiki/Assignment-5

## Assignment 6 and 7 :

### Problem Statement:
Developing more airavata python samples in python sdk module 

**JIRA** - https://issues.apache.org/jira/browse/AIRAVATA-1643

### Solution method :
I checked the code present in client sdk PHP smaples and referred the API documentation. Some of the work done in this project is similar to work one in Assignment 3 and 4.

### Evaluation :
I tested the code locally on Cent OS VM.

### Pull requests :

https://github.com/apache/airavata/pull/150

https://github.com/apache/airavata/pull/153

### Related Communication :

https://lists.apache.org/thread.html/b51a11577d411bf0e5ae4a96d9d88528538b3592cb809150b74aa603@%3Cdev.airavata.apache.org%3E

### Related Wiki :

https://github.com/airavata-courses/shubhamkr1/wiki/Assignment-6

https://github.com/airavata-courses/shubhamkr1/wiki/Assignment-7

