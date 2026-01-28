# Introduction
The purpose of this document is to introduce high level components of the kernelminderhub projects and guide the reader to more detailed documentation.

## Development platforms
The kernelminderhub development takes place on multiple different platforms. 
- Developer laptop
- Databricks workspace
- Azure DevOps
- Azure

The most common development tasks are related to data pipeline development and they can be completed on your laptop.


## Source code
There are two main git repositories related to Data Hub:
- [kernelminderhub](https://dev.azure.com/kernelminderdev/_git/kernelminderhub)
  - Contains Data pipeline configuration and source code

- [kernelminderhub infrastructure](https://dev.azure.com/kernelminderdev/_git/kernelminderhub%20Infrastructure)
  - Contains Terraform templates for maintaining Azure infrastructure and Databricks workspace configuration
  - Accessible only for Architects and Core team

## Databricks environments
There are three Databricks workspaces:
- Dev for pipeline development and testing
- Prod for production pipelines
- Sandbox for ad hoc analytics
  - not used for data pipeline development

You can find these workspaces in [the Databricks account console](https://accounts.azuredatabricks.net/workspace-select). (only accessible by account admins)

### Unity Catalog
All three Data Hub workspaces are connected to [Unity Catalog](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/). This allows:
- centralised user and group management
- data access management
- easy sharing of data between different workspaces
- improved search functionality for finding tables, notebooks and queries inside Databricks

# Getting started with data pipeline development
kernelminderhub data pipelines are developed using [Databricks Asset Bundles (DAB)](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/) and Azure DevOps pipelines. 

Using DAB, you can develop the data pipelines on your laptop and test the code on the Databricks development environment.
 
[Here's a good introduction on Youtube](https://www.youtube.com/watch?v=uG0dTF5mmvc) to help you understand why we want to use DAB and how they are structured.



## 1. Requirements for local development
Install the following tools to develop data pipelines on your pc: 
- [git](https://git-scm.com/)
- [VS Code](https://code.visualstudio.com/)
- [Python](https://www.python.org/downloads/)
- [pip](https://pip.pypa.io/en/stable/installation/)
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
- [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/#install-the-cli)


## 2. Azure DevOps configuration for data engineers
1. Check your [access level in Azure DevOps](https://learn.microsoft.com/en-us/azure/devops/organizations/security/access-levels?view=azure-devops)
   - By default you are assigned "stakeholder" license which does not allow using git repositories or other developer features.
   - You should either have "basic" license or Visual Studio subscription to use developer features in ADO.
1. Verify that you can access to the Data Hub project:
   - [kernelminderhub](https://dev.azure.com/kernelminderdev/_git/kernelminderhub?path=%2F&version=GBmain&_a=contents)
   - [kernelminderhub infrastructure](https://dev.azure.com/kernelminderdev/_git/kernelminderhub%20Infrastructure). (Not needed for data engineers)
   - If you lack access to either project, contact @<James>  or @<Mark> .


## 3. Configure authentication against Databricks
1. [Create a Personal Access Token (PAT)](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#--azure-databricks-personal-access-token-authentication) which you will use to authenticate against the [Databricks development workspace](https://adb-7139929835451281.1.azuredatabricks.net/?o=7139929835451281#). 

1. Store the PAT in your personal password manager.

1. Create a new [connection profile using the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/authentication#--azure-databricks-personal-access-token-authentication) on your laptop.
    1.  Open a terminal and run `databricks configure`
    1.  Insert the dev workspace url `https://adb-xxxxxxxxxxxxxxx.x.azuredatabricks.net/`
    1.  Insert your personal PAT when prompted.
    1.  You are now authenticated towards the dev workspace.

  -  The connection profiles are stored under your [personal folder in a .databrickscfg file](https://learn.microsoft.com/en-gb/azure/databricks/dev-tools/cli/profiles#:~:text=By%20default%2C%20the,operating%20system%E2%80%99s%20documentation.). 

## 4. Ensure Azure Key Vault access
Azure keyvaults are accessed through secret scopes in Databricks. Developer needs to belong to either `data_engineer` or `ext_atea` user group on account level. 
If a new user group have been created then an databricks admin needs to [grant access to that group through databricks-cli](https://dev.azure.com/kernelminderdev/kernelminderhub/_wiki/wikis/kernelminderhub.wiki/1603/User-management-Catalogs-schemas-and-permissions).

## 5. Clone the kernelminderhub git repo
Open [the kernelminderhub repository](https://dev.azure.com/kernelminderdev/_git/kernelminderhub) and clone the repository to your desired location using VSCode.

You may also use git on the command line:
`git clone https://kernelminderdev@dev.azure.com/kernelminderdev/kernelminderhub/_git/kernelminderhub`


## 6. Deploy and test kernelminderhub pipelines in dev environment
You can use Databricks CLI to deploy and run kernelminderhub pipelines in the dev environment. 
1. Deploy your personal copy of the repository
`databricks bundle deploy`
These personal jobs/pipelines can be identified by the prefix **[dev developer_name]**.
![image.png](/.attachments/image-91c55694-92c2-49d4-9dba-ef1adaff8081.png)

1. Make sure that you have a personal catalog in the [Databricks development workspace](https://adb-7139929835451281.1.azuredatabricks.net/explore/data?o=7139929835451281). Check the catalog explorer and find a catalog "dev_yourfirstname_yourlastname". If you do not have a personal catalog, contact @<Antony>.
![image.png](/.attachments/image-43ab276f-06c3-404e-aba4-aba25aaa3fc9.png)
1. Run your copy of the Azure cost pipeline
 `databricks bundle run azurecost_pipeline`
Executing the Azure cost pipeline should take around 6 minutes. When you run the command in the CLI you will get a link to the pipeline so you can follow the status from the Databricks UI. The status of the pipeline is also shown in the CLI.

When you run a pipeline through the `databricks bundle run <pipeline>` command, the pipeline will be executed in Development mode. This will stay on for 2 hours after it has finished, so the developer should shut it down when they stop their development session. The job cluster can be shut down from [Compute>Job compute](https://adb-7139929835451281.1.azuredatabricks.net/?o=7139929835451281#setting/clusters/automated)

Once it has completed successfully,you should be ready to start doing [Data pipeline development](https://dev.azure.com/kernelminderdev/kernelminderhub/_wiki/wikis/kernelminderhub.wiki/1371/Development). 


# Optional

## Python packages
- Python requirements can be installed by after cloning the kernelminderhub repo to local environment: 
```pip install -e ".[local,test]"```

### Optional authentication methods: 
You can also use short-lived Entra ID tokens to authenticate against Databricks. This is useful when you are working on the Azure infrastructure with Terraform.
- Use Azure CLI to acquire a token
  - [Get Azure AD tokens using the Azure CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/api/latest/aad/user-aad-token)
- Authenticate against Databricks using Entra ID (Azure Active Directory) tokens:
   - [Set up authentication using an Azure AD token](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/#---set-up-authentication-using-an-azure-ad-token)