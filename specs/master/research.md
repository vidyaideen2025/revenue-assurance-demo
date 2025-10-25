# Research: UAE Parking Violations Revenue Assessment System

**Date**: 2025-10-25  
**Purpose**: Resolve technical clarifications and establish best practices for implementation

## AI/ML Library for Document Extraction

### Decision: Use combination of PyMuPDF + pandas + OpenAI API (or Azure Document Intelligence)

### Rationale

The system needs to extract structured data from three document types (PDF, CSV, Excel) with varying formats:

**For CSV/Excel**: Use `pandas` library
- Industry standard for tabular data processing
- Native support for CSV and Excel formats
- Efficient data manipulation and validation
- Minimal dependencies, well-tested

**For PDF**: Use PyMuPDF (fitz) + OpenAI GPT-4 Vision/Text API
- PyMuPDF for text extraction and page rendering
- OpenAI API for intelligent field extraction from unstructured text
- Confidence scoring based on API response metadata
- Fallback to Azure Document Intelligence for enterprise scenarios

### Alternatives Considered

1. **Tesseract OCR + Custom ML Model**
   - Pros: Open source, no API costs, full control
   - Cons: Requires training data, lower accuracy, maintenance burden, longer development time
   - Rejected: Time-to-market priority and lack of labeled training data

2. **AWS Textract**
   - Pros: Managed service, good accuracy, handles forms well
   - Cons: AWS vendor lock-in, higher cost per document, requires AWS infrastructure
   - Rejected: Prefer vendor-neutral solution, OpenAI API more flexible for varied formats

3. **Apache Tika + spaCy NER**
   - Pros: Open source, good for text extraction
   - Cons: Requires custom NER model training, lower accuracy on varied formats
   - Rejected: Similar issues to Tesseract approach

### Implementation Approach

```python
# Pseudo-code structure
def extract_violations(file_path: str, file_type: str) -> List[ViolationData]:
    if file_type in ['csv', 'xlsx', 'xls']:
        return extract_from_tabular(file_path)  # pandas
    elif file_type == 'pdf':
        return extract_from_pdf(file_path)  # PyMuPDF + OpenAI API
    
def extract_from_pdf(pdf_path: str) -> List[ViolationData]:
    # 1. Extract text using PyMuPDF
    # 2. Chunk text into logical sections
    # 3. Send to OpenAI API with structured prompt
    # 4. Parse JSON response with confidence scores
    # 5. Return structured violation records
```

### Dependencies Added
- `pymupdf==1.23.8` - PDF text extraction
- `pandas==2.1.4` - CSV/Excel processing
- `openpyxl==3.1.2` - Excel file support for pandas
- `openai==1.6.1` - OpenAI API client
- `pydantic==2.5.3` - Data validation and parsing

---

## State Management for Frontend

### Decision: Zustand for lightweight state management

### Rationale

The frontend needs to manage:
- User authentication state (JWT token, user role, emirate assignments)
- Upload progress tracking
- Validation queue state
- Approval workflow state
- Dashboard filters and cached data

**Zustand** is selected because:
- Lightweight (~1KB), minimal boilerplate
- TypeScript-first design with excellent type inference
- No provider wrapper needed (unlike Redux)
- Built-in devtools support
- Sufficient for application complexity level

### Alternatives Considered

1. **Redux Toolkit**
   - Pros: Industry standard, extensive ecosystem, excellent devtools
   - Cons: More boilerplate, heavier bundle size, overkill for this app size
   - Rejected: Unnecessary complexity for ~6 pages and moderate state needs

2. **React Context + useReducer**
   - Pros: Built-in, no dependencies
   - Cons: Performance issues with frequent updates, verbose for complex state
   - Rejected: Dashboard real-time updates would cause unnecessary re-renders

3. **Jotai**
   - Pros: Atomic state management, very lightweight
   - Cons: Different mental model, less familiar to team
   - Rejected: Zustand more intuitive for team with Redux experience

---

## File Upload Strategy

### Decision: Chunked upload with resumability using tus protocol

### Rationale

Requirements specify support for files up to 100MB. Standard multipart upload has limitations:
- No resume capability if connection drops
- Timeout issues for large files on slow connections
- Poor user experience for operations users in field

**tus protocol** provides:
- Resumable uploads (continue from where it failed)
- Chunked transfer (1MB chunks)
- Progress tracking
- Server-side implementation available for Python (tusd or custom FastAPI)

### Implementation

**Backend**: Custom FastAPI implementation
```python
# Endpoints:
POST /upload/create - Initialize upload, return upload ID
PATCH /upload/{id} - Upload chunk with offset
HEAD /upload/{id} - Check upload status
```

**Frontend**: tus-js-client library
```typescript
const upload = new tus.Upload(file, {
  endpoint: '/api/upload',
  chunkSize: 1024 * 1024, // 1MB chunks
  metadata: { emirate, userId },
  onProgress: (bytesUploaded, bytesTotal) => {
    // Update progress bar
  }
});
```

### Alternatives Considered

1. **Standard multipart/form-data**
   - Rejected: No resumability, timeout issues for 100MB files

2. **Pre-signed S3 URLs**
   - Rejected: Adds S3 dependency to frontend, less control over validation

---

## Database Indexing Strategy

### Decision: Composite indexes for emirate-based queries

### Rationale

Constitution requires <50ms p95 query time. Most queries filter by emirate first, then other criteria.

**Key Indexes**:
```sql
-- Primary queries
CREATE INDEX idx_violations_emirate_status ON violation_records(emirate, validation_status);
CREATE INDEX idx_violations_emirate_date ON violation_records(emirate, violation_date DESC);
CREATE INDEX idx_violations_number_emirate ON violation_records(violation_number, emirate);

-- User queries
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_user_emirates ON user_emirate_assignments(user_id, emirate);

-- Audit queries
CREATE INDEX idx_validation_changes_record ON validation_changes(violation_record_id, change_timestamp DESC);
CREATE INDEX idx_approval_actions_batch ON approval_actions(batch_id, action_timestamp DESC);
```

**Rationale for composite indexes**:
- Emirate is in every query (data isolation requirement)
- Composite indexes support leftmost prefix matching
- Reduces index size compared to multiple single-column indexes

---

## Authentication & Authorization

### Decision: JWT tokens with role-based + emirate-based access control

### Rationale

**JWT Structure**:
```json
{
  "sub": "user_id",
  "email": "user@example.com",
  "role": "operations",
  "emirates": ["dubai", "sharjah"],
  "exp": 1234567890
}
```

**Authorization Layers**:
1. **Role-based**: Check if user role can access endpoint (e.g., only Approver can approve)
2. **Emirate-based**: Check if user has access to requested emirate data
3. **Resource-level**: Check if user can access specific record

**Implementation**:
```python
# FastAPI dependency
def require_role(required_role: UserRole):
    def dependency(token: str = Depends(oauth2_scheme)):
        user = verify_token(token)
        if user.role != required_role:
            raise HTTPException(403)
        return user
    return dependency

def require_emirate_access(emirate: Emirate, user: User = Depends(get_current_user)):
    if emirate not in user.emirates:
        raise HTTPException(403, "Not authorized for this emirate")
    return user
```

### Alternatives Considered

1. **Session-based auth**
   - Rejected: Doesn't scale horizontally, requires sticky sessions or shared session store

2. **OAuth2 with external provider**
   - Deferred: Can add later if needed, start with internal auth for MVP

---

## Monitoring & Observability

### Decision: Prometheus + Grafana + Structured Logging

### Rationale

Constitution requires monitoring of latency, throughput, errors, and saturation.

**Metrics** (Prometheus):
- Request latency histograms (p50, p95, p99)
- Request rate by endpoint
- Error rate by status code
- Active uploads count
- AI extraction queue depth
- Database connection pool stats

**Logging** (Structured JSON):
```python
logger.info("violation_extracted", extra={
    "violation_id": vid,
    "emirate": emirate,
    "confidence_score": score,
    "extraction_time_ms": elapsed,
    "user_id": user_id
})
```

**Dashboards** (Grafana):
- System health (CPU, memory, disk)
- API performance (latency, throughput)
- Business metrics (uploads/day, validations/day, approval rate)
- Error tracking

### Dependencies Added
- `prometheus-client==0.19.0` - Metrics collection
- `python-json-logger==2.0.7` - Structured logging

---

## Data Validation Strategy

### Decision: Pydantic for API validation + SQLAlchemy constraints for database

### Rationale

**API Layer** (Pydantic schemas):
- Validate request payloads before processing
- Type coercion and validation
- Clear error messages for API consumers

**Database Layer** (SQLAlchemy):
- Enforce data integrity constraints
- Foreign key relationships
- Check constraints for enums and ranges

**Example**:
```python
# Pydantic schema
class ViolationCreate(BaseModel):
    violation_number: str = Field(min_length=1, max_length=50)
    emirate: Emirate
    violation_date: date
    fine_amount: Decimal = Field(gt=0, decimal_places=2)
    
    @validator('violation_date')
    def date_not_future(cls, v):
        if v > date.today():
            raise ValueError('Violation date cannot be in future')
        return v

# SQLAlchemy model
class ViolationRecord(Base):
    __tablename__ = 'violation_records'
    __table_args__ = (
        UniqueConstraint('emirate', 'violation_number', 'violation_date'),
        CheckConstraint('fine_amount > 0'),
    )
```

---

## Summary of Resolved Clarifications

| Clarification | Resolution |
|---------------|------------|
| AI/ML library for document extraction | PyMuPDF + pandas + OpenAI API |
| State management | Zustand |
| File upload strategy | Chunked upload with tus protocol |
| Database indexing | Composite indexes on emirate + other fields |
| Authentication | JWT with role + emirate claims |
| Monitoring | Prometheus + Grafana + structured logging |
| Data validation | Pydantic (API) + SQLAlchemy (database) |

## Updated Dependencies

**Backend (requirements.txt)**:
```
fastapi==0.109.0
uvicorn[standard]==0.27.0
sqlalchemy==2.0.25
alembic==1.13.1
psycopg2-binary==2.9.9
pydantic==2.5.3
pydantic-settings==2.1.0
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-multipart==0.0.6
pymupdf==1.23.8
pandas==2.1.4
openpyxl==3.1.2
openai==1.6.1
prometheus-client==0.19.0
python-json-logger==2.0.7
boto3==1.34.34  # For S3-compatible storage
pytest==7.4.4
pytest-asyncio==0.23.3
httpx==0.26.0
```

**Frontend (package.json)**:
```json
{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.21.0",
    "zustand": "^4.4.7",
    "axios": "^1.6.5",
    "tus-js-client": "^3.1.1",
    "recharts": "^2.10.3",
    "date-fns": "^3.0.6",
    "@tanstack/react-query": "^5.17.9"
  },
  "devDependencies": {
    "typescript": "^5.3.3",
    "@types/react": "^18.2.48",
    "vite": "^5.0.11",
    "vitest": "^1.1.3",
    "@testing-library/react": "^14.1.2",
    "@playwright/test": "^1.40.1",
    "eslint": "^8.56.0",
    "prettier": "^3.1.1"
  }
}
```
