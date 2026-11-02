# 🚀 PathPilot — Your Career Journey, Organized.

<p align="center">

**A Smart Internship Tracking & Career Management Platform**

*Track applications. Organize opportunities. Stay ahead of deadlines.*

</p>

---

## 🌟 Overview

**PathPilot** is a cloud-enabled internship management platform designed to simplify the way students discover, organize, and track internship opportunities.

Managing multiple internship applications often involves scattered documents, forgotten deadlines, repetitive data entry, and difficulty tracking application progress.

PathPilot brings these activities together in one centralized platform, helping students manage their career journey more efficiently.

With document-based information extraction and AWS cloud integration, PathPilot aims to reduce manual effort and provide a structured approach to internship management.

## ✨ Key Features

### 📊 1. Centralized Dashboard
- Get an overview of internship applications.
- Monitor application progress and statuses.
- Keep track of important dates and deadlines.
- Access application information from one place.

### 💼 2. Internship Application Management
- Add and manage internship applications.
- Maintain company names, job roles, application dates, and deadlines.
- Organize applications based on their current status.
- Keep internship-related information structured and accessible.

### 📄 3. Smart Job Description Input
- Upload job descriptions in PDF, DOCX, and TXT formats.
- Enter job descriptions manually through the text input option.
- Extract supported information from text content.
- Reduce repetitive manual entry.

*Note: Automatic PDF and DOCX text extraction is currently under development.*

### ☁️ 4. Cloud-Based Document Storage
- Upload documents directly to Amazon S3.
- Use pre-signed URLs for secure, temporary upload access.
- Separate document storage from application data storage.

### 🔐 5. Authentication & Access Management
- Amazon Cognito integration for identity and authentication.
- AWS IAM roles and policies for service-level permissions.

### 📈 6. Cloud Monitoring
- Amazon CloudWatch integration for backend logs and monitoring.
- Monitor Lambda execution activity and troubleshoot errors.

## 🏗️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Styling | Tailwind CSS |
| Build Tool | Vite |
| Backend | Python, AWS Lambda |
| API Management | Amazon API Gateway |
| Database | Amazon DynamoDB |
| File Storage | Amazon S3 |
| Frontend Hosting | AWS Amplify |
| Authentication | Amazon Cognito |
| Access Management | AWS IAM |
| Monitoring | Amazon CloudWatch |
| Version Control | Git, GitHub |

## ☁️ AWS Architecture

PathPilot uses a serverless cloud architecture to connect the frontend with backend services and managed storage.

### Architecture Flow

```text
                 STUDENT
                    |
                    v
             PATHPILOT WEBSITE
                    |
               AWS AMPLIFY
                    |
                    v
             API GATEWAY
                    |
                    v
              AWS LAMBDA
               /       \
              /         \
             v           v
       DYNAMODB          S3
    Application Data   Documents

       COGNITO
    Authentication

         IAM
   Access Permissions

      CLOUDWATCH
    Logs & Monitoring
```

### AWS Service Responsibilities

| AWS Service | Purpose |
|---|---|
| AWS Amplify | Hosting and deployment of the frontend |
| Amazon API Gateway | Managing API endpoints and frontend-backend communication |
| AWS Lambda | Executing serverless backend operations |
| Amazon DynamoDB | Storing structured internship application records |
| Amazon S3 | Storing uploaded job description documents |
| Amazon Cognito | User identity and authentication |
| AWS IAM | Managing roles and permissions between AWS services |
| Amazon CloudWatch | Monitoring backend execution and collecting logs |

## ⚙️ How PathPilot Works

1. The student accesses the PathPilot web application.
2. The student adds an internship application manually or provides a job description.
3. Supported text content is processed to identify relevant application information.
4. The frontend communicates with backend services through Amazon API Gateway.
5. AWS Lambda handles the required backend operations.
6. Application records are stored in Amazon DynamoDB.
7. Uploaded documents are stored in Amazon S3 using pre-signed URLs.
8. CloudWatch collects backend logs to support monitoring and troubleshooting.

## 💻 Local Installation & Setup

### Prerequisites

- Node.js and npm
- Python (for local backend development, if required)
- Git
- An AWS account for cloud integration

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd Pathpilot-PBL
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
VITE_API_BASE_URL=YOUR_API_GATEWAY_URL
```

Replace the placeholder with your configured API Gateway base URL.

### 5. Start the development server

```bash
npm run dev
```

Open the local URL displayed in your terminal.

### 6. Build for production

```bash
npm run build
```

## 🔒 Security Considerations

- Pre-signed S3 URLs provide temporary access for document uploads.
- AWS IAM policies follow a permission-based access approach.
- Cognito can be used to manage user authentication.
- Environment-specific configuration is maintained separately from application source code.

**Important:** Never commit AWS credentials, secret keys, or private environment files to GitHub. API authentication and user-level data authorization should be enforced before production deployment.

## 🚧 Future Enhancements

- Complete automated PDF and DOCX text extraction.
- AI-powered job description analysis.
- Internship skill matching and opportunity recommendations.
- Automated deadline reminders and notifications.
- Enhanced application analytics and progress insights.
- Stronger user-level authorization and data isolation.
- Resume management and interview preparation tools.

## 🎯 Project Objective

PathPilot aims to bridge the gap between internship opportunities and effective application management by combining an intuitive web interface with cloud computing and automation.

The goal is simple: **less time managing applications, more time preparing for opportunities.**

---

## 👩‍💻 Project

**PathPilot — Internship Tracking & Career Management Platform**

Developed as part of an academic project, exploring full-stack development, serverless computing, cloud infrastructure, and automation.

**Built with React, TypeScript, Python & AWS.**

---

<p align="center">

⭐ If you find this project interesting, consider giving the repository a star!

**Your career journey deserves a clear path.**

</p>
