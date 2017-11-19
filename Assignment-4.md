Welcome to the AppCatalogCLI wiki!

Repo Link : https://github.com/shubhamkr1/AppCatalogCLI

Status : Complete. Import of Modules, Interface and Deployment is working.

In the Browse Application Modules page, the App Catalog section list all the Modules, Interface and Deployment used to create experiment on that Gateway Instance. Currently, all these details are either created or added manually. My goal is to automate this process by exporting these details into a JSON file which then can be imported into new installation.

Currently, I am able to create JSON file for Application deployments. 

I have written python code to export data in JSON format into a text file.I have also written import code I have to test if import code is able to create required objects in gateway.

**Steps to run the code**

To export all modules, interface and deployments in JSON format

1. Generate accesstoken using following command -

``` curl --data "username=USERNAME&password=PASSWORD" https://dev.apptestdrive.airavata.org/api-login```

URL procided above shouldbe the URL of gateway you want to export Application Catalog

2. Give GatewayId and AccessToken in airavata.ini

3. Run export.py . It take one parameter USERNAME.

``` python3 export.py getdeploy USERNAME```

Three files will generate - DeploysData.txt, InterfaceData.txt and NodulesData.txt.

To import all modules, interface and deployments

1. Generate accesstoken using following command -

``` curl --data "username=USERNAME&password=PASSWORD" https://dev.apptestdrive.airavata.org/api-login```

URL procided above shouldbe the URL of gateway you want to import Application Catalog

2. Give Username, GatewayId and AccessToken in airavata.ini

3. Run import2.py

``` python3 import2.py ```



