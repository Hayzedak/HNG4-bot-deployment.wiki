# Bot utilizing Bash Script to deploy applications
The bot makes use of two different bash script to automate the deployment of applications in docker containers and also to clean up resources when the application. These includes:
* deployment script
* clean-up script

## Deployment Script
The functionality of this script is to:

* Install git if it is not installed.
```
install_git() {
  if ! command -v git &> /dev/null; then
    echo "Git is not installed. Installing Git..."
    sudo apt-get update
    sudo apt-get install -y git
    echo "Git installation completed."
  else
    echo "Git is already installed."
  fi
}

```

* Install Docker if it is not installed.
```
install_docker() {
  if ! command -v docker &> /dev/null; then
    echo "Docker is not installed. Installing Docker..."
    sudo apt-get update
    sudo apt-get install -y apt-transport-https ca-certificates curl software-properties-common
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
    sudo apt-get update
    sudo apt-get install -y docker-ce docker-ce-cli containerd.io
    sudo usermod -aG docker $USER
    echo "Docker installation completed."
  else
    echo "Docker is already installed."
  fi
}
```

* Function to find available ports. This is because different pull request can happen simultaneously and we don't want a conflict to occur.
```
find_available_port() {
     // include code to find available port
}
```
* SSH into the server
```
sshpass -p $SERVER_PASSWORD ssh -o StrictHostKeyChecking=no $SERVER_USER@$SERVER_IP << EOF

      // call the function to install git
     // call the function to install docker
    // include code to clone the repository
    // include code to checkout to the branch which is making the pull request
    // include code to build docker images
    // include code to create docker containers.
    // include code to retrieve available port
    // include code to get the deployment link 
    
EOF
```

## Cleanup Script
The functionality is to cleanup the resources introduced into the server during deployment.
This cleanup involves:
* Stopping the container
```
  if docker ps -q -f name="$CONTAINER_NAME" | grep -q .; then
    if docker stop "$CONTAINER_NAME"; then
      remote_log_status "Stopped Docker container $CONTAINER_NAME"
    else
      remote_log_status "Error: Failed to stop Docker container $CONTAINER_NAME"
      exit 1
    fi
  else
    remote_log_status "Docker container $CONTAINER_NAME is not running"
  fi
```

* Removing the containers
```
if docker rm "$CONTAINER_NAME"; then
    remote_log_status "Removed Docker container $CONTAINER_NAME"
  else
    remote_log_status "Failed to remove Docker container $CONTAINER_NAME"
  fi
```
* Removing the docker images
```
  if docker rmi "$IMAGE_NAME"; then
    remote_log_status "Removed Docker image $IMAGE_NAME"
  else
    remote_log_status "No Docker image named $IMAGE_NAME found to remove"
  fi
```

* Remove all the directories cloned in the server
```
  if rm -rf "$APP_DIR"/; then
    remote_log_status "Removed all contents of $APP_DIR"
  else
    remote_log_status "Error: Failed to remove contents of $APP_DIR"
    exit 1
  fi
  rm "/root/deployment.log"
  remote_log_status "Cleanup for PR #${PR_NUMBER} completed successfully"
  echo "Cleanup for PR #${PR_NUMBER} completed successfully."
```

## Error Handling
The script includes commands to handle errors that may occur during execution.
 