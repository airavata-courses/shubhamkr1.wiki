Welcome to the AppCatalogCLI wiki!

Repo Link : https://github.com/shubhamkr1/airavata/tree/appcatalog_cli/airavata-api/airavata-client-sdks/airavata-python-sdk/src/main/resources/samples

Pull request : https://github.com/apache/airavata/pull/147

JIRA : https://issues.apache.org/jira/browse/AIRAVATA-2559

Status : Complete. Import of Modules, Interface and Deployment is working.

In the Browse Application Modules page, the App Catalog section list all the Modules, Interface and Deployment used to create experiment on that Gateway Instance. Currently, all these details are either created or added manually. My goal is to automate this process by exporting these details into a JSON file which then can be imported into new installation.

Currently, I am able to create JSON file for Application deployments. 

I have written python code to export data in JSON format into a text file.I have also written import code I have to test if import code is able to create required objects in gateway.

**Steps to run the code**

To export all modules, interface and deployments in JSON format

1. Generate Accesstoken using following command -

``` curl --data "username=USERNAME&password=PASSWORD" https://dev.apptestdrive.airavata.org/api-login```

URL provided above should be the URL of gateway from which you want to export Application Catalog

2. Give GatewayId and AccessToken in airavata.ini file

3. Run export_application_catalog.py . It takes one parameter USERNAME.

``` python3 export_application_catalog.py getdeploy USERNAME```

Three files will generate - DeploysData.txt, InterfaceData.txt and NodulesData.txt. These file contain all the required data to import in JSON format.

To import all modules, interface and deployments

1. Generate Accesstoken using following command -

``` curl --data "username=USERNAME&password=PASSWORD" https://dev.apptestdrive.airavata.org/api-login```

URL provided above should be the URL of gateway to which you want to import Application Catalog

2. Give Username, GatewayId and AccessToken in airavata.ini

3. Run import_application_catalog.py

``` python3 import_application_catalog.py ```



