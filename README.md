# AWS Static Website CI/CD Pipeline

## Project Overview
This project demonstrates a complete CI/CD pipeline for deploying a static website using AWS native DevOps services. The pipeline automatically builds and deploys frontend code stored in GitHub to Amazon S3 and serves it globally using CloudFront.

---

##  Services Used
- GitHub (Source Code)
- AWS CodePipeline (CI/CD Orchestration)
- AWS CodeBuild (Build & Package)
- AWS CodeDeploy (Deploy to S3)
- Amazon S3 (Static Website Hosting)
- Amazon CloudFront (CDN)
- AWS WAF (Security)
- AWS ACM (SSL Certificate)

---

##  Architecture

<img width="841" height="501" alt="1_jZjMKsjCdcvTxTLd1srGFQ" src="https://github.com/user-attachments/assets/7786d7c2-b4ef-4fcb-aaf6-6d59b3df141d" />


## CI/CD Workflow
1. Developer pushes code to GitHub
2. CodePipeline is triggered automatically
3. CodeBuild packages the static website
4. CodeDeploy deploys files to S3
5. CloudFront serves content securely to users
---

##  Deployment Type
- Static Website Deployment
- No servers required
- Highly scalable and cost-effective

---

##  How to Use
1. Create an S3 bucket for static hosting
2. Create CodeBuild and CodeDeploy projects
3. Create CodePipeline with GitHub as source
4. Push code to GitHub to trigger pipeline

---

##  Use Case
- Frontend websites (HTML, CSS, JS)
- React / Angular build output
- Company landing pages

---
## I have uploaded all the files required to learn HTML, CSS, JavaScript, and styling in this repository. If anyone wants to build the same project, they can use this repository.
