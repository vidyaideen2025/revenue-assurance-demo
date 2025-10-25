# System Architecture: UAE Parking Violations Revenue Assessment System

**Date**: 2025-10-25  
**Tech Stack**: FastAPI (Python 3.11), React 18, PostgreSQL 15, OpenAI API

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Client Layer                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │   Browser    │  │   Browser    │  │   Browser    │              │
│  │ (Operations) │  │  (Approver)  │  │    (CXO)     │              │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘              │
│         │                  │                  │                       │
│         └──────────────────┴──────────────────┘                       │
│                            │                                          │
└────────────────────────────┼──────────────────────────────────────────┘
                             │ HTTPS/WSS
┌────────────────────────────┼──────────────────────────────────────────┐
│                            │         Frontend Layer                   │
│                    ┌───────▼────────┐                                 │
│                    │  React App     │                                 │
│                    │  (Vite + TS)   │                                 │
│                    │                │                                 │
│                    │  - Zustand     │  State Management               │
│                    │  - React Query │  Server State Cache             │
│                    │  - Axios       │  HTTP Client                    │
│                    │  - tus-client  │  Resumable Uploads              │
│                    └───────┬────────┘                                 │
└────────────────────────────┼──────────────────────────────────────────┘
                             │ REST API (JSON)
┌────────────────────────────┼──────────────────────────────────────────┐
│                            │         API Gateway Layer                │
│                    ┌───────▼────────┐                                 │
│                    │  Nginx/Traefik │                                 │
│                    │                │                                 │
│                    │  - SSL Term    │                                 │
│                    │  - Rate Limit  │                                 │
│                    │  - Load Balance│                                 │
│                    └───────┬────────┘                                 │
└────────────────────────────┼──────────────────────────────────────────┘
                             │
┌────────────────────────────┼──────────────────────────────────────────┐
│                            │      Backend Layer (FastAPI)             │
│                    ┌───────▼────────┐                                 │
│                    │   FastAPI App  │                                 │
│                    │   (Uvicorn)    │                                 │
│                    └───────┬────────┘                                 │
│                            │                                          │
│         ┌──────────────────┼──────────────────┐                       │
│         │                  │                  │                       │
│    ┌────▼─────┐     ┌─────▼──────┐    ┌─────▼──────┐                │
│    │   API    │     │  Services  │    │   Workers  │                │
│    │ Routers  │     │   Layer    │    │  (Celery)  │                │
│    │          │     │            │    │            │                │
│    │ - Auth   │     │ - Upload   │    │ - Extract  │                │
│    │ - Upload │     │ - Extract  │    │ - Process  │                │
│    │ - Valid  │     │ - Validate │    │ - Notify   │                │
│    │ - Approve│     │ - Approve  │    │            │                │
│    │ - Analytics│   │ - Analytics│    │            │                │
│    └────┬─────┘     └─────┬──────┘    └─────┬──────┘                │
│         │                  │                  │                       │
│         └──────────────────┼──────────────────┘                       │
│                            │                                          │
│                    ┌───────▼────────┐                                 │
│                    │   Data Layer   │                                 │
│                    │                │                                 │
│                    │ - SQLAlchemy   │  ORM                            │
│                    │ - Alembic      │  Migrations                     │
│                    │ - Pydantic     │  Validation                     │
│                    └───────┬────────┘                                 │
└────────────────────────────┼──────────────────────────────────────────┘
                             │
┌────────────────────────────┼──────────────────────────────────────────┐
│                            │      Persistence Layer                   │
│         ┌──────────────────┼──────────────────┬──────────────────┐   │
│         │                  │                  │                  │   │
│    ┌────▼─────┐     ┌─────▼──────┐    ┌─────▼──────┐    ┌─────▼────┐│
│    │PostgreSQL│     │   MinIO    │    │   Redis    │    │ OpenAI  ││
│    │   DB     │     │   (S3)     │    │   Cache    │    │   API   ││
│    │          │     │            │    │            │    │         ││
│    │ - Users  │     │ - PDFs     │    │ - Sessions │    │ - GPT-4 ││
│    │ - Violations│  │ - CSVs     │    │ - Jobs     │    │ - Vision││
│    │ - Audit  │     │ - Excel    │    │            │    │         ││
│    └──────────┘     └────────────┘    └────────────┘    └─────────┘│
└─────────────────────────────────────────────────────────────────────┘
```

---

## Backend Architecture (FastAPI)

### Directory Structure

```
backend/
├── src/
│   ├── main.py                    # FastAPI app entry point
│   ├── config.py                  # Configuration management
│   │
│   ├── api/                       # API Layer (Routers)
│   │   ├── __init__.py
│   │   ├── deps.py                # Dependency injection
│   │   ├── auth.py                # Authentication endpoints
│   │   ├── upload.py              # File upload endpoints
│   │   ├── validation.py          # Validation endpoints
│   │   ├── approval.py            # Approval endpoints
│   │   ├── analytics.py           # Analytics endpoints
│   │   └── users.py               # User management endpoints
│   │
│   ├── services/                  # Business Logic Layer
│   │   ├── __init__.py
│   │   ├── auth_service.py        # Authentication logic
│   │   ├── upload_service.py      # Upload handling
│   │   ├── extraction_service.py  # AI extraction logic
│   │   ├── validation_service.py  # Validation logic
│   │   ├── approval_service.py    # Approval workflow
│   │   ├── analytics_service.py   # Analytics computation
│   │   └── user_service.py        # User management
│   │
│   ├── models/                    # SQLAlchemy Models (Database)
│   │   ├── __init__.py
│   │   ├── user.py                # User model
│   │   ├── emirate.py             # Emirate enum
│   │   ├── violation_document.py  # Document model
│   │   ├── violation_record.py    # Violation model
│   │   ├── validation_change.py   # Audit model
│   │   └── approval_action.py     # Audit model
│   │
│   ├── schemas/                   # Pydantic Schemas (API Validation)
│   │   ├── __init__.py
│   │   ├── auth.py                # Login, token schemas
│   │   ├── user.py                # User CRUD schemas
│   │   ├── violation.py           # Violation CRUD schemas
│   │   ├── upload.py              # Upload schemas
│   │   └── analytics.py           # Analytics response schemas
│   │
│   ├── core/                      # Core Infrastructure
│   │   ├── __init__.py
│   │   ├── database.py            # Database connection
│   │   ├── security.py            # JWT, password hashing
│   │   ├── config.py              # Settings (Pydantic BaseSettings)
│   │   ├── exceptions.py          # Custom exceptions
│   │   └── middleware.py          # CORS, logging, etc.
│   │
│   ├── workers/                   # Background Tasks (Celery)
│   │   ├── __init__.py
│   │   ├── celery_app.py          # Celery configuration
│   │   ├── extraction_worker.py   # AI extraction tasks
│   │   └── notification_worker.py # Email/notification tasks
│   │
│   └── utils/                     # Utilities
│       ├── __init__.py
│       ├── s3_client.py           # S3/MinIO client
│       ├── openai_client.py       # OpenAI API wrapper
│       ├── pdf_parser.py          # PDF text extraction
│       └── validators.py          # Custom validators
│
├── tests/
│   ├── unit/                      # Unit tests
│   ├── integration/               # Integration tests
│   └── contract/                  # API contract tests
│
├── alembic/                       # Database migrations
│   ├── versions/
│   └── env.py
│
├── requirements.txt
├── Dockerfile
└── .env.example
```

---

## FastAPI Application Structure

### 1. Main Application (`src/main.py`)

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from src.core.config import settings
from src.core.middleware import LoggingMiddleware
from src.api import auth, upload, validation, approval, analytics, users

app = FastAPI(
    title="UAE Parking Violations Revenue Assessment API",
    version="1.0.0",
    docs_url="/docs",
    redoc_url="/redoc"
)

# Middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_ORIGINS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
app.add_middleware(LoggingMiddleware)

# Routers
app.include_router(auth.router, prefix="/api/v1/auth", tags=["auth"])
app.include_router(upload.router, prefix="/api/v1/upload", tags=["upload"])
app.include_router(validation.router, prefix="/api/v1/violations", tags=["validation"])
app.include_router(approval.router, prefix="/api/v1/violations", tags=["approval"])
app.include_router(analytics.router, prefix="/api/v1/analytics", tags=["analytics"])
app.include_router(users.router, prefix="/api/v1/users", tags=["users"])

@app.get("/health")
async def health_check():
    return {"status": "healthy"}
```

### 2. API Router Example (`src/api/upload.py`)

```python
from fastapi import APIRouter, Depends, UploadFile, HTTPException
from src.schemas.upload import UploadInitiate, UploadResponse
from src.services.upload_service import UploadService
from src.api.deps import get_current_user, require_role
from src.models.user import User, UserRole

router = APIRouter()

@router.post("/initiate", response_model=UploadResponse)
async def initiate_upload(
    request: UploadInitiate,
    current_user: User = Depends(get_current_user),
    upload_service: UploadService = Depends()
):
    """Initiate chunked file upload"""
    # Check emirate access
    if request.emirate not in current_user.emirates:
        raise HTTPException(403, "Not authorized for this emirate")
    
    return await upload_service.initiate_upload(
        file_name=request.file_name,
        file_size=request.file_size,
        file_type=request.file_type,
        emirate=request.emirate,
        user_id=current_user.id
    )

@router.patch("/{upload_id}/chunk")
async def upload_chunk(
    upload_id: str,
    offset: int,
    chunk: UploadFile,
    current_user: User = Depends(get_current_user),
    upload_service: UploadService = Depends()
):
    """Upload file chunk"""
    return await upload_service.upload_chunk(upload_id, offset, chunk)
```

### 3. Service Layer Example (`src/services/extraction_service.py`)

```python
from typing import List
from src.models.violation_record import ViolationRecord
from src.models.violation_document import ViolationDocument
from src.utils.pdf_parser import extract_text_from_pdf
from src.utils.openai_client import OpenAIClient
import pandas as pd

class ExtractionService:
    def __init__(self, openai_client: OpenAIClient):
        self.openai_client = openai_client
    
    async def extract_violations(
        self, 
        document: ViolationDocument
    ) -> List[ViolationRecord]:
        """Extract violations from uploaded document"""
        
        if document.file_type == "PDF":
            return await self._extract_from_pdf(document)
        elif document.file_type in ["CSV", "EXCEL"]:
            return await self._extract_from_tabular(document)
    
    async def _extract_from_pdf(
        self, 
        document: ViolationDocument
    ) -> List[ViolationRecord]:
        """Extract from PDF using OpenAI"""
        # 1. Extract text
        text = extract_text_from_pdf(document.storage_path)
        
        # 2. Send to OpenAI with structured prompt
        prompt = self._build_extraction_prompt(text)
        response = await self.openai_client.extract_structured_data(prompt)
        
        # 3. Parse response and create records
        violations = []
        for item in response['violations']:
            violation = ViolationRecord(
                violation_number=item['violation_number'],
                emirate=document.emirate,
                violation_date=item['date'],
                location=item['location'],
                vehicle_plate_number=item['plate'],
                fine_amount=item['fine_amount'],
                extraction_confidence_score=item['confidence'],
                source_document_id=document.id
            )
            violations.append(violation)
        
        return violations
    
    async def _extract_from_tabular(
        self, 
        document: ViolationDocument
    ) -> List[ViolationRecord]:
        """Extract from CSV/Excel using pandas"""
        df = pd.read_csv(document.storage_path) if document.file_type == "CSV" \
             else pd.read_excel(document.storage_path)
        
        violations = []
        for _, row in df.iterrows():
            violation = ViolationRecord(
                violation_number=row['violation_number'],
                emirate=document.emirate,
                violation_date=row['date'],
                location=row['location'],
                vehicle_plate_number=row['plate'],
                fine_amount=row['fine_amount'],
                extraction_confidence_score=1.0,  # CSV is structured
                source_document_id=document.id
            )
            violations.append(violation)
        
        return violations
```

### 4. Database Models (`src/models/violation_record.py`)

```python
from sqlalchemy import Column, String, Date, Numeric, Enum, ForeignKey, CheckConstraint
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.orm import relationship
from src.core.database import Base
from src.models.emirate import Emirate
import uuid

class ValidationStatus(str, Enum):
    EXTRACTED = "EXTRACTED"
    VALIDATED = "VALIDATED"
    APPROVED = "APPROVED"
    REJECTED = "REJECTED"

class ViolationRecord(Base):
    __tablename__ = "violation_records"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    violation_number = Column(String(50), nullable=False)
    emirate = Column(Enum(Emirate), nullable=False)
    violation_date = Column(Date, nullable=False)
    location = Column(String(500), nullable=False)
    vehicle_plate_number = Column(String(20), nullable=False)
    fine_amount = Column(Numeric(10, 2), nullable=False)
    extraction_confidence_score = Column(Numeric(3, 2), nullable=False)
    validation_status = Column(Enum(ValidationStatus), nullable=False, default=ValidationStatus.EXTRACTED)
    source_document_id = Column(UUID(as_uuid=True), ForeignKey("violation_documents.id"))
    
    # Relationships
    source_document = relationship("ViolationDocument", back_populates="violation_records")
    validation_changes = relationship("ValidationChange", back_populates="violation_record")
    
    __table_args__ = (
        CheckConstraint('fine_amount > 0', name='check_fine_positive'),
        CheckConstraint('extraction_confidence_score >= 0 AND extraction_confidence_score <= 1'),
        UniqueConstraint('emirate', 'violation_number', 'violation_date', name='uq_violation'),
    )
```

### 5. Pydantic Schemas (`src/schemas/violation.py`)

```python
from pydantic import BaseModel, Field, validator
from datetime import date
from decimal import Decimal
from src.models.emirate import Emirate
from src.models.violation_record import ValidationStatus

class ViolationBase(BaseModel):
    violation_number: str = Field(..., min_length=1, max_length=50)
    emirate: Emirate
    violation_date: date
    location: str = Field(..., min_length=1, max_length=500)
    vehicle_plate_number: str = Field(..., min_length=1, max_length=20)
    fine_amount: Decimal = Field(..., gt=0, decimal_places=2)
    
    @validator('violation_date')
    def date_not_future(cls, v):
        if v > date.today():
            raise ValueError('Violation date cannot be in future')
        return v

class ViolationCreate(ViolationBase):
    pass

class ViolationUpdate(BaseModel):
    violation_number: str | None = None
    fine_amount: Decimal | None = None
    location: str | None = None
    change_reason: str | None = None

class ViolationResponse(ViolationBase):
    id: str
    extraction_confidence_score: Decimal
    validation_status: ValidationStatus
    
    class Config:
        from_attributes = True
```

### 6. Dependencies (`src/api/deps.py`)

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from jose import JWTError, jwt
from sqlalchemy.orm import Session
from src.core.database import get_db
from src.core.config import settings
from src.models.user import User, UserRole

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/v1/auth/login")

async def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: Session = Depends(get_db)
) -> User:
    """Get current authenticated user from JWT token"""
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
    )
    try:
        payload = jwt.decode(token, settings.SECRET_KEY, algorithms=["HS256"])
        user_id: str = payload.get("sub")
        if user_id is None:
            raise credentials_exception
    except JWTError:
        raise credentials_exception
    
    user = db.query(User).filter(User.id == user_id).first()
    if user is None or not user.is_active:
        raise credentials_exception
    return user

def require_role(required_role: UserRole):
    """Dependency to require specific role"""
    async def role_checker(current_user: User = Depends(get_current_user)):
        if current_user.role != required_role:
            raise HTTPException(403, "Insufficient permissions")
        return current_user
    return role_checker

def require_emirate_access(emirate: Emirate):
    """Dependency to check emirate access"""
    async def emirate_checker(current_user: User = Depends(get_current_user)):
        if emirate not in current_user.emirates and current_user.role != UserRole.CXO:
            raise HTTPException(403, "Not authorized for this emirate")
        return current_user
    return emirate_checker
```

---

## Key Architectural Patterns

### 1. **Layered Architecture**
- **API Layer**: FastAPI routers handle HTTP requests/responses
- **Service Layer**: Business logic isolated from API concerns
- **Data Layer**: SQLAlchemy models and database operations
- **Clear separation of concerns**

### 2. **Dependency Injection**
- FastAPI's `Depends()` for service injection
- Database session management
- Authentication/authorization dependencies

### 3. **Repository Pattern** (Optional)
- Can add repository layer between services and models
- Abstracts database operations
- Easier testing with mocks

### 4. **Background Tasks**
- Celery workers for AI extraction (long-running)
- Async processing of large documents
- Queue-based task distribution

### 5. **Security**
- JWT-based authentication
- Role-based access control (RBAC)
- Emirate-based data isolation
- Input validation with Pydantic

---

## Data Flow Examples

### Upload & Extraction Flow
```
1. User uploads file → POST /upload/initiate
2. Frontend chunks file → PATCH /upload/{id}/chunk (multiple)
3. Upload complete → POST /upload/{id}/complete
4. Backend triggers Celery task → extraction_worker.extract_violations
5. Worker calls ExtractionService → OpenAI API or pandas
6. Violations saved to DB → ViolationRecord with EXTRACTED status
7. WebSocket notification → Frontend updates UI
```

### Validation Flow
```
1. Operations user fetches violations → GET /violations?status=EXTRACTED
2. User edits violation → PATCH /violations/{id}
3. ValidationService creates ValidationChange audit record
4. User marks validated → POST /violations/{id}/validate
5. Status updated to VALIDATED
```

### Approval Flow
```
1. Approver fetches validated violations → GET /violations?status=VALIDATED
2. Approver reviews batch → POST /violations/batch/approve
3. ApprovalService creates ApprovalAction records
4. Status updated to APPROVED
5. Records locked from editing
```

---

## Next Steps

1. Review this architecture
2. Run `/speckit.tasks` to generate implementation tasks
3. Start with Phase 1: Setup & Foundation
4. Implement user stories in priority order (P1 → P2 → P3)
