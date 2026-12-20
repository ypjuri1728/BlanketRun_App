# BlanketRun – Deployment

## 1. Overview

BlanketRun is a social-impact platform that connects clothing donors with shelters and NGOs that need essential winter supplies, including blankets and jackets.

This directory contains deployment documentation for the complete application, covering frontend hosting and backend infrastructure.

## 2. Deployment Architecture

BlanketRun uses AWS services for frontend hosting and backend deployment.

| Application Layer | Technology | Purpose |
|---|---|---|
| Frontend | React + Vite | User interface |
| Frontend Hosting | AWS Amplify | Build and host the frontend |
| API Layer | Amazon API Gateway | Expose backend API endpoints |
| Backend | AWS Lambda | Execute serverless functions |
| Database | Amazon DynamoDB | Application data storage |
| Infrastructure | AWS SAM | Define and deploy backend resources |

### Architecture Flow

```text
                 BlanketRun
                     |
              +------+------+
              |             |
           Frontend      Backend
              |             |
         AWS Amplify    API Gateway
                            |
                       AWS Lambda
                            |
                       DynamoDB
```

## 3. Project Structure

```text
BlanketRun_App/
├── frontend/
│   ├── public/
│   ├── src/
│   └── package.json
│
├── backend/
│   ├── src/
│   ├── template.yaml
│   └── package.json
│
├── deployment/
│   └── README.md
│
├── docs/
└── .gitignore
```

### Important Deployment Files

- `frontend/package.json` – Frontend dependencies and build scripts.
- `backend/template.yaml` – AWS SAM infrastructure definition.
- `deployment/README.md` – Deployment documentation.
- `.gitignore` – Excludes generated files and local configuration.

## 4. Prerequisites

Before deployment, ensure the following are available:

- AWS account with appropriate permissions.
- Node.js and npm.
- AWS CLI.
- AWS SAM CLI.
- Configured AWS credentials.
- Access to the GitHub repository.

Verify installations:

```bash
node --version
npm --version
aws --version
sam --version
```

## 5. Frontend Deployment – AWS Amplify

The frontend is built using React and Vite and can be hosted through AWS Amplify.

### Build Configuration

- Application directory: `frontend`
- Build command: `npm run build`
- Build output directory: `dist`

### Deployment Steps

1. Open the AWS Amplify Console.
2. Connect the GitHub repository.
3. Select the required repository and branch.
4. Set the application root directory to `frontend`.
5. Configure the build command as `npm run build`.
6. Set the build output directory to `dist`.
7. Review the configuration and deploy.

After successful deployment, Amplify provides a hosted application URL.

The frontend API configuration should point to the deployed backend API endpoint.

## 6. Backend Deployment – AWS SAM

The backend infrastructure is defined in:

```text
backend/template.yaml
```

Navigate to the backend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Validate the SAM template:

```bash
sam validate
```

Build the backend:

```bash
sam build
```

For the initial deployment:

```bash
sam deploy --guided
```

Configure the required deployment parameters, including the CloudFormation stack name, AWS
