# Continuous Integration & Continuous Delivery/Deployment with AWS

*Continuous Integration* is about integrating/merging code changes frequently (at least once per day).

*Continous Delivery* is about automating the **build**, **test**, and **deployment** functions.

*Continous Deployment* fully automates the entire release process, triggering deployment into production whenever new code gets uploaded and passes through the release pipeline.

AWS offers services for all stages in a CI/CD pipeline:

* **AWS CodeCommit** - Git Repository
* **AWS CodeBuild** - Compile source code, run tests and package code
* **AWS CodeDeploy** - Automate deployment to EC2, on-prem systems and Lambda
* **AWS CodePipeline** - Full CI/CD workflow tool