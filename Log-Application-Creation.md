# Log Monitoring
We created a special application for managing and retrieving logs in order to expedite our processes and enhance accessibility. We can monitor and evaluate deployment events with a centralized, user-friendly interface thanks to this application, which is made to pull logs from our cleanup.log and deployment.log files.

## Reason for creating log application 
The main reason for developing this app was to do away with the necessity of physically accessing the server in order to examine log files.
Our goal was to increase productivity and facilitate team members' ability to keep an eye on the deployment process by centralizing log access.

## Logging Script

Maintain a log of deployment activities:

1. **Log File Path**:
   - Define the log file path and use the `log_status()` function to write logs:
     ```bash
     LOG_FILE="/root/logs/development.log"

     log_status() {
       echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" >> $LOG_FILE
     }
     ```

2. **Deployment Logging**:
   - Log important events such as repository cloning, Docker image build, and container startup.

---

