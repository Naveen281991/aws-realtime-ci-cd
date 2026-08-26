# AWS Enterprise Real-Time CI/CD Platform

## Overview

This project implements an automated CI/CD platform on AWS for deploying a Node.js application from source control to an EC2 production environment.

The platform is designed to demonstrate real-world DevOps practices including automated testing, continuous integration, artifact management, deployment automation, infrastructure as code, IAM security, and application health validation.

## Architecture

GitHub
  ↓
AWS CodePipeline
  ↓
AWS CodeBuild
  ↓
Automated Tests
  ↓
Amazon S3
  ↓
AWS CodeDeploy
  ↓
Amazon EC2
  ↓
Node.js Application

## Technologies

- Git
- GitHub
- Node.js
- Express
- Jest
- AWS CodePipeline
- AWS CodeBuild
- AWS CodeDeploy
- Amazon EC2
- Amazon S3
- AWS IAM
- Amazon CloudWatch
- Terraform

## CI Workflow

1. Developer pushes code to GitHub.
2. CodePipeline detects the source revision.
3. CodeBuild installs dependencies.
4. Automated tests are executed.
5. Application artifacts are generated.
6. Successful builds continue to deployment.

## CD Workflow

1. CodePipeline passes the successful artifact to CodeDeploy.
2. CodeDeploy deploys the artifact to EC2.
3. Deployment lifecycle scripts start the application.
4. A health endpoint validates the deployment.
5. The deployment succeeds only when application validation passes.

## Application

The application provides:

- `/`
- `/health`

The `/health` endpoint is used for deployment validation.

## Project Status

Initial application and CI/CD configuration completed.

Infrastructure deployment is being developed using Terraform.



LAYERS: 

1. AWS account/region verification
2. Terraform provider
3. VPC/network
4. Security group
5. IAM roles
6. S3 artifact bucket
7. EC2
8. CodeDeploy
9. CodeBuild
10. CodePipeline
11. GitHub connection
12. First automatic deployment


EC2 Security Group:

| Traffic  | Port | Source                  | Purpose                   |
| -------- | ---: | ----------------------- | ------------------------- |
| SSH      |   22 | **Your public IP only** | Administration            |
| HTTP     |   80 | `0.0.0.0/0`             | Application access        |
| HTTPS    |  443 | `0.0.0.0/0`             | Future TLS                |
| Outbound |  All | `0.0.0.0/0`             | Updates/package downloads |


+--------------+-------------------------------+
|  Name        |  aws-cicd-application-server  |
|  Application |  AWS-Enterprise-CICD-App      |
|  Role        |  application                  |
|  Project     |  AWS-Enterprise-CICD          |
|  Environment |  production                   |
|  ManagedBy   |  Terraform                    |


{                                                                                                                                           
    "deploymentGroupInfo": {
        "applicationName": "AWS-Enterprise-CICD-App",
        "deploymentGroupId": "3c5ebc3c-9c67-49e3-8137-68388350c412",
        "deploymentGroupName": "AWS-Enterprise-CICD-DeploymentGroup",
        "deploymentConfigName": "CodeDeployDefault.AllAtOnce",
        "ec2TagFilters": [
            {
                "Key": "Project",
                "Value": "AWS-Enterprise-CICD",
                "Type": "KEY_AND_VALUE"


                Understand appspec.yml

This is the deployment lifecycle:

CodeDeploy
    │
    ▼
ApplicationStop
    │
    ▼
BeforeInstall
    │
    ▼
Copy application files
    │
    ▼
AfterInstall
    │
    ▼
ApplicationStart
    │
    ▼
ValidateService


AUTOMATE: 

              Developer
                  │
                  ▼
               GitHub
                  │
             CodePipeline
                  │
                  ▼
              CodeBuild
                  │
          ┌───────┴────────┐
          │                │
       npm test        Docker build
          │                │
          └───────┬────────┘
                  ▼
                 ECR
                  │
                  ▼
             ECS Fargate
                  │
                  ▼
                 ALB
                  │
                  ▼
             Live App 🚀



             1. Change application code
        ↓
2. Commit to main
        ↓
3. git push
        ↓
4. CodePipeline automatically starts
        ↓
5. CodeBuild runs tests
        ↓
6. Docker image built
        ↓
7. Image pushed to ECR
        ↓
8. ECS service deploys new image
        ↓
9. ALB serves new version




Prepare: 


What I recommend we do next

Don't add more AWS services yet. The next phase should be professionalization:

Clean Terraform structure
networking
IAM
ECR
ECS
ALB
CodeBuild
CodePipeline
Add production-quality safeguards
ECS deployment rollback strategy
CloudWatch alarms
ECS health checks
ECR lifecycle management
Terraform outputs
least-privilege IAM review
Create a professional README
architecture diagram
project objectives
AWS services
Terraform structure
CI/CD workflow
deployment screenshots
troubleshooting lessons
Prepare your resume
4–5 strong AWS/DevOps bullets
project description
technologies
measurable achievements
Prepare interview questions based specifically on this project
Why ECS Fargate?
Why ALB?
How does CodePipeline trigger?
How does CodeBuild authenticate to ECR?
How does imagedefinitions.json work?
Why privileged_mode = true?
How does Terraform manage the infrastructure?
How did you troubleshoot the S3 AccessDenied error?
How would you implement rollback?



Final Architecture: 

                         ┌─────────────────────┐
                         │       GitHub        │
                         │       main          │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │    CodePipeline     │
                         │                     │
                         │ Source → Build →    │
                         │        Deploy       │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │     CodeBuild       │
                         │                     │
                         │ npm ci              │
                         │ Jest tests          │
                         │ Docker build        │
                         │ ECR authentication  │
                         │ Docker push         |
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │     Amazon ECR      │
                         │ aws-enterprise-     │
                         │ cicd-app            │
                         └──────────┬──────────┘
                                    │
                                    ▼
                  ┌─────────────────────────────────┐
                  │          ECS Fargate            │
                  │                                 │
                  │   aws-enterprise-cicd-cluster   │
                  │              │                  │
                  │        Application Task         │
                  │           :3000                 │
                  └────────────────┬────────────────┘
                                   │
                                   ▼
                         ┌─────────────────────┐
                         │ Application Load    │
                         │ Balancer            │
                         │ :80                 │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         Node.js / Express
                         /health → HTTP 200

---

## Password Recovery & Email Setup

The local development environment uses Mailpit to capture password-recovery emails without sending real email.

### Services

| Service | Address | Purpose |
| --- | --- | --- |
| Frontend | `http://localhost:5173` | Web application |
| FastAPI | `http://127.0.0.1:8000` | Backend API |
| Mailpit UI | `http://localhost:8025` | View development emails |
| Mailpit SMTP | `localhost:1025` | Local SMTP server |
| PostgreSQL | `localhost:5432` | Application database |

### Start the services

```powershell
docker compose up -d
```

Start the backend from the `backend` directory:

```powershell
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Start the frontend from the `frontend` directory:

```powershell
bun run dev
```

### SMTP configuration

The backend `.env` should use Mailpit for local development:

```env
EMAILS_ENABLED=true
EMAILS_FROM_EMAIL=test@example.com
EMAILS_FROM_NAME=AWS Realtime CI/CD

SMTP_HOST=localhost
SMTP_PORT=1025
SMTP_TLS=false
SMTP_SSL=false
```

**Important:** Mailpit's development SMTP port `1025` is plain SMTP. Do not enable STARTTLS or SSL for this local configuration.

### Password recovery flow

The frontend calls:

```text
POST /api/v1/password-recovery/{email}
```

Example:

```powershell
Invoke-RestMethod `
  -Method Post `
  -Uri "http://127.0.0.1:8000/api/v1/password-recovery/admin@example.com"
```

The backend:

1. Looks up the user by email.
2. Generates a JWT password-reset token.
3. Generates the recovery email.
4. Builds a frontend reset URL.
5. Sends the email through Mailpit SMTP.

The reset link has this form:

```text
http://localhost:5173/reset-password?token=<token>
```

### Password reset flow

The recovery email opens the frontend reset page.

The frontend submits the new password to:

```text
POST /api/v1/reset-password/
```

The backend:

1. Verifies the password-reset token.
2. Extracts the user's email.
3. Finds the user.
4. Updates the password.
5. Returns `Password updated successfully`.

The user can then log in using the new password.

### Important backend files

```text
backend/app/utils.py
backend/app/api/routes/login.py
backend/app/email-templates/reset_password.html
```

Important functions in `backend/app/utils.py`:

```text
generate_password_reset_token()
generate_reset_password_email()
send_email()
verify_password_reset_token()
```

### Check emails in Mailpit

Open the Mailpit UI:

```text
http://localhost:8025
```

Or query its API:

```powershell
Invoke-RestMethod "http://localhost:8025/api/v1/messages"
```

A successful recovery email should have a subject similar to:

```text
AWS Realtime CI/CD - Password recovery for user admin@example.com
```

### SMTP troubleshooting

Check that Mailpit's SMTP port is reachable:

```powershell
Test-NetConnection 127.0.0.1 -Port 1025
```

Expected:

```text
TcpTestSucceeded : True
```

If password recovery fails, check:

1. Docker and Mailpit are running.
2. `EMAILS_ENABLED=true`.
3. `SMTP_HOST=localhost`.
4. `SMTP_PORT=1025`.
5. `SMTP_TLS=false`.
6. `SMTP_SSL=false`.
7. The user exists in PostgreSQL.
8. FastAPI is running the current backend code.
9. The FastAPI terminal for SMTP exceptions.
10. Mailpit at `http://localhost:8025`.

### Development lesson

For local Mailpit development, the working configuration is:

```env
SMTP_HOST=localhost
SMTP_PORT=1025
SMTP_TLS=false
SMTP_SSL=false
```

Enabling STARTTLS against Mailpit's plain SMTP port causes:

```text
SMTPNotSupportedError: STARTTLS extension not supported by server.
```

For production, replace these local Mailpit settings with the SMTP provider's documented host, port, authentication, and TLS/SSL configuration.

