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
## Step 3: Creating a Probot App

1. Create a new GitHub App on the GitHub website.
2. Set the Webhook URL to your app's URL.
3. Set permissions and subscribe to `pull_request` events.

## Step 4: Configuring Event Handlers

1. Open `index.js` in your app directory.
2. Add handlers for `pull_request.opened`, `pull_request.synchronize` and pull_request.closed events.
3. Add code to handle these events.
