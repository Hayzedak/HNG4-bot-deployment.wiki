# Ensure the bot cleans up containers and resources associated with closed pull requests

## Step 1: Adding Cleanup Code

1. Add cleanup code in `index.js`.
2. Create a script `cleanup.sh` for cleaning up resources.

## Step 2: Executing Cleanup Scripts

1. Use `exec` to run the cleanup script when a pull request is closed.
2. Pass necessary parameters to the script.

## Step 3: Commenting on Cleanup

1. Add code to comment on pull requests after cleanup.
2. Use `context.octokit.issues.createComment` to create the comment.
