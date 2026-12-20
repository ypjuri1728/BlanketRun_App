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

Configure the required deployment parameters, including the CloudFormation stack name, AWS region, and IAM permissions.

For subsequent deployments:

```bash
sam build
sam deploy
```

After deployment, retrieve the API endpoint and resource outputs from the CloudFormation stack.

## 7. Post-Deployment Verification

After deploying the application:

- Verify the frontend using its Amplify URL.
- Confirm successful CloudFormation stack deployment.
- Check API Gateway endpoints.
- Verify the expected Lambda functions.
- Check DynamoDB resources.
- Test frontend-to-backend API communication.
- Review CloudWatch logs if errors occur.

## 8. Security and Configuration

- Never commit AWS access keys, secret keys, passwords, or tokens.
- Keep sensitive environment variables out of version control.
- Review IAM permissions before deployment.
- Verify the AWS region and target CloudFormation stack.
- Configure CORS for the deployed frontend domain.
- Keep deployment-specific configuration secure.

## 9. Useful Resources

- [AWS Amplify Documentation](https://docs.aws.amazon.com/amplify/)
- [AWS SAM Documentation](https://docs.aws.amazon.com/serverless-application-model/)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/)
- [Amazon API Gateway Documentation](https://docs.aws.amazon.com/apigateway/)
- [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/dynamodb/)

## 10. Project Information

**Project:** BlanketRun

**Category:** Social Impact / Community Support

**Purpose:** Connecting blanket and jacket donors with shelters and NGOs.

**Event:** AWS Winter Hacks

**Repository:** [ypjuri1728/BlanketRun_App](https://github.com/ypjuri1728/BlanketRun_App)

---

**BlanketRun – Connecting generosity with communities in need.**
