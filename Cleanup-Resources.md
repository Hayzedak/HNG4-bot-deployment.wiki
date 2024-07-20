# Ensure the bot cleans up containers and resources associated with closed pull requests

When a pull request is closed, ensure that the bot cleans up the associated resources:

1. **Cleanup Script**:
   - Use a cleanup script (`cleanUp.sh`) to stop and remove Docker containers, images, and related resources.
   - Trigger the cleanup script when a pull request is closed:
     ```javascript
     exec(`bash ${deployScriptPath} ${branchName} ${prNumber} ${repo} ${serverUser} ${serverIp} ${serverPassword}`, async (error, stdout, stderr) => {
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

