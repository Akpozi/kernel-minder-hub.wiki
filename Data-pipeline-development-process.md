This document explains the kernelminderhub repository structure and data pipeline development process. See [Developer onboarding](https://dev.azure.com/kernelminderdev/kernelminderhub/_wiki/wikis/kernelminderhub.wiki/1362/Developer-onboarding) for instructions on configuring your local development environment. 

# kernelminderhub repository structure
The structure was created using the Databricks CLI command `databricks bundle init`. All our components are currently stored within the same bundle.

To understand the default bundle template have a look at this video.

[![Video walkthrough](https://img.youtube.com/vi/uG0dTF5mmvc/0.jpg)](https://www.youtube.com/watch?v=uG0dTF5mmvc&t=345s)

The most important components of the [kernelminderhub repository](https://dev.azure.com/kernelminderdev/_git/kernelminderhub) are listed below.

- Root
  - databricks.yml is used to define the target workspaces for different parts of the development process.
    - dev target points to [kernelminderhub-dev-adb](https://adb-7139929835451281.1.azuredatabricks.net/aad/auth) and it is used by kernelminderhub developers
    - test target points to [kernelminderhub-dev-adb](https://adb-7139929835451281.1.azuredatabricks.net/aad/auth) and it is used in the kernelminderhub build pipeline
    - prod target points to [kernelminderhub-prod-adb](https://adb-1322746126459519.19.azuredatabricks.net/aad/auth) and it is used in the kernelminderhub build pipeline
  - setup.py for dependency installation
- build-pipelines
  - pr-pipeline defines Azure DevOps Pipeline [Pull Request pipeline](<https://dev.azure.com/kernelminderdev/kernelminderhub/_build?definitionId=464>)
  
  - azure-pipelines.yml defines Azure DevOps Pipeline [kernelminderhub](<https://dev.azure.com/kernelminderdev/kernelminderhub/_build?definitionId=418>)
    - deploy-steps.yml used in the kernelminderhub pipeline to execute bundle deployment in test and prod environments
    - run-data-pipeline.yml used in the kernelminderhub pipeline to execute data pipelines

- helpers
    - Contains excel_to_json.py which can be pointed to Excel file containing the table definitions. Creates tables.json files which are stored in source system specific folders under src.

- resources
  - yml files for defining Databricks workflows and DLT pipelines
    - each workflow and DLT pipeline have their own yml file
    - these files are used to define various workflow / pipeline attributes including:
      - schedule
      - execution mode
      - cluster size
- src
  - dltlib
    - dltlib.py contains the common DLT functions which are shared by multiple DLT pipelines
    - load_sap_salescloud.py contains functions for fetching data from SAP API
  - source system specific folders for e.g. misswin, salescloud contain:
      - python notebooks
        - typically there is a single for loop for each data quality level (bronze, silver, gold)
      - table configuration json file
           - list of tables to be processed on bronze and silver layers
           - processing rules for tables and columns
      - sql files for creating gold tables
        - SQL query which often joins multiple silver tables to create a single gold table

# Development and Deployment guidelines
- All development tasks require a User Story created for it and a new branch (for example: feature/12345_New-Feature) 
    - Note the 3 part naming convention. <userstory type> / <userstoryID> _ <user-story-name-with-kebab-case> 
- All pull requests should have another person approving the request
  - Additional people can be added as per requirement and knowledge area
- main branch is protected and can only be changed with a pull request
- No development/changes done directly to production. All changes must go through a pull request

Open the following picture in a separate Window so you can look at it while reading the following steps:
![Mirka-Development process.drawio.png](/.attachments/Mirka-Development%20process.drawio-5704a011-cf30-467d-b650-16d65b20562a.png)

## 1. Development & Debugging
Developer makes changes to kernelminderhub files on his pc. He deploys and runs the data pipelines using DAB commands in the CLI. The commands must be run from the same directory as the bundle configuration file. This directory is also known as the bundle root:

`databricks bundle validate`
Before you deploy artifacts or run a job/pipeline, you should make sure that your bundle configuration files are syntactically correct. [Official documentation](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks#step-3-validate-the-bundle-configuration-files)

`databricks bundle deploy` 
To deploy a personal copy of the kernelminderhub data pipelines in the dev workspace. [Official documentation](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks#step-4-deploy-the-bundle)

These personal jobs/pipelines can be identified by the prefix **[dev developer_name]**.
![image.png](/.attachments/image-91c55694-92c2-49d4-9dba-ef1adaff8081.png)

`databricks bundle run <pipeline_name>` 
To run a specific job or pipeline, run the `databricks bundle run <pipeline_name>` command from the bundle root. You must specify the job or pipeline declared within the bundle configuration files. [Official documentation](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/work-tasks#step-5-run-the-bundle)



 The pipelines use the personal catalog **dev_developer_name** to ensure the pipelines can be executed without interference from other developers. This catalog is only accessible from the dev workspace.
![image.png](/.attachments/image-43ab276f-06c3-404e-aba4-aba25aaa3fc9.png)

## 2. Git commit + push
Once the developer is satisfied with the code changes, he can commit them locally and push the new commit to kernelminderhub git repo in Azure DevOps.

Pushing the code to Azure DevOps repository allows you to:
- share code with other developers
- Run the kernelminderhub build pipeline to test your code against test environment (4)

## 3. Pull Request
Developer creates a pull request in Azure DevOps when the feature branch is ready to be merged. 

Opening a pull request triggers automatically the [Pull Request pipeline](https://dev.azure.com/kernelminderdev/kernelminderhub/_build?definitionId=464) which performs code validation. 
Code review is done by another person. Once approved, the PR can be completed.

## 4. Test Deployment
Start the kernelminderhub build pipeline in Azure DevOps from your feature branch to test your code using the Azure service principal instead of your own credentials. 

The data pipeline is executed against the "Test" target defined in databricks.yml.

## 5. Production Deployment
Production deployment is done with the kernelminderhub build pipeline automatically once the pull request is completed and the feature branch is merged into main branch of kernelminderhub repository. During production deployment all of the Data pipelines are executed in production workspace (prod target in databricks.yml).
 
# Next steps
Go through the child pages to learn how to perform common data development tasks.