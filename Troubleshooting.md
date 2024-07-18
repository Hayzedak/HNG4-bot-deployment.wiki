# Possible errors or issues that can be encountered and ways to resolve them.



## Installation and Setup Issues

### Error: `probot: command not found`
- **Cause:** Probot is not installed globally.
- **Solution:** Ensure you have installed Probot globally using `npm install -g probot`.

### Error: `Error: Cannot find module '...'`
- **Cause:** Missing dependencies.
- **Solution:** Run `npm install` in the app directory to install all necessary dependencies.

### Error: `EACCES: permission denied, mkdir '/usr/local/lib/node_modules/probot'`
- **Cause:** Insufficient permissions to install Probot globally.
- **Solution:** Use `sudo npm install -g probot` to install with elevated permissions.

## Configuration Issues

### Error: `Webhook URL is invalid`
- **Cause:** Incorrect or malformed Webhook URL.
- **Solution:** Ensure the Webhook URL is correctly set to your app’s URL in the GitHub App settings.

### Error: `Permission denied` when accessing GitHub API
- **Cause:** Insufficient permissions set for the GitHub App.
- **Solution:** Ensure the GitHub App has the required permissions and access to the repository events.

## Script Execution Issues

### Error: `bash: deploy.sh: No such file or directory`
- **Cause:** The deploy script path is incorrect or the file does not exist.
- **Solution:** Ensure the deploy script exists and the path in the `exec` command is correct.

### Error: `Error executing deploy script: ...`
- **Cause:** The deploy script encountered an error.
- **Solution:** Check the script for syntax errors and ensure it has executable permissions (`chmod +x deploy.sh`).

## Deployment and API Issues

### Error: `404 Not Found` when creating deployment
- **Cause:** Incorrect repository information or missing permissions.
- **Solution:** Verify the repository details and ensure the GitHub App has the required repository access permissions.

### Error: `Error: Bad credentials`
- **Cause:** Invalid GitHub App credentials.
- **Solution:** Ensure the GitHub App's private key and credentials are correctly configured.

### Error: `API rate limit exceeded`
- **Cause:** Hitting GitHub's API rate limits.
- **Solution:** Optimize API calls to avoid excessive requests and consider increasing rate limits by authenticating as a GitHub App.

## Commenting on Pull Requests

### Error: `Cannot read property 'number' of undefined`
- **Cause:** Incorrect context object usage or missing pull request details.
- **Solution:** Ensure the context object is correctly used and contains the necessary pull request information.

### Error: `Error creating comment: ...`
- **Cause:** Issues with the `createComment` API call.
- **Solution:** Check the payload and ensure the API call is correctly formatted and authenticated.

## Cleanup Issues

### Error: `bash: cleanup.sh: No such file or directory`
- **Cause:** The cleanup script path is incorrect or the file does not exist.
- **Solution:** Ensure the cleanup script exists and the path in the `exec` command is correct.

### Error: `Error executing cleanup script: ...`
- **Cause:** The cleanup script encountered an error.
- **Solution:** Check the script for syntax errors and ensure it has executable permissions (`chmod +x cleanup.sh`).

## Troubleshooting Steps

1. **Check Logs:**
   - Review logs in the console and on GitHub to identify the exact error messages.
   - Use `app.log.info` and `console.log` to add additional logging for debugging purposes.

2. **Verify Permissions:**
   - Ensure your GitHub App has the necessary permissions for the actions it needs to perform.
   - Double-check the permissions configuration in the GitHub App settings.

3. **Validate API Calls:**
   - Use Postman or a similar tool to manually test API calls to GitHub to ensure they work as expected.
   - Ensure the payloads sent in API calls are correctly formatted.

4. **Script Debugging:**
   - Run deployment and cleanup scripts manually to ensure they execute correctly.
   - Add debugging output to scripts to help identify issues.

5. **Check Environment Configuration:**
   - Ensure environment variables and configuration settings are correctly set up and accessible to the Probot app.
