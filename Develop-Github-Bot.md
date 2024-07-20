# Develop a GitHub bot that interacts with Pull requests
When a contributor makes a pull request to a repository, the bot can automatically leave comments, provide updates, and perform tasks like deploying the changes for testing. This makes it easier to review and manage changes to the code.

## Step 1: Setting up Probot
The folowig commands can be used in setting up a probot
```
Install Probot globally: `npm install -g probot`
```
```
 Create a new Probot app: `probot new my-app`
```
```
Navigate to your app directory: `cd my-app`
```
## 2. Install dependencies: 
```
npm install probot dotenv @octokit/rest express
```
To create a GitHub bot that interacts with pull requests, follow these steps:

### Setup

1. **Create a GitHub App**:
   - Go to your GitHub account settings.
   - Navigate to "Developer settings" and then "GitHub Apps."
   - Create a new GitHub App, providing the necessary permissions (e.g., access to pull requests).
   - Set the Webhook URL to your app's URL.
   -Set permissions and subscribe to `pull_request` events.

2. **Configure Your Probot App**:
   - Use Probot to build a GitHub App. Probot is a framework for building GitHub Apps in Node.js.
   - Initialize your Probot app with a basic structure:
     ```javascript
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
     ```

3. **Configuring Event Handlers**

1. Open `index.js` in your app directory.
2. Add handlers for `pull_request.opened`, `pull_request.synchronize` and pull_request.closed events.
3. Add code to handle these events.

---

