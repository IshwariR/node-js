# Introduction 
This project demonstrates the deployment of a Node.js application on an AWS EC2 instance. It involves launching an EC2 instance, configuring security group rules, installing Node.js, npm, and Git, and cloning the project from GitHub. The application dependencies are installed using npm, and PM2 is used to run the Node.js application in the background.

# Architectural Diagram
![](./images/mermaid-diagram%20(1).png)

## Flow explanation:
1. User – Accesses the application.
2. AWS EC2 – Hosts the Node.js application.
3. Security Group – Allows traffic through port 3000.
4. Node.js – Runs the application.
5. PM2 – Manages the application process.
6. Background – Keeps the application running.

# OutPut
![](./images/output-1.png)

# Input
![](./images/output-3.png)

# Background -PM2
![](./images/pm2.png)

# Conclusion
This project provided practical experience in deploying a Node.js application on AWS EC2. I learned how to launch and configure an EC2 instance, connect through SSH, install Node.js and npm, clone a GitHub repository, and install project dependencies. I also learned how to use PM2 to run and manage the application in the background.