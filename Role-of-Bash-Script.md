# Bot utilizing Bash Script to deploy applications
The bot makes use of two different bash script to automate the deployment of applications in docker containers and also to clean up resources when the application. These includes:
* deployment script
* clean-up script

## Deployment Script
The functionality of this script is to:
* SSH into the server
```
sshpass -p $SERVER_PASSWORD ssh -o StrictHostKeyChecking=no $SERVER_USER@$SERVER_IP << EOF
    // include your code to create docker images and containers here
EOF
```
* Installing Docker and Git if they are not installed.
* Cloning the repository into the server.
* Using a function to create Docker images and container.
* Creating logs to show every stage of the deployment process.
* providing a link to the deployed application.

## Cleanup Script
The functionality is to cleanup the resources introduced into the server during deployment.

## Error Handling
The script includes commands to handle errors that may occur during execution.
 