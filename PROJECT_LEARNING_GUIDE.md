# Supply Chain Sentinel - Complete Learning Guide

## 📚 Table of Contents
1. [Project Overview](#phase-0-project-overview)
2. [Phase 1: Application Layer (FastAPI)](#phase-1-application-layer-fastapi)
3. [Phase 2: Containerization (Docker)](#phase-2-containerization-docker)
4. [Phase 3: Infrastructure (AWS + Pulumi)](#phase-3-infrastructure-aws--pulumi)
5. [Phase 4: CI/CD Pipeline (GitHub Actions)](#phase-4-cicd-pipeline-github-actions)
6. [Phase 5: How Everything Works Together](#phase-5-how-everything-works-together)
7. [Common Issues & Solutions](#common-issues--solutions)

---

## Phase 0: Project Overview

### **What Does This Project Do?**

**Supply Chain Sentinel** is a FastAPI application that:
- Tracks supply chain entities (suppliers, products)
- Analyzes risks in the supply chain
- Uses Neo4j graph database to map relationships
- Uses AI agents (CrewAI) to analyze news and risks
- Provides REST API endpoints for data access

### **Technology Stack**

```
┌─────────────────────────────────────────┐
│         User/Client                     │
└──────────────┬──────────────────────────┘
               │ HTTP Request
               ▼
┌─────────────────────────────────────────┐
│    Load Balancer (AWS ALB)              │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│    Docker Container (ECS Fargate)       │
│    ┌─────────────────────────────────┐  │
│    │   FastAPI Application           │  │
│    │   - REST API Endpoints          │  │
│    │   - Business Logic              │  │
│    │   - AI Agents (CrewAI)          │  │
│    └──────────┬──────────────────────┘  │
└───────────────┼─────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│    Neo4j Database (Cloud)               │
│    - Graph data storage                 │
│    - Relationship mapping               │
└─────────────────────────────────────────┘
```

---

## Phase 1: Application Layer (FastAPI)

### **1.1 What is FastAPI?**

FastAPI is a modern Python web framework for building APIs.

**Key Features:**
- Fast (high performance)
- Easy to use
- Automatic API documentation
- Type checking with Pydantic

### **1.2 Project Structure**

```
Backend/app/
├── main.py              # Main application entry point
├── core/
│   └── graph_builder.py # Neo4j database connection
├── agents/
│   └── adk_news_agent.py # AI agent for news analysis
└── api/
    └── risk_analysis.py  # Risk analysis endpoints
```

### **1.3 Main Application (main.py)**

```python
from fastapi import FastAPI

app = FastAPI(title="SupplyChain Sentinel API")

@app.get("/")
def health_check():
    return {"status": "running"}
```

**What happens:**
1. Import FastAPI
2. Create app instance
3. Define routes with decorators (`@app.get()`)
4. Return JSON responses

### **1.4 Key Endpoints**

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/` | GET | Health check |
| `/health` | GET | Detailed health status |
| `/entities` | POST | Create supply chain entity |
| `/resolve/{entity_type}` | POST | Resolve entity relationships |
| `/impact/supplier/{name}` | GET | Get supplier impact analysis |
| `/analyze/supplier/{name}` | POST | Analyze supplier with AI |

### **1.5 Database Integration (Neo4j)**

```python
from neo4j import GraphDatabase

class GraphManager:
    def __init__(self):
        self.driver = GraphDatabase.driver(
            uri=os.getenv("NEO4J_URI"),
            auth=(os.getenv("NEO4J_USER"), 
                  os.getenv("NEO4J_PASSWORD"))
        )
```

**Neo4j** is a graph database that stores:
- **Nodes**: Entities (suppliers, products)
- **Relationships**: Connections between entities
- **Properties**: Data about nodes/relationships

### **1.6 AI Agents (CrewAI)**

CrewAI allows you to create AI agents that work together:

```python
from crewai import Agent, Task, Crew

# Create an agent
analyst = Agent(
    role="Supply Chain Analyst",
    goal="Analyze supplier risks",
    backstory="Expert in supply chain management"
)

# Create a task
task = Task(
    description="Analyze recent news about {supplier}",
    agent=analyst
)

# Run the crew
crew = Crew(agents=[analyst], tasks=[task])
result = crew.kickoff()
```

---

## Phase 2: Containerization (Docker)

### **2.1 What is Docker?**

Docker packages your application and all its dependencies into a **container** that runs anywhere.

**Analogy:** Like a shipping container that holds everything your app needs.

### **2.2 Dockerfile Explained**

```dockerfile
# Base image - Python 3.11
FROM python:3.11-slim

# Set working directory
WORKDIR /app

# Install dependencies
RUN pip install fastapi uvicorn

# Copy application code
COPY app/ ./app/

# Expose port
EXPOSE 8000

# Run the application
CMD ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Line by line:**
1. `FROM` - Start with Python 3.11 base image
2. `WORKDIR` - Set `/app` as working directory
3. `RUN` - Execute commands (install packages)
4. `COPY` - Copy files from host to container
5. `EXPOSE` - Document which port the app uses
6. `CMD` - Command to run when container starts

### **2.3 Single-Stage vs Multi-Stage**

**Single-Stage (Simple):**
```dockerfile
FROM python:3.11
RUN pip install fastapi
COPY . .
CMD ["python", "app.py"]
```
- ✅ Simple
- ❌ Large image size (includes build tools)

**Multi-Stage (Optimized):**
```dockerfile
# Stage 1: Build
FROM python:3.11 AS builder
RUN pip install --user fastapi

# Stage 2: Runtime
FROM python:3.11-slim
COPY --from=builder /root/.local /root/.local
COPY . .
CMD ["python", "app.py"]
```
- ✅ Smaller image size
- ✅ More secure (no build tools in final image)
- ❌ More complex

### **2.4 Docker Commands**

```bash
# Build image
docker build -t supplychain-api .

# Run container
docker run -p 8000:8000 supplychain-api

# List running containers
docker ps

# View logs
docker logs <container-id>

# Stop container
docker stop <container-id>

# Remove container
docker rm <container-id>
```

### **2.5 Docker Compose**

Docker Compose runs multiple containers together:

```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      NEO4J_URI: neo4j://database:7687
    depends_on:
      - database
  
  database:
    image: neo4j:latest
    ports:
      - "7687:7687"
```

**Run with:**
```bash
docker-compose up
```

---

## Phase 3: Infrastructure (AWS + Pulumi)

### **3.1 AWS Services Used**

| Service | Purpose |
|---------|---------|
| **ECR** | Docker image registry (stores your images) |
| **ECS** | Container orchestration (runs your containers) |
| **Fargate** | Serverless compute for containers |
| **ALB** | Application Load Balancer (distributes traffic) |
| **VPC** | Virtual Private Cloud (network isolation) |
| **Security Groups** | Firewall rules |
| **CloudWatch** | Logging and monitoring |

### **3.2 Architecture Diagram**

```
Internet
   │
   ▼
┌─────────────────────────────────────┐
│  Application Load Balancer (ALB)   │
│  - Port 80 (HTTP)                   │
│  - Security Group: Allow 0.0.0.0/0  │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  ECS Service (Fargate)              │
│  ┌───────────────────────────────┐  │
│  │  Task (Container)             │  │
│  │  - FastAPI App                │  │
│  │  - Port 8000                  │  │
│  │  - Security Group: ALB only   │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

### **3.3 What is Pulumi?**

Pulumi is **Infrastructure as Code** (IaC) - you write code to create AWS resources.

**Traditional way:**
- Click buttons in AWS Console
- Manual, error-prone, not repeatable

**Pulumi way:**
```python
# Create a load balancer
alb = aws.lb.LoadBalancer(
    "supplychain-alb",
    load_balancer_type="application",
    security_groups=[sg.id],
    subnets=subnets
)
```
- ✅ Automated
- ✅ Version controlled
- ✅ Repeatable

### **3.4 Key Pulumi Resources**

**1. ECR Repository (Image Storage)**
```python
ecr_repo = aws.ecr.Repository(
    "supplychain-ecr",
    force_delete=True
)
```

**2. ECS Cluster (Container Orchestration)**
```python
cluster = aws.ecs.Cluster("supplychain-cluster")
```

**3. Task Definition (Container Spec)**
```python
task_definition = aws.ecs.TaskDefinition(
    "supplychain-task",
    cpu="256",
    memory="512",
    container_definitions="""[{
        "name": "fastapi",
        "image": "your-ecr-url:latest",
        "portMappings": [{"containerPort": 8000}]
    }]"""
)
```

**4. Security Groups (Firewall)**
```python
alb_sg = aws.ec2.SecurityGroup(
    "alb-sg",
    ingress=[{
        "protocol": "tcp",
        "from_port": 80,
        "to_port": 80,
        "cidr_blocks": ["0.0.0.0/0"]  # Allow from anywhere
    }]
)
```

**5. Load Balancer**
```python
alb = aws.lb.LoadBalancer(
    "supplychain-alb",
    security_groups=[alb_sg.id],
    subnets=subnet_ids
)
```

**6. Target Group (Routes traffic to containers)**
```python
target_group = aws.lb.TargetGroup(
    "supplychain-tg",
    port=8000,
    protocol="HTTP",
    target_type="ip",
    health_check={"path": "/"}
)
```

**7. ECS Service (Runs containers)**
```python
service = aws.ecs.Service(
    "supplychain-service",
    cluster=cluster.id,
    task_definition=task_definition.arn,
    desired_count=1,
    launch_type="FARGATE",
    load_balancers=[{
        "target_group_arn": target_group.arn,
        "container_name": "fastapi",
        "container_port": 8000
    }]
)
```

### **3.5 Pulumi Commands**

```bash
# Preview changes
pulumi preview

# Apply changes
pulumi up

# Destroy infrastructure
pulumi destroy

# View outputs
pulumi stack output
```

---

## Phase 4: CI/CD Pipeline (GitHub Actions)

### **4.1 What is CI/CD?**

**CI/CD** = Continuous Integration / Continuous Deployment

**Without CI/CD:**
1. Write code
2. Manually build Docker image
3. Manually push to ECR
4. Manually deploy to ECS
😫 Tedious and error-prone

**With CI/CD:**
1. Write code
2. Push to GitHub
3. ✨ Everything else happens automatically!

### **4.2 GitHub Actions Workflow**

File: `.github/workflows/supply_chain_sentinel.yml`

```yaml
name: Deploy FastAPI

on:
  push:
    branches: [ "main" ]  # Trigger on push to main

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    # Step 1: Checkout code
    - uses: actions/checkout@v4
    
    # Step 2: Configure AWS credentials
    - name: Configure AWS
      uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-east-1
    
    # Step 3: Login to ECR
    - name: Login to Amazon ECR
      run: |
        aws ecr get-login-password --region us-east-1 \
        | docker login --username AWS --password-stdin $ECR_URL
    
    # Step 4: Build and push Docker image
    - name: Build & Push Docker
      run: |
        docker build -f Dockerfile.simple -t supplychain-api .
        docker tag supplychain-api:latest $ECR_URL:latest
        docker push $ECR_URL:latest
    
    # Step 5: Deploy with Pulumi
    - name: Pulumi Up
      uses: pulumi/actions@v4
      with:
        command: up
        stack-name: dev
```

### **4.3 Workflow Steps Explained**

**Step 1: Checkout Code**
- Downloads your repository code to the GitHub runner

**Step 2: Configure AWS**
- Sets up AWS credentials from GitHub Secrets
- Allows GitHub to interact with your AWS account

**Step 3: Login to ECR**
- Authenticates Docker with AWS ECR
- Required to push images

**Step 4: Build & Push Docker**
- Builds Docker image from Dockerfile
- Tags it with ECR URL
- Pushes to ECR registry

**Step 5: Deploy with Pulumi**
- Runs `pulumi up` to update infrastructure
- ECS pulls new image from ECR
- Deploys updated containers

### **4.4 GitHub Secrets**

Secrets are stored in: **Repository → Settings → Secrets and variables → Actions**

Required secrets:
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `ECR_URL`
- `PULUMI_ACCESS_TOKEN`

---

## Phase 5: How Everything Works Together

### **5.1 Complete Flow: Code to Production**

```
┌─────────────────────────────────────────────────────────────┐
│ 1. Developer writes code                                    │
│    - Update app/main.py                                     │
│    - Add new endpoint                                       │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. Push to GitHub                                           │
│    git add .                                                │
│    git commit -m "Add new feature"                          │
│    git push origin main                                     │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. GitHub Actions Triggered                                 │
│    - Workflow starts automatically                          │
│    - Runs on Ubuntu runner                                  │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. Build Docker Image                                       │
│    docker build -f Dockerfile.simple -t supplychain-api .   │
│    - Installs Python dependencies                           │
│    - Copies application code                                │
│    - Creates container image                                │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│ 5. Push to ECR                                              │
│    docker push 211125606152.dkr.ecr.us-east-1.amazonaws... │
│    - Image stored in AWS ECR                                │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│ 6. Pulumi Deployment                                        │
│    pulumi up                                                │
│    - Updates ECS task definition                            │
│    - ECS pulls new image from ECR                           │
│    - Starts new container                                   │
│    - Stops old container                                    │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│ 7. Application Running                                      │
│    http://supplychain-alb-xxx.us-east-1.elb.amazonaws.com  │
│    - Load balancer routes traffic                           │
│    - Container serves requests                              │
│    - Logs sent to CloudWatch                                │
└─────────────────────────────────────────────────────────────┘
```

### **5.2 Request Flow**

```
User Browser
    │
    │ 1. HTTP GET http://alb-url.com/
    ▼
┌─────────────────────────────────┐
│  Application Load Balancer      │
│  - Receives request on port 80  │
│  - Checks health of targets     │
└────────────┬────────────────────┘
             │
             │ 2. Forward to healthy target
             ▼
┌─────────────────────────────────┐
│  ECS Task (Container)           │
│  ┌───────────────────────────┐  │
│  │  FastAPI App              │  │
│  │  - Receives on port 8000  │  │
│  │  - Processes request      │  │
│  │  - Queries Neo4j          │  │
│  └───────────┬───────────────┘  │
└──────────────┼──────────────────┘
               │
               │ 3. Query database
               ▼
┌─────────────────────────────────┐
│  Neo4j Database                 │
│  - Returns graph data           │
└────────────┬────────────────────┘
             │
             │ 4. Return data
             ▼
┌─────────────────────────────────┐
│  FastAPI App                    │
│  - Formats response as JSON     │
└────────────┬────────────────────┘
             │
             │ 5. Send response
             ▼
┌─────────────────────────────────┐
│  Load Balancer                  │
│  - Forwards response            │
└────────────┬────────────────────┘
             │
             │ 6. HTTP 200 OK
             ▼
         User Browser
```

### **5.3 Monitoring & Debugging**

**CloudWatch Logs:**
```bash
# View logs
aws logs describe-log-streams --log-group-name "/ecs/supplychain"
aws logs get-log-events --log-group-name "/ecs/supplychain" --log-stream-name "ecs/fastapi/xxx"
```

**ECS Service Status:**
```bash
# Check service
aws ecs describe-services --cluster supplychain-cluster --services supplychain-service

# Check tasks
aws ecs list-tasks --cluster supplychain-cluster
aws ecs describe-tasks --cluster supplychain-cluster --tasks <task-arn>
```

**Target Health:**
```bash
# Check target group health
aws elbv2 describe-target-health --target-group-arn <arn>
```

---

## Common Issues & Solutions

### **Issue 1: 503 Service Unavailable**

**Cause:** Container not healthy or not running

**Debug:**
```bash
# Check ECS service
aws ecs describe-services --cluster supplychain-cluster --services supplychain-service

# Check logs
aws logs get-log-events --log-group-name "/ecs/supplychain" --log-stream-name "ecs/fastapi/xxx"
```

**Common fixes:**
- Container failing to start (check logs)
- Health check failing (wrong path or timeout)
- No healthy targets in target group

### **Issue 2: exec: "uvicorn": executable file not found**

**Cause:** uvicorn not in PATH

**Fix:** Use `python -m uvicorn` instead of `uvicorn`
```dockerfile
CMD ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### **Issue 3: Port Already in Use**

**Cause:** Another process using port 8000

**Fix:**
```bash
# Windows
netstat -ano | findstr :8000
taskkill /PID <PID> /F

# Linux/Mac
lsof -ti:8000 | xargs kill -9
```

### **Issue 4: Docker Build Fails**

**Cause:** Dependency conflicts or cache issues

**Fix:**
```bash
# Clean cache
docker system prune -a

# Build without cache
docker build --no-cache -t supplychain-api .
```

### **Issue 5: Pulumi Account Mismatch**

**Cause:** Using different AWS account than before

**Fix:**
```bash
# Remove stuck resources
pulumi state delete 'urn:pulumi:dev::supply-chain-pulumi::aws:ecs/service:Service::supplychain-service' --yes

# Destroy and recreate
pulumi destroy --yes
pulumi up
```

### **Issue 6: GitHub Actions Failing**

**Cause:** Missing secrets or wrong configuration

**Fix:**
1. Check GitHub Secrets are set correctly
2. Verify AWS credentials have proper permissions
3. Check ECR_URL format: `<account-id>.dkr.ecr.<region>.amazonaws.com/<repo-name>`

---

## Learning Resources

### **FastAPI**
- Official Docs: https://fastapi.tiangolo.com/
- Tutorial: https://fastapi.tiangolo.com/tutorial/

### **Docker**
- Official Docs: https://docs.docker.com/
- Docker Tutorial: https://docker-curriculum.com/

### **AWS**
- ECS Guide: https://docs.aws.amazon.com/ecs/
- Fargate: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html

### **Pulumi**
- Getting Started: https://www.pulumi.com/docs/get-started/
- AWS Guide: https://www.pulumi.com/docs/clouds/aws/get-started/

### **GitHub Actions**
- Docs: https://docs.github.com/en/actions
- Workflow Syntax: https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions

---

## Next Steps

1. **Understand the basics** - Read Phase 1 & 2
2. **Run locally** - Use Docker to test the app
3. **Study infrastructure** - Read Phase 3 (AWS + Pulumi)
4. **Learn CI/CD** - Read Phase 4 (GitHub Actions)
5. **Practice** - Make changes and deploy
6. **Debug** - Use monitoring tools to troubleshoot

---

## Summary

This project demonstrates a **complete modern application deployment**:

1. **Application** - FastAPI with Python
2. **Containerization** - Docker for packaging
3. **Infrastructure** - AWS ECS, ALB, ECR
4. **IaC** - Pulumi for infrastructure management
5. **CI/CD** - GitHub Actions for automation
6. **Monitoring** - CloudWatch for logs and metrics

**Key Takeaway:** Modern applications are not just code - they include infrastructure, deployment pipelines, and monitoring!
