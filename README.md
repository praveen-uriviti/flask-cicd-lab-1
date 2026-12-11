# Flask CI/CD Lab – 1

A Flask-based web application demonstrating **Continuous Integration and Continuous Deployment (CI/CD)** using GitHub Actions, AWS EC2, Docker, and Docker Hub.

## 🚀 Project Overview

This project demonstrates how to automate the testing, building, and deployment of a Python Flask application using GitHub Actions.

The project covers three CI/CD workflows:

1. SSH connectivity testing with AWS EC2.
2. Automated Flask application deployment to AWS EC2.
3. Docker image building and publishing to Docker Hub.

## 🛠️ Technologies Used

- Python
- Flask
- Pytest
- Git & GitHub
- GitHub Actions
- AWS EC2
- Linux
- Docker
- Docker Hub
- Gunicorn

## 📂 Project Structure

```text
flask-cicd-lab-1/
│
├── .github/
│   └── workflows/
│       ├── 1-ssh-connect.yml
│       ├── 2-deploy-ec2.yml
│       └── 3-deploy-docker.yml
│
├── templates/
│   └── index.html
│
├── tests/
│   └── test_app.py
│
├── app.py
├── requirements.txt
├── Dockerfile
├── pytest.ini
└── README.md
```

## ⚙️ Application Features

The Flask application provides the following endpoints:

| Endpoint | Description |
|---|---|
| `/` | Home page |
| `/health` | Application health check |
| `/api/greet?name=Praveen` | Greeting API |
| `/api/add?a=10&b=20` | Addition API |

## 💻 Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/praveen-uriviti/flask-cicd-lab-1.git
```

### 2. Navigate to the project

```bash
cd flask-cicd-lab-1
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Linux:

```bash
source .venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
python app.py
```

Open in your browser:

```text
http://localhost:5000
```

## 🧪 Testing with Pytest

Run the automated test cases:

```bash
pytest -v
```

Or:

```bash
python -m pytest -v
```

The test suite validates the Flask application endpoints and functionality.

## 🔄 CI/CD Pipeline – GitHub Actions

### Lab 1: SSH Connection to AWS EC2

Workflow: `1-ssh-connect.yml`

- Establishes SSH connectivity with the EC2 instance.
- Uses GitHub Secrets to securely access the server.
- Verifies remote server connectivity.

### Lab 2: Flask Application Deployment to AWS EC2

Workflow: `2-deploy-ec2.yml`

Pipeline steps:

1. Checkout source code.
2. Set up Python environment.
3. Install dependencies.
4. Execute Pytest test cases.
5. Connect to AWS EC2 through SSH.
6. Deploy the Flask application.
7. Run the application using Gunicorn.

Application deployment port: `5000`.

### Lab 3: Docker Image Build and Deployment

Workflow: `3-deploy-docker.yml`

Pipeline steps:

1. Checkout source code.
2. Install application dependencies.
3. Execute automated tests.
4. Build the Docker image.
5. Authenticate with Docker Hub.
6. Push the Docker image to Docker Hub.
7. Pull and run the container on the deployment server.

Application access port: `80`.

## 🔐 GitHub Secrets Configuration

Configure the required secrets under:

GitHub Repository → Settings → Secrets and variables → Actions.

| Secret | Description |
|---|---|
| `EC2_HOST` | AWS EC2 public IP or hostname |
| `EC2_USERNAME` | EC2 SSH username |
| `EC2_SSH_KEY` | EC2 private SSH key |
| Docker Hub credentials | Docker Hub authentication used by the workflow |

Never store passwords, private keys, or access tokens directly in source code.

## 🐳 Docker Commands

Build the Docker image:

```bash
docker build -t flask-cicd-lab:latest .
```

Run the container:

```bash
docker run -d -p 80:5000 --name flask-app flask-cicd-lab:latest
```

Check running containers:

```bash
docker ps
```

View container logs:

```bash
docker logs flask-app
```

## ☁️ AWS EC2 Deployment

The application is deployed on an AWS EC2 Linux instance.

Deployment involves:

- SSH-based remote server access.
- Python environment configuration.
- Application dependency installation.
- Gunicorn application server.
- Automated deployment using GitHub Actions.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Building and testing Flask applications.
- Writing automated test cases using Pytest.
- Creating GitHub Actions workflows.
- Configuring SSH connectivity with AWS EC2.
- Automating application deployment.
- Building Docker images.
- Publishing Docker images to Docker Hub.
- Implementing CI/CD automation.

## 👨‍💻 Author

**Praveen Kumar**

GitHub: https://github.com/praveen-uriviti

---

⭐ If you find this project useful, feel free to explore the repository and its CI/CD workflows.
