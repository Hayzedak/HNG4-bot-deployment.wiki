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

## Error Handling
The script includes commands to handle errors that may occur during execution.
 