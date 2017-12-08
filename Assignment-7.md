For my assignment 6 and 7, I will be working on Developing more airavata python samples in python sdk module . I will break up this work into assignment 6 and 7.

I see the current code is written in Python 2.7 and requires Thrift 0.10.0 compile.

JIRA - https://issues.apache.org/jira/browse/AIRAVATA-1643

Pull request - https://github.com/apache/airavata/pull/153

Dependencies -
Python 2.7
Thrift 0.10.0

**Steps to run code -**

First add all the required details in airavata-client.properties file present in airavata\airavata-api\airavata-client-sdks\airavata-python-sdk\src\main\resources\conf. Please provide hotname, port no. username, gateway id and token.

To generate token run following command with your username and password -

```curl --data "username=USERNAME&password=PASSWORD" http://XYZ.airavata.org/api-login```

To check what parameters are required to run particular python code, run following

```python CODEFILE.py --help```

This will give some output. Under section positional argument it list all the required argument you need to provide (separated by space) to run the code.

``` python CODEFILE.py arg1 arg2 ....```

