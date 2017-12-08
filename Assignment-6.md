For my assignment 6 and 7, I will be working on Developing more airavata python samples in python sdk module . I will break up this work into assignment 6 and 7.

I see the current code is written in Python 2.7 and requires Thrift 0.10.0 compile.

JIRA - https://issues.apache.org/jira/browse/AIRAVATA-1643

Pull request - https://github.com/apache/airavata/pull/150

I have tested the code on CentOS VM.

Dependencies -
Python 2.7
Thrift 0.10.0

**Steps to run code -**

First add all the required details in airavata-client.properties file present in airavata\airavata-api\airavata-client-sdks\airavata-python-sdk\src\main\resources\conf. Please provide hotname, port no. username, gateway id and token.

To generate token run following command with your username and password -

```curl --data "username=USERNAME&password=PASSWORD" http://XYZ.airavata.org/api-login```


To run testAiravataClient.py - This test connection to gateway, no parameters required

``` python testAiravataClient.py```

To run launchExperiment.py - experimentID is required as parameter

```python launchExperiment.py expID```

To run getExperiment.py - to find experiment details using experimentID. experimentID is required as parameter

```python getExperiment.py expID```

To run getAllExperimentsInProject.py - projectID is required as parameter

To run deleteExperimet.py - experimentID is required as parameter

```python deleteExperiment.py expID```

To run createExperiment.py - requires applicationID and projectID. You can change experiment name and description in python file.

```python createExperiment.py  appID projID```

To run cloneExperiment.py - requires expID, experiment name and projectID. 

```python cloneExperiment.py  expID expName projID```

