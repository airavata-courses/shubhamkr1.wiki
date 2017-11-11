Welcome to the AppCatalogCLI wiki!

Status : In progress

In the Browse Application Modules page, the App Catalog section list all the Modules, Interface and Deployment used to create experiment on that Gateway Instance. Currently, all these details are either created or added manually. My goal is to automate this process by exporting these details into a JSON file which then can be imported into new installation.

Currently, I am able to create JSON file for Application deployments. I have not tested it by importing JSON file to create new object in Gateway.

Update : I have written python code to export data in JSON format into a text file.I have also written import code I have to test if import code is able to create required objects in gateway.