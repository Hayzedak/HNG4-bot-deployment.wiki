# Automatically comment on pull requests with deployment status

## Step 1: Adding Deployment Code

1. Add deployment code in `index.js`.
2. Use `context.octokit.repos.createDeployment` to create a deployment.

## Step 2: Creating Deployment Status

1. Use `context.octokit.repos.createDeploymentStatus` to create a deployment status.
2. Include links to the deployed environment and logs.

## Step 3: Commenting on Pull Requests

1. Add code to comment on pull requests with deployment status and links to the environment.
2. Use `context.octokit.issues.createComment` to create the comment.
