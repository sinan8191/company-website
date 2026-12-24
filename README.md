
# Company Landing Page

A professional, responsive company landing page built using
HTML5 and CSS3, deployed using Docker and Jenkins CI/CD.

## 1. Application Overview

Company Landing Page is a modern corporate website designed
to present business information and services.

### Technologies Used

- HTML5
- CSS3
- Docker
- Nginx
- Jenkins
- GitHub
- Docker Hub

No frontend frameworks, backend, database, or external APIs
are required.

## 2. Project Structure

```text
company-website/
│
├── index.html
├── style.css
├── Dockerfile
├── Jenkinsfile
└── README.md
```

### File Description

| File | Description |
|------|-------------|
| index.html | Main website structure |
| style.css | Website styling and responsive design |
| Dockerfile | Docker image configuration |
| Jenkinsfile | CI/CD pipeline |
| README.md | Project documentation |

## 3. Website Sections

The application contains:

1. Navigation Bar
2. Hero Section
3. About Us
4. Services
5. Why Choose Us
6. Contact
7. Call to Action
8. Footer

## 4. Run Locally

Clone the repository:

```bash
git clone https://github.com/USERNAME/company-website.git

cd company-website
```

Open index.html in a browser.

Alternatively, run a local Docker container.

## 5. Docker Usage

### Build the Docker Image

```bash
docker build -t novatech-website:latest .
```

### Run the Container

```bash
docker run -d \
  --name novatech-website \
  -p 9090:80 \
  novatech-website:latest
```

### Access the Application

```text
http://localhost:9090
```

### Check Running Containers

```bash
docker ps
```

### View Container Logs

```bash
docker logs novatech-website
```

### Stop the Container

```bash
docker stop novatech-website
```

### Remove the Container

```bash
docker rm novatech-website
```

## 6. Docker Hub Configuration

Create a repository on Docker Hub.

Example:

```text
mydockeruser/company-website
```

The Jenkins pipeline builds the Docker image and pushes it
to the configured Docker Hub repository.

Image naming format:

```text
DOCKERHUB_USERNAME/DOCKERHUB_REPOSITORY:latest
```

## 7. Jenkins CI/CD Process

The Jenkinsfile uses Declarative Pipeline with two agents.

### Build Server

Agent label:

```text
build-server
```

Responsibilities:

1. Fetch source code from GitHub.
2. Build the Docker image.
3. Authenticate with Docker Hub using Jenkins Credentials.
4. Push the image to Docker Hub.
5. Clean up the Jenkins workspace.

### Deployment Server

Agent label:

```text
deploy-server
```

Responsibilities:

1. Authenticate with Docker Hub.
2. Pull the latest image.
3. Stop the previous application container.
4. Remove the previous container.
5. Start the new container.
6. Map host port 9090 to container port 80.
7. Verify the application using curl.

The Jenkins controller does not execute Docker build or
application deployment commands.

## 8. Jenkins Credentials

Create a Jenkins credential:

- Kind: Username with password
- Username: Docker Hub username
- Password: Docker Hub access token
- ID: dockerhub-credentials

Never store passwords or access tokens directly in the
Jenkinsfile or GitHub repository.

## 9. Replace Jenkins Placeholders

Update the environment block in Jenkinsfile.

| Placeholder | Replacement |
|-------------|-------------|
| DOCKERHUB_USERNAME | Your Docker Hub username |
| DOCKERHUB_REPOSITORY | Your Docker Hub repository |
| DOCKERHUB_CREDENTIAL_ID | Jenkins credential ID |
| GITHUB_REPOSITORY_URL | GitHub repository clone URL |

Example:

```groovy
environment {
    DOCKERHUB_USERNAME = 'mydockeruser'
    DOCKERHUB_REPOSITORY = 'company-website'
    DOCKERHUB_CREDENTIAL_ID = 'dockerhub-credentials'
    GITHUB_REPOSITORY_URL = 'https://github.com/myuser/company-website.git'
}
```

## 10. Deployment Architecture

```text
GitHub
   |
   v
Jenkins Pipeline
   |
   v
Build Server
   |
   | Build Docker Image
   | Push Image
   v
Docker Hub
   |
   v
Deployment Server
   |
   | Pull Image
   | Stop Old Container
   | Remove Old Container
   | Run New Container
   v
Application
   |
   v
Port 9090
```

## 11. Access the Deployed Website

Open the following URL:

```text
http://DEPLOYMENT-SERVER-IP:9090
```

Replace DEPLOYMENT-SERVER-IP with the actual IP address
of your deployment server.

Ensure that the server firewall allows inbound TCP
connections on port 9090.

## 12. Deployment Verification

Jenkins checks the application using:

```bash
curl -fsS http://localhost:9090/
```

A successful HTTP response indicates that the web server
is responding.

You can also inspect the running container:

```bash
docker ps
```

## 13. Important Notes

- Keep build-server and deploy-server as separate agents.
- Do not build images on the Jenkins controller.
- Do not deploy containers on the build-server.
- Store Docker Hub credentials in Jenkins Credentials.
- Ensure both agents can access Docker Hub.
- Configure port 9090 on the deployment server firewall.
- The contact form uses a mailto link and requires a
  compatible email application. It does not provide
  backend form processing.
- Google Fonts is optional; a local system-font fallback
  is provided.

## 14. Conclusion

This project demonstrates a simple and practical DevOps
workflow using HTML5, CSS3, Docker, Nginx, GitHub, Docker Hub,
and Jenkins Declarative Pipeline.

It separates application development, image building,
and application deployment into clearly defined stages.
