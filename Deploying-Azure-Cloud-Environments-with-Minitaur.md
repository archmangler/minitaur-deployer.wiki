Welcome to the minitaur-deployer wiki!

* This wiki contains the deployment and operational guide for minitaur which will allow you to deploy the following architecture in the Azure Cloud using "infrastructure as code":

![image](https://github.com/user-attachments/assets/bc058f52-3b56-496e-b731-d98c3452e27c)

## Pre-requisites

Before you can enjoy Cloud Infrastructure as Code with the Minitaur codebase you will need the following items:

* Access to a private GitHub repository (GitHub username and token)
* Rancher Desktop for local deployment (to run the deployer as a local kubernetes application on your computer)
* Azure Tenant with a single unused ("empty") subscription

With these items you can enjoy CI/CD using Jenkins, GitOps, infrastructure as code (IaC) with Terraform and immutable infrastructure with Docker and Kubernetes as well as Jenkins "pipeline as code" (PasC).  

## Deployment Procedure

To build a fully functional Azure Cloud startup foundation, follow these steps:

### 1. Fork or clone and add the Minitaur repository to your own GitHub space.
### 2. Customise the Jenkins deployer details with the new repository location
### 3. Run Rancher Desktop for a Kubernetes environment
### 4. Deploy the Minitaur Jenkins deployer to local kubernetes
### 5. Login to Jenkins and review the deployment pipelines
### 6. Configure Terraform for your Azure Tenant Subscription
### 7. Login and run the bootstrap and deployment pipeline
### 8. Review the infrastructure using the Azure Portal
### 9. [OPTIONAL] Run the "tear down" (destroy) pipeline to remove all infrastructure.

## Conclusion

* We've provided a stable, known good starting point for an Azure Cloud "startup" environment.
* With this foundation you can develop your infrastructure aligned to a range of good practice technologies: Configuration as Code. Infrastructure as Code. Immutable infrastructure, GitOps. 

## Support

* Reach out via email () or via the GitHub issues link for help, if needed.
  