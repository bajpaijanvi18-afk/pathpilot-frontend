
<div align="center">

# PathPilot

### Your Career Journey, Organized.

**Cloud Computing · Serverless Architecture · Full-Stack Development**

A cloud-enabled internship tracking and career management platform designed to simplify application tracking, document organization and career planning.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

</div>

---

## Overview

Managing multiple internship applications often involves scattered documents, repetitive data entry, missed deadlines and difficulty tracking application progress.

PathPilot addresses these challenges through a centralized platform that enables students to organize internship opportunities, monitor application statuses and manage relevant documents.

The application combines an intuitive web interface with AWS serverless services to simplify internship management while exploring cloud computing, managed storage and workflow automation.

## Key Features

| Feature | Description |
|---|---|
| Centralized Dashboard | Overview of internship applications, statuses and important dates |
| Application Management | Add, organize and track internship applications |
| Job Description Input | Upload PDF, DOCX and TXT documents or enter job descriptions manually |
| Information Extraction | Extract supported information from text content |
| Cloud Document Storage | Store uploaded documents using Amazon S3 and pre-signed URLs |
| Authentication | Amazon Cognito integration for user identity |
| Access Management | AWS IAM roles and service-level permissions |
| Cloud Monitoring | Backend execution logs and monitoring through CloudWatch |

**Development Note:** Automated PDF and DOCX text extraction is currently under development.


## Application Screenshots

<table>
  <tr>
    <td colspan="2" align="center">
      <b>Login & Authentication</b><br>
      <img src="Screenshots/login.png" width="80%">
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <b>Dashboard</b><br>
      <img src="Screenshots/dashboard.png" width="100%">
    </td>
    <td align="center" width="50%">
      <b>Application Management</b><br>
      <img src="Screenshots/application-management.png" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <b>Job Description Input</b><br>
      <img src="Screenshots/job-description.png" width="100%">
    </td>
    <td align="center" width="50%">
      <b>Application Tracking</b><br>
      <img src="Screenshots/application-tracking.png" width="100%">
    </td>
  </tr>
</table>

```mermaid
flowchart TD
    A[Student] --> B[React and TypeScript Frontend]
    C[AWS Amplify] -. Hosts .-> B
    B --> D[Amazon API Gateway]
    B -. Authentication .-> E[Amazon Cognito]
    D --> F[AWS Lambda]
    F --> G[Amazon DynamoDB]
    F --> H[Amazon S3]
    F --> I[Amazon CloudWatch]
    B -. Presigned Upload .-> H
    J[AWS IAM] -. Permissions .-> F
```

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript |
| Styling | Tailwind CSS |
| Build Tool | Vite |
| Backend | Python, AWS Lambda |
| API Management | Amazon API Gateway |
| Database | Amazon DynamoDB |
| Document Storage | Amazon S3 |
| Frontend Hosting | AWS Amplify |
| Authentication | Amazon Cognito |
| Access Management | AWS IAM |
| Monitoring | Amazon CloudWatch |
| Version Control | Git, GitHub |

## AWS Service Responsibilities

| AWS Service | Role in PathPilot |
|---|---|
| AWS Amplify | Frontend hosting and deployment |
| Amazon API Gateway | API endpoints and frontend-backend communication |
| AWS Lambda | Execution of serverless backend operations |
| Amazon DynamoDB | Storage of structured internship application records |
| Amazon S3 | Storage of uploaded job description documents |
| Amazon Cognito | User identity and authentication |
| AWS IAM | Management of roles and service-level permissions |
| Amazon CloudWatch | Backend logging, monitoring and troubleshooting |

## Application Workflow

1. The student accesses the PathPilot web application.
2. Internship details are entered manually or provided through a job description.
3. Supported text content is processed to identify relevant application information.
4. The frontend communicates with backend services through Amazon API Gateway.
5. AWS Lambda executes the required backend operations.
6. Application records are stored in Amazon DynamoDB.
7. Uploaded documents are stored in Amazon S3 using pre-signed URLs.
8. CloudWatch collects backend logs for monitoring and troubleshooting.

## Getting Started

### Prerequisites

- Node.js and npm
- Git
- Python, if required for backend development
- AWS account with the necessary cloud services configured

### 1. Clone the Repository

```bash
git clone https://github.com/bajpaijanvi18-afk/PathPilot.git

cd PathPilot
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the frontend project directory.

```env
VITE_API_BASE_URL=YOUR_API_GATEWAY_URL
```

Replace the placeholder with your configured API Gateway base URL.

Configure the required AWS services, authentication settings and permissions before using cloud-dependent functionality.

### 4. Run the Application Locally

```bash
npm run dev
```

Open the local URL displayed in the terminal.

### 5. Build for Production

```bash
npm run build
```

## Cloud Deployment

The frontend is designed for hosting through AWS Amplify, while backend operations are handled through AWS Lambda and Amazon API Gateway.

The application requires the relevant AWS services, environment variables, database configuration and access permissions to be configured correctly.

## Security Considerations

- Pre-signed S3 URLs provide temporary access for document uploads.
- AWS IAM manages permissions between cloud services.
- Amazon Cognito supports user identity management.
- Environment-specific configurations are maintained separately from application source code.
- AWS credentials, secret keys and private environment files must never be committed to version control.

API authentication, user-level authorization and data isolation require further validation before production use.

## Current Limitations

- Automated PDF and DOCX text extraction is not yet complete.
- Cloud-dependent functionality requires correctly configured AWS services.
- User-level authorization and data isolation require further development.
- Advanced recommendation and automated notification features are not currently implemented.

## Future Enhancements

- Automated PDF and DOCX text extraction.
- AI-powered job description analysis.
- Internship skill matching and opportunity recommendations.
- Automated application deadline reminders.
- Enhanced application analytics and progress insights.
- Resume management and interview preparation tools.
- Improved authentication and user-level data security.

## Learning Outcomes

PathPilot provides practical experience in:

- Full-stack web application development.
- AWS serverless architecture and cloud infrastructure.
- API-based frontend and backend communication.
- Cloud database and document storage integration.
- Identity management and service-level permissions.
- Cloud monitoring, debugging and application deployment.

## Project Background

PathPilot was developed as an academic project exploring cloud computing, full-stack development, serverless infrastructure and workflow automation.

The project aims to bridge the gap between internship opportunities and effective application management through a centralized, cloud-enabled platform.

## Connect

[LinkedIn](https://www.linkedin.com/in/janvi-bajpai-6abb73290/) |
[Portfolio](https://bajpaijanvi18-afk.github.io/Janvi_Bajpai-portfolio/) |
[GitHub](https://github.com/bajpaijanvi18-afk)

---

<div align="center">

**Less time managing applications. More time preparing for opportunities.**

Your career journey deserves a clear path.

</div>
