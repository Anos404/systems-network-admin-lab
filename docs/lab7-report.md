
# LAB 07 – Infrastructure as Code, Git and CI/CD Pipeline Administration

## 1. Introduction
This laboratory demonstrates version control using Git and GitHub, Docker containerization, and automation using GitHub Actions.

## 2. Tools Used
- Ubuntu Linux
- Git
- GitHub
- Docker
- GitHub Actions

## 3. Git Version Control
A Git repository was created to manage project files.

The following operations were performed:
- Git initialization
- Adding and committing files
- Creating a feature branch
- Pushing changes to GitHub
- Creating a Pull Request

Code review helps identify errors and improves collaboration. Git version history allows developers to track and restore previous changes.

## 4. Infrastructure and Terraform
Terraform was not implemented in this laboratory exercise.

Docker was selected as the containerization tool for the application.

Terraform state files normally record managed infrastructure resources and their configuration. State files should be protected because they may contain sensitive information.

## 5. Continuous Integration and Continuous Deployment

Continuous Integration (CI):
CI automatically checks and tests code changes whenever developers push changes or create Pull Requests.

Continuous Deployment (CD):
CD automates releasing validated application changes into a deployment environment.

## 6. CI Pipeline Stages
The GitHub Actions pipeline performs these stages:

1. Checkout repository.
2. Build Docker image.
3. Run Docker container.
4. Test website using HTTP requests.
5. Clean up the test container.

## 7. Deployment Process
The application is packaged using Docker and tested through GitHub Actions.

The pipeline runs automatically when code is pushed or a Pull Request is created.

## 8. Rollback Strategy
If a new release fails, the team can return to a known-good version.

Git provides version history for identifying previous commits.

The following command can revert an incorrect commit:

git revert COMMIT_ID

The reverted change can then be pushed to GitHub and tested again through the CI pipeline.

## 9. Conclusion
This laboratory demonstrated Git version control, GitHub repository management, Docker application packaging, and CI pipeline automation.

These tools help improve software delivery, collaboration, testing and infrastructure administration.
