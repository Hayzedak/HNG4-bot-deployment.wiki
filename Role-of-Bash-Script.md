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
* Install git if it is not installed.
```
# Function to install Git if not already installed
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

* Cloning the repository into the server.
* Using a function to create Docker images and container.
* Creating logs to show every stage of the deployment process.
* providing a link to the deployed application.

## Cleanup Script
The functionality is to cleanup the resources introduced into the server during deployment.

## Error Handling
The script includes commands to handle errors that may occur during execution.
 