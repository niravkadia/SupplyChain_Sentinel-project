# Supply Chain Sentinel - Setup Guide

## 📋 Final Files for Clone & Run

### **Requirements File**
✅ **Use:** `Backend/crew_requirements_minimal.txt`

This is the working requirements file with all necessary dependencies.

### **Dockerfile**
✅ **Use:** `Backend/Dockerfile`

This is the production-ready Dockerfile with:
- Full dependencies from `crew_requirements_minimal.txt`
- Security best practices (non-root user)
- Health checks
- Proper error handling

### **Currently Deployed**
⚠️ **Note:** GitHub Actions currently uses `Dockerfile.simple` (minimal version for testing)

---

## 🚀 Quick Start

### **Option 1: Run with Docker (Recommended)**

```bash
# Clone the repository
git clone https://github.com/Nirav-kadia/Supply-chain-sentinel.git
cd Supply-chain-sentinel/Backend

# Build the Docker image
docker build -t supplychain-api .

# Run the container
docker run -d -p 8000:8000 \
  -e NEO4J_URI="neo4j+ssc://e549a456.databases.neo4j.io" \
  -e NEO4J_USER="neo4j" \
  -e NEO4J_PASSWORD="your-password" \
  -e GOOGLE_API_KEY="your-api-key" \
  --name supplychain-api \
  supplychain-api

# Test the API
curl http://localhost:8000/
```

### **Option 2: Run with Python Virtual Environment**

```bash
# Clone the repository
git clone https://github.com/Nirav-kadia/Supply-chain-sentinel.git
cd Supply-chain-sentinel/Backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -r crew_requirements_minimal.txt

# Set environment variables
# Windows:
set NEO4J_URI=neo4j+ssc://e549a456.databases.neo4j.io
set NEO4J_USER=neo4j
set NEO4J_PASSWORD=your-password
set GOOGLE_API_KEY=your-api-key

# Linux/Mac:
export NEO4J_URI=neo4j+ssc://e549a456.databases.neo4j.io
export NEO4J_USER=neo4j
export NEO4J_PASSWORD=your-password
export GOOGLE_API_KEY=your-api-key

# Run the application
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

### **Option 3: Run with Docker Compose**

```bash
# Clone the repository
git clone https://github.com/Nirav-kadia/Supply-chain-sentinel.git
cd Supply-chain-sentinel/Backend

# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

---

## 📁 Project Structure

```
Supply-chain-sentinel/
├── Backend/
│   ├── app/
│   │   ├── main.py              # FastAPI application
│   │   ├── core/
│   │   │   └── graph_builder.py # Neo4j integration
│   │   ├── agents/
│   │   │   └── adk_news_agent.py
│   │   └── api/
│   │       └── risk_analysis.py
│   ├── Dockerfile               ✅ FINAL DOCKERFILE
│   ├── Dockerfile.simple        (Testing only)
│   ├── crew_requirements_minimal.txt  ✅ FINAL REQUIREMENTS
│   ├── requirements.txt         (Alternative - full deps)
│   └── docker-compose.yml
├── infra/
│   └── __main__.py              # Pulumi infrastructure
└── .github/
    └── workflows/
        └── supply_chain_sentinel.yml  # CI/CD pipeline
```

---

## 🔧 Environment Variables

Required environment variables:

```bash
NEO4J_URI=neo4j+ssc://your-neo4j-instance.databases.neo4j.io
NEO4J_USER=neo4j
NEO4J_PASSWORD=your-password
GOOGLE_API_KEY=your-google-api-key
```

---

## 🧪 Testing

### **Test Locally**

```bash
# Using PowerShell script
.\test_docker.ps1

# Or manually
cd Backend
docker build -t supplychain-test .
docker run -p 8001:8000 supplychain-test
curl http://localhost:8001/
```

### **Expected Response**

```json
{
  "status": "running",
  "service": "SupplyChain Sentinel API"
}
```

---

## 📦 Available Endpoints

- `GET /` - Health check
- `GET /health` - Detailed health check
- `POST /entities` - Create entity
- `POST /resolve/{entity_type}` - Resolve entities
- `GET /impact/supplier/{supplier_name}` - Get supplier impact
- `POST /analyze/supplier/{supplier_name}` - Analyze supplier

---

## 🚢 Deployment

### **AWS ECS (Automated via GitHub Actions)**

Push to `main` branch triggers automatic deployment:

```bash
git add .
git commit -m "Your changes"
git push origin main
```

GitHub Actions will:
1. Build Docker image
2. Push to AWS ECR
3. Deploy to ECS via Pulumi

### **Manual Deployment**

```bash
cd infra
pulumi up
```

---

## 🐛 Troubleshooting

### **Port Already in Use**

```bash
# Windows
netstat -ano | findstr :8000
taskkill /PID <PID> /F

# Linux/Mac
lsof -ti:8000 | xargs kill -9
```

### **Docker Build Fails**

```bash
# Clean Docker cache
docker system prune -a

# Rebuild without cache
docker build --no-cache -t supplychain-api .
```

### **Container Crashes**

```bash
# Check logs
docker logs supplychain-api

# Check container status
docker ps -a
```

---

## 📝 Notes

- **Dockerfile.simple** is used in CI/CD for faster builds (minimal dependencies)
- **Dockerfile** is the full production version with all features
- Both work, but `Dockerfile` is recommended for local development
- Environment variables must be set for Neo4j and Google API integration

---

## 🔗 Links

- **Repository**: https://github.com/Nirav-kadia/Supply-chain-sentinel
- **API URL**: http://supplychain-alb-8d5c7aa-2047442639.us-east-1.elb.amazonaws.com/
