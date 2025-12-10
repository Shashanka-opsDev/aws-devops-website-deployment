🚀 AWS DevOps Website Deployment

A simple DevOps project where I deployed a static website on an AWS EC2 instance using Apache Web Server.
This project demonstrates skills in Linux administration, cloud infrastructure setup, Git, SSH, and hosting a web application on AWS.


🏗️ Project Overview :

This project showcases the process of deploying a website onto a public cloud server using AWS EC2.
The workflow includes:

Setting up an EC2 instance

Managing SSH keys securely

Connecting via SSH

Installing and configuring Apache Web Server

Cloning a GitHub repository inside the server

Deploying website files to /var/www/html

Hosting and accessing the website using the EC2 public IP


🧰 Technologies Used :

Technology	                Purpose
1)AWS EC2	           -      Virtual server to host the website
2)SSH	               -     Secure remote connection
3)Git	               -      Version control & code deployment
4)Apache2	           -      Web server used to host the website
5)Linux(Ubuntu)	     -     OS used in EC2 instance

📌 Deployment Steps :

1️⃣ Launched an AWS EC2 Instance

Created an EC2 instance (Ubuntu)

Downloaded the key pair (PEM file)

Updated permissions for security:

chmod 400 mykey.pem

2️⃣ Connected to EC2 Using SSH
ssh -i "mykey.pem" ubuntu@<your-ec2-public-ip>


Switched to root user:

sudo su -

3️⃣ Cloned the Project Repository
git clone https://github.com/Shashanka-opsDev/aws-devops-website-deployment.git
cd aws-devops-website-deployment

4️⃣ Installed Apache Web Server
sudo apt update
sudo apt install apache2 -y

5️⃣ Deployed Website Files

Copied the website content into Apache’s default hosting directory:

cp -r * /var/www/html/

6️⃣ Started and Enabled Apache Service
sudo systemctl start apache2
sudo systemctl enable apache2

7️⃣ Accessed the Website

Open in browser:

http://<your-ec2-public-ip>


If everything is setup correctly → 🎉 Your website is LIVE!

📸 Project Output :

✔️ Successfully hosted the website on AWS EC2 using Apache
✔️ Accessible publicly using EC2 Public IP
✔️ Demonstrates Cloud + DevOps fundamentals

📂 Project Structure : 
aws-devops-website-deployment/
│── index.html
│── images/
│── styles/
│── scripts/
│── README.md


(Structure may vary depending on your website files)

🎯 What I Learned

How to create and configure AWS EC2 instances

Secure SSH authentication using key pairs

Installing and managing Apache web server

Deploying website content on Linux servers

Basic DevOps workflow with Git + Cloud + Web Hosting

📌 Future Enhancements

Add CI/CD pipeline using GitHub Actions / Jenkins

Host on AWS S3 + CloudFront

Use Terraform for infrastructure automation

Deploy website using Docker container

Add monitoring using Prometheus + Grafana

🙌 Author

Shashanka K U
DevOps | AWS | Cloud Enthusiast

