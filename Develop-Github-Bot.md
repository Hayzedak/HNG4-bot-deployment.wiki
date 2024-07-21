# A GitHub bot that interacts with Pull requests
When a contributor makes a pull request to a repository, the bot can automatically leave comments, provide updates, and perform tasks like deploying the changes for testing. This makes it easier to review and manage changes to the code.

## Setting Up the GitHub Bot

1. **Clone the Repository**:
   ```sh
   git clone <repository_url>
   cd <repository_name>
   ```

2. **Install Dependencies**:
   Ensure you have Docker and Docker Compose installed. Then, run:
   ```sh
   docker-compose up -d
   ```

3. **Setting Up Probot**:
   You will need to set up Probot manually using `npx`. Follow these steps to get the necessary environment parameters:

   ### Steps to Get Probot Environment Parameters Manually

   1. **Install Probot**:
      Ensure you have Node.js installed. Then, run:
      ```sh
      npx create-probot-app my-first-app
      cd my-first-app
      ```

   2. **Create a GitHub App**:
      - Go to [GitHub's Developer Settings](https://github.com/settings/apps) and create a new GitHub App.
      - Fill in the required details:
        - **GitHub App name**: Choose a name for your app.
        - **Homepage URL**: You can use `http://localhost`.
        - **Callback URL**: Use `http://localhost:3000/probot`.
        - **Webhook URL**: Use `http://localhost:3000/api/github/webhooks`.
        - **Webhook Secret**: Generate a secret and keep it safe.
      - Set the permissions and events the app needs:
        - **Permissions**: Set appropriate permissions for your bot (e.g., `Read & Write` for pull requests).
        - **Subscribe to events**: Select `Pull request` events.
      - Save the changes and download the private key.

   3. **Configure Environment Variables**:
      Create a `.env` file in the root directory of your Probot app and add the following variables:
      ```env
      APP_ID=<your_app_id>
      PRIVATE_KEY=<your_private_key_path>
      WEBHOOK_SECRET=<your_webhook_secret>
      GITHUB_ID=<your_github_id>
      GITHUB_SECRET=<your_github_secret>
      ```

      Replace `<your_app_id>`, `<your_private_key_path>`, and `<your_webhook_secret>` with the values you obtained from the GitHub App setup.

4. **Create a `.env` File**:
   In the root directory of the cloned repository, create a `.env` file and configure the following environment variables:
   ```env
   SERVER_USER=<server_user>
   SERVER_IP=<server_ip>
   SERVER_PASSWORD=<server_password>
   ```

5. **Run the Bot**:
   The bot will start automatically with Docker Compose. It will listen for pull request events.