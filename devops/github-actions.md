# Github Actions

| Term            | Description                                   |
|-----------------|-----------------------------------------------|
| CI/CD           | Continuous Integration and Continuous Deployment |
| GitHub Actions  | Automation platform for CI/CD in GitHub repositories |
| Workflow        | A set of automated steps for building, testing, and deploying code |
| Job             | A unit of work within a workflow, such as compiling code |
| Runner          | A virtual machine or environment for running jobs |
| Workflow File   | A YAML file defining the steps and triggers for a workflow |
| Trigger         | An event that starts a workflow, e.g., push, pull request, or schedule |
| Artifact        | Files or data produced by a job, often used for deployment |
| Actions Marketplace | A library of pre-built actions for common tasks |
| Environments    | Deployment targets for code, like production or staging |


---

### Create a new Github repository from the command line using cURL 

```sh
# new_repo.sh
curl -F login=$( git config github.user ) -F token=$( git config github.token ) https://github.com/api/v2/yaml/repos/create -F name=$1
```
