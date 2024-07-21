# A GitHub bot that interacts with Pull requests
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




To develop a GitHub bot that interacts with pull requests, follow these steps:

### Setup

1. *Create a GitHub App*:
   - Go to your GitHub account settings.
   - Navigate to "Developer settings" and then "GitHub Apps."
   - Create a new GitHub App, providing the necessary permissions (e.g., access to pull requests).

2. *Configure Your Probot App*:
   - Use Probot to build a GitHub App. Probot is a framework for building GitHub Apps in Node.js.
   - Initialize your Probot app with a basic structure:
     javascript
     import { exec } from "child_process";
     import path from "path";

     export default (app) => {
       app.log.info("Yay, the app was loaded!");

       // Handle pull request events
       app.on(["pull_request.opened", "pull_request.synchronize", "pull_request.reopened"], async (context) => {
         // Implement logic here
       });

       // Handle pull request closed event
       app.on(["pull_request.closed"], async (context) => {
         // Implement cleanup logic here
       });
     };
     

