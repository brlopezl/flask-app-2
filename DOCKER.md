# Docker Container Documentation

## Overview
This document provides instructions for building and running the Flask application in a Docker container.

## Application Details
- **Base Image**: public.ecr.aws/amazonlinux/amazonlinux:2023
- **Python Version**: 3.9
- **Framework**: Flask 3.0.0
- **Application Port**: 8080
- **Non-root User**: appuser

## Building the Docker Image

To build the Docker image, run the following command from the repository root:

```bash
docker build -t flask-app .
```

## Running the Container

### Basic Run Command
```bash
docker run -d -p 8080:8080 --name flask-app flask-app
```

### Run with Custom Port
You can override the default port using environment variables:

```bash
docker run -d -p 9000:9000 \
  -e FLASK_PORT=9000 \
  --name flask-app \
  flask-app
```

### Run with Custom Host and Port
```bash
docker run -d -p 8080:8080 \
  -e FLASK_HOST=0.0.0.0 \
  -e FLASK_PORT=8080 \
  --name flask-app \
  flask-app
```

## Environment Variables

The following environment variables can be configured:

| Variable | Description | Default Value | Required |
|----------|-------------|---------------|----------|
| `FLASK_HOST` | Host address for Flask to bind to | `0.0.0.0` | No |
| `FLASK_PORT` | Port number for Flask to listen on | `8080` | No |

## Testing the Application

Once the container is running, you can test the application:

### Health Check Endpoint
```bash
curl http://localhost:8080/health
```

Expected response:
```json
{"status": "healthy"}
```

### Main Endpoint
```bash
curl http://localhost:8080/
```

Expected response:
```
Hello, World!
```

## Container Management

### View Container Logs
```bash
docker logs flask-app
```

### Stop the Container
```bash
docker stop flask-app
```

### Remove the Container
```bash
docker rm flask-app
```

### Remove the Image
```bash
docker rmi flask-app
```

## Production Considerations

### WSGI Server
The current Dockerfile uses Flask's built-in development server. For production deployments, consider using a production-grade WSGI server such as:

- **Gunicorn** (recommended for most use cases)
- **uWSGI**
- **Waitress**

Example Dockerfile modification for Gunicorn:
```dockerfile
# Add to requirements.txt
gunicorn==21.2.0

# Change CMD in Dockerfile to:
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "4", "app:app"]
```

## Security Considerations

- The application runs as a non-root user (`appuser`) for enhanced security
- No secrets or credentials are hardcoded in the application
- Environment variables should be managed securely in production environments

### Secret Management Recommendations

For production deployments on AWS:

- **Amazon ECS**: Use [AWS Secrets Manager integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html) to inject secrets as environment variables
- **Amazon EKS**: Use [AWS Secrets Manager](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html) or KMS encryption for secret management

## Deployment on AWS

### Amazon ECS
This container is ready for deployment on Amazon ECS. The application:
- Exposes port 8080
- Logs to stdout/stderr (compatible with CloudWatch Logs)
- Runs as a non-root user
- Is stateless with no persistent storage requirements

### Amazon EKS
This container can be deployed on Amazon EKS using standard Kubernetes manifests.

## Troubleshooting

### Container Won't Start
Check the logs:
```bash
docker logs flask-app
```

### Port Already in Use
If port 8080 is already in use, map to a different host port:
```bash
docker run -d -p 8081:8080 --name flask-app flask-app
```

### Permission Issues
The application runs as `appuser` (non-root). Ensure any mounted volumes have appropriate permissions.

## Additional Information

- **Application Type**: Stateless web application
- **External Dependencies**: None
- **Database Requirements**: None
- **Persistent Storage**: Not required
