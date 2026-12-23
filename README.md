🚀 nextOps: Frontend Deployment on Azure VM with Azure DevOps CI/CD

I built an Azure DevOps YAML pipeline to build and deploy nextOps, a frontend application, to an Azure Linux VM served by Nginx.

Infrastructure:
🔹 Resource Group
🔹 Virtual Network and Subnet
🔹 Network Security Group (SSH 22, HTTP 80)
🔹 Azure Linux VM with a Public IP
🔹 Nginx web server

Pipeline flow:
1️⃣ Checks out the source code
2️⃣ Installs Node.js 22 and npm dependencies
3️⃣ Builds the application
4️⃣ Publishes and downloads the build artifact
5️⃣ Sets web directory permissions and copies the files over SSH
6️⃣ Tests the Nginx configuration and reloads Nginx

Tech stack: Microsoft Azure | Azure DevOps YAML | Linux | Nginx | Node.js | SSH

#Azure #AzureDevOps #DevOps #CICD #Linux #Nginx #CloudComputing
<img width="970" height="767" alt="Screenshot 2026-12-23 224701" src="https://github.com/user-attachments/assets/718a79dc-9b7c-4339-a751-a165b1284920" />
<img width="1916" height="1072" alt="Screenshot 2026-12-23 220213" src="https://github.com/user-attachments/assets/e4720cbb-6238-47f1-92a2-472a7abfab9d" />
