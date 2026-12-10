# Sarahah — Anonymous Messaging Platform

Sarahah is a full-stack anonymous messaging application built with FastAPI, AWS serverless services, Docker, Terraform, Nginx, and Prometheus/Grafana.

Users can create accounts, receive anonymous messages through a public profile link, and view their inbox.

## Features

- User registration and login with JWT authentication
- Anonymous public profiles and message submission
- Asynchronous message processing through Amazon SQS
- AWS Lambda consumer that stores messages in DynamoDB
- Responsive frontend with English and Arabic support
- Docker-based local development
- Infrastructure-as-Code with Terraform
- EC2 deployment using Docker Compose
- HTTPS support with Certbot and Let's Encrypt
- Optional Prometheus, Grafana, Node Exporter, and cAdvisor monitoring
- Local AWS emulation with LocalStack

## Architecture

```text
Browser
   |
   v
Nginx (HTTP/HTTPS)
   |
   v
FastAPI application
   |             \
   v              v
DynamoDB          SQS
                    |
                    v
                  Lambda
                    |
                    v
                 DynamoDB
```

The application uses DynamoDB tables for users and messages. SQS receives submitted anonymous messages, and a Lambda function processes queue records and writes them to the messages table.

## Technology Stack

- **Backend:** Python 3.12, FastAPI, Uvicorn, Boto3, JWT, bcrypt
- **Frontend:** HTML, CSS, JavaScript
- **AWS:** EC2, ECR, DynamoDB, SQS, Lambda, IAM, S3 backend
- **Infrastructure:** Terraform
- **Containers:** Docker and Docker Compose
- **Proxy and TLS:** Nginx and Certbot
- **Monitoring:** Prometheus, Grafana, cAdvisor, Node Exporter
- **Local AWS:** LocalStack

## Project Structure

```text
.
├── application/
│   ├── backend/          # FastAPI application
│   ├── frontend/         # Static web interface
│   ├── lambda/           # SQS message processor
│   └── Dockerfile
├── deploy/
│   ├── docker-compose.prod.yml
│   └── monitoring/prometheus.yml
├── infra/                # Terraform AWS infrastructure
│   └── modules/          # DynamoDB, S3, and SQS modules
├── nginx/                # Nginx HTTP and HTTPS configurations
├── scripts/setup.sh      # EC2 deployment script
├── docker-compose.yml    # Local development stack
└── volume/               # LocalStack persistent data
```

## Prerequisites

- Docker and Docker Compose
- Terraform >= 1.5
- AWS CLI
- An AWS account for production deployment
- Python 3.12 or Docker, for manual backend execution
- A public SSH key for EC2 access
- Optional: a domain name and DNS record for HTTPS

## Local Development

1. Create a `.env` file in the project root:

```env
JWT_SECRET=replace-with-a-strong-development-secret
LOCALSTACK_AUTH_TOKEN=
DEBUG=0
```

2. Start the local stack:

```bash
docker compose up -d --build
```

3. Open:

```text
http://localhost
```

LocalStack is available at:

```text
http://localhost:4566
```

Stop the environment:

```bash
docker compose down
```

## Terraform Infrastructure

The Terraform configuration can provision the DynamoDB tables, SQS queue and dead-letter queue, Lambda processor, ECR repositories, EC2 instance, Elastic IP, security groups, and IAM roles.

From the `infra` directory:

```bash
terraform init
terraform plan
terraform apply
```

For LocalStack, set `use_localstack = true`. For AWS, set it to `false` and provide credentials through your AWS CLI profile or environment variables.

Example deployment variables:

```hcl
use_localstack = false
aws_region     = "ap-southeast-2"
ssh_public_key = "ssh-ed25519 AAAA..."
ssh_cidr       = ["YOUR_PUBLIC_IP/32"]
```

> Never commit AWS credentials, private keys, JWT secrets, Terraform state files, or LocalStack auth tokens.

## EC2 Deployment

The production Compose file runs the FastAPI application and Nginx containers. It also supports optional monitoring and Certbot-managed certificates.

Required deployment environment variables:

| Variable | Description |
|---|---|
| `AWS_REGION` | AWS region |
| `ECR_BASE` | ECR registry base URL |
| `USERS_TABLE` | DynamoDB users table name |
| `MESSAGES_TABLE` | DynamoDB messages table name |
| `QUEUE_NAME` | SQS queue name |
| `JWT_SECRET` | Secret used to sign JWT tokens |
| `DOMAIN_NAME` | Public domain for HTTPS |
| `SSL_EMAIL` | Email used by Certbot |

Optional variables:

| Variable | Description |
|---|---|
| `ENABLE_MONITORING` | Set to `true` to enable the monitoring profile |
| `GRAFANA_ADMIN_PASSWORD` | Grafana administrator password |
| `CERTBOT_FLAGS` | Additional Certbot arguments |

Deploy on an Ubuntu EC2 instance:

```bash
chmod +x scripts/setup.sh
sudo -E scripts/setup.sh
```

The script installs Docker, logs into ECR, prepares Compose and Nginx files, requests SSL certificates, starts containers, and performs a health check.

## API Endpoints

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| `GET` | `/health` | None | Health check |
| `POST` | `/auth/register` | None | Register a user |
| `POST` | `/auth/login` | None | Obtain a JWT token |
| `GET` | `/me` | JWT | Get the current user's profile |
| `GET` | `/messages` | JWT | List received messages |
| `GET` | `/public/{username}` | None | Check a public profile |
| `POST` | `/public/{username}/messages` | None | Submit an anonymous message |

Send JWT authentication as:

```http
Authorization: Bearer <token>
```

## Monitoring

Start the monitoring profile:

```bash
docker compose --profile monitoring up -d
```

The stack exposes:

- Grafana: `http://SERVER_IP:3000`
- Prometheus: `http://SERVER_IP:9090`
- Application health: `http://SERVER_IP/health`

Prometheus collects metrics from Prometheus itself, Node Exporter, and cAdvisor.

## Useful Docker Commands

```bash
# View running containers
docker compose ps

# View application logs
docker compose logs -f fastapi-app nginx

# Rebuild local containers
docker compose up -d --build

# Remove containers and local services
docker compose down
```

## Security Recommendations

- Restrict SSH access to a trusted IP address.
- Replace default and development secrets with strong generated values.
- Do not commit `.env`, private keys, certificates, or Terraform state.
- Review IAM policies and remove unused permissions.
- Enable HTTPS and keep Certbot/Nginx containers updated.
- Change Grafana's password and restrict dashboard access in production.
- Protect public SQS/DynamoDB data and enable encryption where appropriate.


## Contact Me

**Ahmed Talha**

<p align="left">
  <a href="https://www.linkedin.com/in/ahm3dtalha/" title="LinkedIn"><img src="https://img.icons8.com/fluency/48/linkedin.png" alt="LinkedIn" width="48" height="48" style="border-radius:50%"></a>
  <a href="mailto:ahm3dtalha331@gmail.com" title="Email"><img src="https://img.icons8.com/fluency/48/gmail.png" alt="Email" width="48" height="48" style="border-radius:50%"></a>
  <a href="https://facebook.com/ahm3dtalha" title="Facebook"><img src="https://img.icons8.com/fluency/48/facebook-new.png" alt="Facebook" width="48" height="48" style="border-radius:50%"></a>
  <a href="https://instagram.com/ahm3d_talha" title="Instagram"><img src="https://img.icons8.com/fluency/48/instagram-new.png" alt="Instagram" width="48" height="48" style="border-radius:50%"></a>
  <a href="https://x.com/ahm3d_talha" title="X"><img src="https://img.icons8.com/fluency/48/twitterx--v1.png" alt="X" width="48" height="48" style="border-radius:50%"></a>
  <a href="https://www.threads.net/@ahm3d_talha" title="Threads"><img src="https://cdn.simpleicons.org/threads/000000" alt="Threads" width="48" height="48" style="border-radius:50%;background:#fff;padding:10px"></a>
  <a href="https://www.tiktok.com/@ahm3d_talha" title="TikTok"><img src="https://img.icons8.com/fluency/48/tiktok.png" alt="TikTok" width="48" height="48" style="border-radius:50%"></a>
  <a href="https://wa.me/+249112245469" title="WhatsApp"><img src="https://img.icons8.com/fluency/48/whatsapp.png" alt="WhatsApp" width="48" height="48" style="border-radius:50%"></a>
</p>

## Copyright

Copyright © 2026 Ahmed Talha. All rights reserved.

## License

This project is licensed under the [MIT License](LICENSE).
