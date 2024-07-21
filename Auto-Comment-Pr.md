# Automatically comment on pull requests with deployment status


1. **Deploy Script Integration**:
   - Use a deployment script (`deploy.sh`) to handle the deployment process. This script should be triggered by the GitHub bot.
   - Capture deployment status (success or failure) and comment on the pull request:
     ```javascript
     exec(`bash ${deployScriptPath} ${repoUrl} ${prNumber} ${serverUser} ${serverIp} ${serverPassword} ${branchName}`, async (error, stdout, stderr) => {
       let body;
       if (error) {
         body = retriveComment('Failed');
       } else {
         body = retriveComment('Deployed');
       }

       if (body) {
         const issueComment = context.issue({ body });
         await context.octokit.issues.createComment(issueComment);
       }
     });
     ```

2. **Create a Comment Function**:
   - Define a function to format the comment based on deployment status:
     ```javascript
     const retriveComment = (status) => {
       return status === "Deployed"
         ? `<table>...</table>`
         : `<table>...</table>`;
     };
     ```

---

### Deployment Script (deploy.sh)

The deployment script handles cloning the repository, checking out the specified branch, building the Docker image, and starting the container.

bash
#!/bin/bash

# Variables
REPO_URL=$1
PR_NUMBER=$2
SERVER_USER=$3
SERVER_IP=$4
SERVER_PASSWORD=$5
BRANCH_NAME=$6
LOG_FILE="/root/cleanup.log"
CONTAINER_NAME="pr_${PR_NUMBER}"
IMAGE_NAME="myapp_pr_${PR_NUMBER}"
APP_DIR="/root/app_${PR_NUMBER}"

# Install Git, Docker, and Netstat
install_git() {
  if ! command -v git &> /dev/null; then
    sudo apt-get update
    sudo apt-get install -y git
  fi
}

install_docker() {
  if ! command -v docker &> /dev/null; then
    sudo apt-get update
    sudo apt-get install -y apt-transport-https ca-certificates curl software-properties-common
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
    sudo apt-get update
    sudo apt-get install -y docker-ce docker-ce-cli containerd.io
    sudo usermod -aG docker $USER
  fi
}

install_netstat() {
  if ! command -v netstat &> /dev/null; then
    sudo apt-get update
    sudo apt-get install -y net-tools
  fi
}

find_available_port() {
  local PORT=8000
  while netstat -tuln | grep -q ":$PORT "; do
    ((PORT++))
  done
  echo $PORT
}

# SSH into the remote server and run deployment commands using sshpass
sshpass -p $SERVER_PASSWORD ssh -o StrictHostKeyChecking=no $SERVER_USER@$SERVER_IP << EOF
  $(declare -f install_git)
  $(declare -f install_docker)
  $(declare -f install_netstat)
  $(declare -f find_available_port)
  
  install_git
  install_docker
  install_netstat

  PORT=$(find_available_port)
  
  # Clone or fetch the repository
  if [ ! -d "$APP_DIR" ]; then
    sudo mkdir -p $APP_DIR
    git clone $REPO_URL $APP_DIR
    cd $APP_DIR
    git fetch --all
  else
    cd $APP_DIR
    git fetch --all
  fi

  git checkout $BRANCH_NAME
  git pull origin $BRANCH_NAME

  docker build -t $IMAGE_NAME .
  docker stop $CONTAINER_NAME 2>/dev/null
  docker rm $CONTAINER_NAME 2>/dev/null
  docker run -d -p \$PORT:5000 --name $CONTAINER_NAME $IMAGE_NAME

  echo "Deployment completed successfully"
  echo "Preview URL: http://$SERVER_IP:\$PORT"
EOF
