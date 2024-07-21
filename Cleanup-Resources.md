# Objective

When a pull request is closed, the bot will trigger the cleanup script to:
1. Stop and remove Docker containers.
2. Remove Docker images.
3. Clean up application directories.
4. Comment on the pull request with the cleanup status.

When a pull request is closed, ensure that the bot cleans up the associated resources:

1. **Cleanup Script**:
   - Use a cleanup script (`cleanUp.sh`) to stop and remove Docker containers, images, and related resources.
   - Trigger the cleanup script when a pull request is closed:
     ```javascript
     exec(`bash ${deployScriptPath} ${branchName} ${prNumber} ${repo} ${serverUser} ${serverIp} ${serverPassword} ${PORT}`, async (error, stdout, stderr) => {
       let body;
       if (error) {
         body = retriveComment('Failed');
       } else {
         body = retriveComment('Cleaned Up');
       }

       if (body) {
         const issueComment = context.issue({ body });
         await context.octokit.issues.createComment(issueComment);
       }
     });
     ```

---

