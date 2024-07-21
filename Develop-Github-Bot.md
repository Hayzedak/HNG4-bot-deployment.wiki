# Develop a GitHub bot that interacts with Pull requests
When a contributor makes a pull request to a repository, the bot can automatically leave comments, provide updates, and perform tasks like deploying the changes for testing. This makes it easier to review and manage changes to the code.

## Setting Up the GitHub Bot

1. *Clone the Repository*:
   sh
   git clone <repository_url>
   cd <repository_name>
   

2. *Install Dependencies*:
   Ensure you have Docker and Docker Compose installed. Then, run:
   sh
   docker-compose up -d
   

3. *Environment Variables*:
   Create a .env file in the root directory and configure the following environment variables:
   env
   SERVER_USER=<server_user>
   SERVER_IP=<server_ip>
   SERVER_PASSWORD=<server_password>
   

4. *Run the Bot*:
   The bot will start automatically with Docker Compose. It will listen for pull request events.

