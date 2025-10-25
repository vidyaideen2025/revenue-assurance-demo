# Quickstart: UAE Parking Violations Revenue Assessment System

## Prerequisites

- Docker & Docker Compose
- Python 3.11+
- Node.js 18+
- PostgreSQL 15 (or use Docker)
- OpenAI API key (for AI extraction)

## Local Development Setup

### 1. Clone and Setup Environment

```bash
# Clone repository
git clone <repo-url>
cd revenue-assurance-demo

# Create environment files
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

### 2. Configure Environment Variables

**backend/.env**:
```
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/revenue_assurance
SECRET_KEY=<generate-secure-key>
OPENAI_API_KEY=<your-openai-key>
S3_BUCKET=violations-documents
S3_ENDPOINT=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
```

**frontend/.env**:
```
VITE_API_URL=http://localhost:8000/api/v1
```

### 3. Start Services with Docker Compose

```bash
# Start PostgreSQL, MinIO (S3), and other services
docker-compose up -d postgres minio

# Wait for services to be ready
docker-compose ps
```

### 4. Setup Backend

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run database migrations
alembic upgrade head

# Seed initial data (creates admin user and emirates)
python scripts/seed_data.py

# Start backend server
uvicorn src.main:app --reload --port 8000
```

Backend will be available at: http://localhost:8000
API docs at: http://localhost:8000/docs

### 5. Setup Frontend

```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

Frontend will be available at: http://localhost:5173

## Default Users

After seeding, these users are available:

| Email | Password | Role | Emirates |
|-------|----------|------|----------|
| admin@example.com | Admin@123456 | ADMIN | All |
| ops.dubai@example.com | Ops@123456 | OPERATIONS | Dubai |
| approver.dubai@example.com | Approver@123456 | APPROVER | Dubai |
| cxo@example.com | CXO@123456 | CXO | All |

## Testing the System

### 1. Upload a Document

```bash
# Login as operations user
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"ops.dubai@example.com","password":"Ops@123456"}'

# Save the access_token from response

# Initiate upload
curl -X POST http://localhost:8000/api/v1/upload/initiate \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"file_name":"violations.pdf","file_size":1024000,"file_type":"PDF","emirate":"DUBAI"}'

# Upload file chunks (see API docs for details)
```

### 2. Validate Extracted Records

```bash
# Get violations pending validation
curl http://localhost:8000/api/v1/violations?status=EXTRACTED&emirate=DUBAI \
  -H "Authorization: Bearer <token>"

# Update a violation
curl -X PATCH http://localhost:8000/api/v1/violations/<id> \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"fine_amount":500.00,"change_reason":"Corrected amount from OCR error"}'

# Mark as validated
curl -X POST http://localhost:8000/api/v1/violations/<id>/validate \
  -H "Authorization: Bearer <token>"
```

### 3. Approve Records

```bash
# Login as approver
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"approver.dubai@example.com","password":"Approver@123456"}'

# Approve batch
curl -X POST http://localhost:8000/api/v1/violations/batch/approve \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"violation_ids":["<id1>","<id2>"],"notes":"Batch approved"}'
```

### 4. View Analytics

```bash
# Login as CXO
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"cxo@example.com","password":"CXO@123456"}'

# Get revenue analytics
curl "http://localhost:8000/api/v1/analytics/revenue?start_date=2025-01-01&end_date=2025-12-31" \
  -H "Authorization: Bearer <token>"
```

## Running Tests

### Backend Tests

```bash
cd backend

# Run all tests
pytest

# Run with coverage
pytest --cov=src --cov-report=html

# Run specific test types
pytest tests/unit
pytest tests/integration
pytest tests/contract
```

### Frontend Tests

```bash
cd frontend

# Run unit tests
npm test

# Run E2E tests
npm run test:e2e

# Run with coverage
npm run test:coverage
```

## Database Migrations

```bash
cd backend

# Create new migration
alembic revision --autogenerate -m "description"

# Apply migrations
alembic upgrade head

# Rollback one version
alembic downgrade -1
```

## Troubleshooting

### Database Connection Issues
```bash
# Check PostgreSQL is running
docker-compose ps postgres

# View logs
docker-compose logs postgres

# Reset database
docker-compose down -v
docker-compose up -d postgres
alembic upgrade head
```

### AI Extraction Failures
- Verify OpenAI API key is set correctly
- Check API quota/limits
- Review logs: `docker-compose logs backend`

### File Upload Issues
- Verify MinIO is running: http://localhost:9000
- Check S3 credentials in .env
- Ensure bucket exists: `aws --endpoint-url http://localhost:9000 s3 mb s3://violations-documents`

## Production Deployment

See `docs/deployment.md` for production deployment guide including:
- Kubernetes manifests
- Environment configuration
- Database backup/restore
- Monitoring setup
- Security hardening

## Architecture Overview

```
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│   Browser   │─────>│   Frontend   │─────>│   Backend   │
│  (React)    │      │  (Vite/React)│      │  (FastAPI)  │
└─────────────┘      └──────────────┘      └─────────────┘
                                                   │
                                    ┌──────────────┼──────────────┐
                                    │              │              │
                              ┌─────▼────┐   ┌────▼─────┐  ┌────▼────┐
                              │PostgreSQL│   │  MinIO   │  │ OpenAI  │
                              │          │   │   (S3)   │  │   API   │
                              └──────────┘   └──────────┘  └─────────┘
```

## Next Steps

1. Review API documentation: http://localhost:8000/docs
2. Explore data model: `specs/master/data-model.md`
3. Read implementation plan: `specs/master/plan.md`
4. Run `/speckit.tasks` to generate implementation tasks
