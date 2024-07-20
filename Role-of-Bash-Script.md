# Bot utilizing Bash Script to deploy applications
The bot makes use of two different bash script to automate the deployment of applications in docker containers and also to clean up resources when the application. These includes:
* deployment script
* clean-up script

## Deployment Script
The functionality of this script is to:
* installing Docker and Git if they are not installed.
* cloning the repository into the server.
* using a function to create Docker images and container.
* creating logs to show every stage of the deployment process.
 