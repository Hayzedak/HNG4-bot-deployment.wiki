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


