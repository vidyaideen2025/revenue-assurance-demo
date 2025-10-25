# Tasks: UAE Parking Violations Revenue Assessment System

**Current Scope**: FastAPI + PostgreSQL Database Setup Only (Architecture Foundation)

**Input**: Design documents from `/specs/master/`
**Prerequisites**: plan.md, architecture.md

**Package Manager**: uv (for Python dependency management)

**Goal**: Set up FastAPI backend with database connection - NO API endpoints implementation yet

## What This Covers

✅ **Phase 1**: Project structure with `uv`  
✅ **Phase 2**: FastAPI + SQLAlchemy + PostgreSQL connection  
✅ **Phase 3**: Basic models and Alembic migrations  

❌ **NOT Included**: API routers, authentication, services, frontend, user stories

## Format: `[ID] Description`

- Tasks are numbered T001-T032
- Each task has exact file paths and commands
- Follow tasks sequentially for best results

## Path Conventions

- **Backend**: `backend/src/`
- **Tests**: `backend/tests/`
- **Migrations**: `backend/alembic/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure - FastAPI + Database Connection Only

- [ ] T001 Create project directory structure: backend/ with src/, tests/, alembic/ subdirectories
- [ ] T002 Initialize backend Python project with uv: `uv init backend` and configure pyproject.toml
- [ ] T003 Create backend/src/ subdirectories: core/, models/, schemas/, services/, api/, utils/, workers/
- [ ] T004 Create backend/.env.example with DATABASE_URL, SECRET_KEY placeholders
- [ ] T005 Create docker-compose.yml for PostgreSQL service only
- [ ] T006 Create backend/requirements.txt with core dependencies:
  ```
  fastapi==0.109.0
  uvicorn[standard]==0.27.0
  sqlalchemy==2.0.25
  alembic==1.13.1
  psycopg2-binary==2.9.9
  pydantic==2.5.3
  pydantic-settings==2.1.0
  python-dotenv==1.0.0
  ```
- [ ] T007 Install backend dependencies with uv: `cd backend && uv pip install -r requirements.txt`
- [ ] T008 Create .gitignore for Python (.venv/, __pycache__/, *.pyc, .env, *.db)
- [ ] T009 Create backend/src/__init__.py (empty file to make it a package)

---

## Phase 2: Database Connection Setup

**Purpose**: Establish PostgreSQL connection with SQLAlchemy

**⚠️ GOAL**: Get FastAPI running and connected to PostgreSQL database

- [ ] T010 Create backend/src/core/__init__.py (empty)
- [ ] T011 Create backend/src/core/config.py with Pydantic Settings for DATABASE_URL, SECRET_KEY
- [ ] T012 Create backend/src/core/database.py with SQLAlchemy engine, SessionLocal, and Base
- [ ] T013 Create backend/src/core/database.py with get_db() dependency function for FastAPI
- [ ] T014 Initialize Alembic: `cd backend && alembic init alembic`
- [ ] T015 Configure alembic.ini with sqlalchemy.url pointing to DATABASE_URL
- [ ] T016 Update alembic/env.py to import Base from src.core.database and set target_metadata
- [ ] T017 Create backend/src/main.py with basic FastAPI app initialization
- [ ] T018 Add database startup event in main.py to test connection on app start
- [ ] T019 Add health check endpoint in main.py: GET /health with database ping
- [ ] T020 Create backend/.env file from .env.example with actual PostgreSQL connection string
- [ ] T021 Start PostgreSQL with docker-compose: `docker-compose up -d postgres`
- [ ] T022 Test database connection: `cd backend && uvicorn src.main:app --reload`
- [ ] T023 Verify health endpoint returns database connection status: `curl http://localhost:8000/health`

---

## Phase 3: Basic Models Setup (Optional - For Testing Connection)

**Purpose**: Create one simple model to verify database migrations work

- [ ] T024 Create backend/src/models/__init__.py (empty)
- [ ] T025 Create backend/src/models/emirate.py with Emirate enum (7 UAE emirates)
- [ ] T026 Create backend/src/models/user.py with basic User model (id, email, full_name, created_at)
- [ ] T027 Import models in backend/src/models/__init__.py
- [ ] T028 Create first Alembic migration: `cd backend && alembic revision --autogenerate -m "create users table"`
- [ ] T029 Review generated migration in alembic/versions/
- [ ] T030 Run migration: `cd backend && alembic upgrade head`
- [ ] T031 Verify tables created in PostgreSQL: `docker exec -it <postgres_container> psql -U postgres -d revenue_assurance -c "\dt"`
- [ ] T032 Test complete: FastAPI running + PostgreSQL connected + Tables created ✅

---

## Next Steps (After Basic Setup Complete)

Once you've completed T001-T032, you'll have:
- ✅ FastAPI application running on http://localhost:8000
- ✅ PostgreSQL database connected via SQLAlchemy
- ✅ Alembic migrations configured and working
- ✅ Basic models (User, Emirate) created and migrated
- ✅ Health check endpoint to verify database connection

**To continue with full implementation**, uncomment the remaining phases below or run `/speckit.implement` to start building user stories.

---

<!--
COMMENTED OUT: Full implementation phases
Uncomment these when ready to build APIs and features

## Phase 4: User Story 1 - Document Upload & AI Extraction (Priority: P1) 🎯 MVP

**Goal**: Enable operations users to upload violation documents (PDF/CSV/Excel) and automatically extract violation data using AI

**Independent Test**: Upload a sample PDF with 50 violations for Dubai emirate, verify all 50 records are extracted with correct fields and emirate association

### Implementation for User Story 1

- [ ] T034 [P] [US1] Create ViolationDocument model in backend/src/models/violation_document.py with processing status enum
- [ ] T035 [P] [US1] Create ViolationRecord model in backend/src/models/violation_record.py with validation status enum
- [ ] T036 [US1] Create Alembic migration for ViolationDocument and ViolationRecord tables with indexes
- [ ] T037 [US1] Run migration: `cd backend && alembic upgrade head`
- [ ] T038 [P] [US1] Create Pydantic schemas in backend/src/schemas/upload.py (UploadInitiate, UploadResponse, ChunkUpload)
- [ ] T039 [P] [US1] Create Pydantic schemas in backend/src/schemas/violation.py (ViolationCreate, ViolationResponse)
- [ ] T040 [P] [US1] Implement PDF text extraction utility in backend/src/utils/pdf_parser.py using PyMuPDF
- [ ] T041 [P] [US1] Implement OpenAI client wrapper in backend/src/utils/openai_client.py for structured data extraction
- [ ] T042 [US1] Implement UploadService in backend/src/services/upload_service.py with chunked upload support (tus protocol)
- [ ] T043 [US1] Implement ExtractionService in backend/src/services/extraction_service.py with PDF, CSV, Excel extraction logic
- [ ] T044 [US1] Setup Celery worker configuration in backend/src/workers/celery_app.py with Redis broker
- [ ] T045 [US1] Create extraction worker task in backend/src/workers/extraction_worker.py to process documents asynchronously
- [ ] T046 [US1] Implement upload router in backend/src/api/upload.py with POST /upload/initiate, PATCH /upload/{id}/chunk, POST /upload/{id}/complete
- [ ] T047 [US1] Add upload router to main FastAPI app in backend/src/main.py
- [ ] T048 [P] [US1] Create UploadPage component in frontend/src/pages/UploadPage.tsx with file picker and drag-drop
- [ ] T049 [P] [US1] Implement chunked upload with tus-js-client in frontend/src/components/upload/FileUploader.tsx
- [ ] T050 [P] [US1] Create upload progress component in frontend/src/components/upload/UploadProgress.tsx
- [ ] T051 [P] [US1] Create extraction status component in frontend/src/components/upload/ExtractionStatus.tsx
- [ ] T052 [US1] Integrate upload components into UploadPage with emirate selection
- [ ] T053 [US1] Add logging for upload and extraction events in backend services
- [ ] T054 [US1] Test complete upload flow: PDF upload → chunking → extraction → 50 records in database

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 6 - Emirate-Specific Data Isolation (Priority: P1)

**Goal**: Enforce strict data isolation between 7 emirates with role-based access control

**Independent Test**: Create violations for different emirates, verify operations users can only access their emirate's data, CXO users can access all

### Implementation for User Story 6

- [ ] T055 [P] [US6] Add emirate filtering to ViolationRecord queries in backend/src/services/validation_service.py
- [ ] T056 [P] [US6] Implement emirate access check middleware in backend/src/core/middleware.py
- [ ] T057 [US6] Update all API endpoints to enforce emirate-based filtering using require_emirate_access dependency
- [ ] T058 [US6] Add database indexes for (emirate, status) composite queries
- [ ] T059 [P] [US6] Create emirate selector component in frontend/src/components/common/EmirateSelector.tsx
- [ ] T060 [P] [US6] Add emirate filter to Zustand store in frontend/src/store/emirateStore.ts
- [ ] T061 [US6] Update all frontend API calls to include emirate parameter
- [ ] T062 [US6] Test data isolation: operations user for Dubai cannot access Sharjah violations
- [ ] T063 [US6] Test CXO access: CXO user can view and filter all emirates

**Checkpoint**: Data isolation is enforced across the system

---

## Phase 5: User Story 2 - Validation & Error Correction (Priority: P1)

**Goal**: Enable operations users to review extracted violations, correct errors, and mark as validated

**Independent Test**: Create 50 extracted violations with errors, operations user corrects them, verify changes are saved with audit trail

### Implementation for User Story 2

- [ ] T064 [P] [US2] Create ValidationChange model in backend/src/models/validation_change.py for audit trail
- [ ] T065 [US2] Create Alembic migration for ValidationChange table
- [ ] T066 [US2] Run migration: `cd backend && alembic upgrade head`
- [ ] T067 [P] [US2] Create Pydantic schemas in backend/src/schemas/validation.py (ViolationUpdate, ValidationChangeResponse)
- [ ] T068 [US2] Implement ValidationService in backend/src/services/validation_service.py with edit, validate, flag operations
- [ ] T069 [US2] Implement validation router in backend/src/api/validation.py with GET /violations, PATCH /violations/{id}, POST /violations/{id}/validate
- [ ] T070 [US2] Add validation router to main FastAPI app
- [ ] T071 [P] [US2] Create ValidationPage component in frontend/src/pages/ValidationPage.tsx
- [ ] T072 [P] [US2] Create validation queue table in frontend/src/components/validation/ValidationQueue.tsx with sorting by confidence score
- [ ] T073 [P] [US2] Create violation edit form in frontend/src/components/validation/ViolationEditForm.tsx with field-level editing
- [ ] T074 [P] [US2] Create confidence score indicator in frontend/src/components/validation/ConfidenceIndicator.tsx
- [ ] T075 [US2] Integrate validation components with API calls and state management
- [ ] T076 [US2] Add validation change logging in backend
- [ ] T077 [US2] Test validation workflow: edit violation → save → audit record created → mark validated

**Checkpoint**: Validation workflow is complete and independently functional

---

## Phase 6: User Story 3 - Approval Workflow (Priority: P2)

**Goal**: Enable approvers to review validated violations, approve/reject batches, and lock approved records

**Independent Test**: Submit 50 validated violations for approval, approver reviews and approves, verify records are locked

### Implementation for User Story 3

- [ ] T078 [P] [US3] Create ApprovalAction model in backend/src/models/approval_action.py for audit trail
- [ ] T079 [US3] Create Alembic migration for ApprovalAction table
- [ ] T080 [US3] Run migration: `cd backend && alembic upgrade head`
- [ ] T081 [P] [US3] Create Pydantic schemas in backend/src/schemas/approval.py (ApprovalRequest, ApprovalResponse)
- [ ] T082 [US3] Implement ApprovalService in backend/src/services/approval_service.py with submit, approve, reject batch operations
- [ ] T083 [US3] Implement approval router in backend/src/api/approval.py with POST /violations/batch/submit, POST /violations/batch/approve, POST /violations/batch/reject
- [ ] T084 [US3] Add approval router to main FastAPI app
- [ ] T085 [P] [US3] Create ApprovalPage component in frontend/src/pages/ApprovalPage.tsx
- [ ] T086 [P] [US3] Create approval queue table in frontend/src/components/approval/ApprovalQueue.tsx with batch selection
- [ ] T087 [P] [US3] Create violation detail modal in frontend/src/components/approval/ViolationDetailModal.tsx showing validation history
- [ ] T088 [P] [US3] Create batch approval controls in frontend/src/components/approval/BatchApprovalControls.tsx
- [ ] T089 [US3] Integrate approval components with API and implement record locking logic
- [ ] T090 [US3] Add approval action logging in backend
- [ ] T091 [US3] Test approval workflow: submit batch → approve → records locked → edit attempt blocked

**Checkpoint**: Approval workflow complete, all user stories 1-3 functional

---

## Phase 7: User Story 4 - Revenue Analytics Dashboard (Priority: P2)

**Goal**: Provide CXO users with interactive dashboards showing revenue analytics across all emirates

**Independent Test**: Create 10,000 approved violations across 7 emirates, verify dashboard shows correct totals, trends, and emirate comparisons

### Implementation for User Story 4

- [ ] T092 [P] [US4] Create AnalyticsSnapshot model in backend/src/models/analytics_snapshot.py for pre-aggregated data
- [ ] T093 [US4] Create Alembic migration for AnalyticsSnapshot table
- [ ] T094 [US4] Run migration: `cd backend && alembic upgrade head`
- [ ] T095 [P] [US4] Create Pydantic schemas in backend/src/schemas/analytics.py (RevenueAnalytics, TrendData, EmirateComparison)
- [ ] T096 [US4] Implement AnalyticsService in backend/src/services/analytics_service.py with revenue calculations, trend analysis, emirate comparisons
- [ ] T097 [US4] Implement analytics router in backend/src/api/analytics.py with GET /analytics/revenue, GET /analytics/trends, GET /analytics/emirate-comparison
- [ ] T098 [US4] Add analytics router to main FastAPI app
- [ ] T099 [P] [US4] Install chart library: `cd frontend && npm install recharts`
- [ ] T100 [P] [US4] Create DashboardPage component in frontend/src/pages/DashboardPage.tsx
- [ ] T101 [P] [US4] Create revenue summary cards in frontend/src/components/analytics/RevenueSummary.tsx
- [ ] T102 [P] [US4] Create trend line chart in frontend/src/components/analytics/TrendChart.tsx using Recharts
- [ ] T103 [P] [US4] Create emirate comparison bar chart in frontend/src/components/analytics/EmirateComparison.tsx
- [ ] T104 [P] [US4] Create date range filter in frontend/src/components/analytics/DateRangeFilter.tsx
- [ ] T105 [P] [US4] Create emirate filter in frontend/src/components/analytics/EmirateFilter.tsx
- [ ] T106 [US4] Integrate dashboard components with API calls and implement filtering logic
- [ ] T107 [US4] Optimize analytics queries with database indexes and caching
- [ ] T108 [US4] Test dashboard: load 100k records → dashboard renders in <3 seconds → filters work correctly

**Checkpoint**: Analytics dashboard complete and performant

---

## Phase 8: User Story 5 - User Management & Role Assignment (Priority: P3)

**Goal**: Enable admin users to create, manage users, and assign roles/emirates

**Independent Test**: Admin creates operations user for Sharjah, user logs in and can only access Sharjah data

### Implementation for User Story 5

- [ ] T109 [P] [US5] Create Pydantic schemas in backend/src/schemas/user.py (UserCreate, UserUpdate, UserListResponse)
- [ ] T110 [US5] Implement UserService in backend/src/services/user_service.py with CRUD operations and emirate assignment
- [ ] T111 [US5] Implement users router in backend/src/api/users.py with GET /users, POST /users, PATCH /users/{id}, DELETE /users/{id}
- [ ] T112 [US5] Add users router to main FastAPI app with Admin role requirement
- [ ] T113 [P] [US5] Create AdminPage component in frontend/src/pages/AdminPage.tsx
- [ ] T114 [P] [US5] Create user list table in frontend/src/components/admin/UserList.tsx with filtering
- [ ] T115 [P] [US5] Create user create/edit form in frontend/src/components/admin/UserForm.tsx with role and emirate selection
- [ ] T116 [P] [US5] Create user deactivation modal in frontend/src/components/admin/DeactivateUserModal.tsx
- [ ] T117 [US5] Integrate admin components with API calls
- [ ] T118 [US5] Test user management: create user → assign role/emirate → login as new user → verify access

**Checkpoint**: User management complete, all user stories implemented

---

## Phase 9: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T119 [P] Add Prometheus metrics in backend/src/core/middleware.py for request latency, throughput, errors
- [ ] T120 [P] Setup structured logging with python-json-logger in backend/src/core/logging.py
- [ ] T121 [P] Create error handling middleware in backend/src/core/middleware.py for consistent error responses
- [ ] T122 [P] Add request validation error handling with detailed messages
- [ ] T123 [P] Implement rate limiting middleware for API endpoints
- [ ] T124 [P] Add CORS configuration for production domains
- [ ] T125 [P] Create health check endpoint with database connectivity test
- [ ] T126 [P] Add API documentation with OpenAPI descriptions and examples
- [ ] T127 [P] Create frontend error boundary component in frontend/src/components/common/ErrorBoundary.tsx
- [ ] T128 [P] Add loading states and skeletons for all pages
- [ ] T129 [P] Implement toast notifications in frontend/src/components/common/Toast.tsx
- [ ] T130 [P] Add form validation with helpful error messages
- [ ] T131 [P] Create responsive layouts for mobile devices
- [ ] T132 [P] Add accessibility attributes (ARIA labels, keyboard navigation)
- [ ] T133 [P] Setup Dockerfile for backend with multi-stage build
- [ ] T134 [P] Setup Dockerfile for frontend with nginx
- [ ] T135 [P] Create Kubernetes manifests in infra/k8s/ for deployment
- [ ] T136 [P] Write README.md with setup instructions and architecture overview
- [ ] T137 [P] Create CONTRIBUTING.md with development guidelines
- [ ] T138 Run quickstart.md validation: follow all setup steps and verify system works end-to-end

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3-8)**: All depend on Foundational phase completion
  - US1 (Upload & Extraction) - Can start after Phase 2
  - US6 (Data Isolation) - Can start after Phase 2, enhances US1
  - US2 (Validation) - Depends on US1 (needs extracted violations)
  - US3 (Approval) - Depends on US2 (needs validated violations)
  - US4 (Analytics) - Depends on US3 (needs approved violations)
  - US5 (User Management) - Can start after Phase 2, independent of other stories
- **Polish (Phase 9)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 6 (P1)**: Can start after Foundational (Phase 2) - Enhances US1 but can be built in parallel
- **User Story 2 (P1)**: Depends on US1 (needs extracted violations to validate)
- **User Story 3 (P2)**: Depends on US2 (needs validated violations to approve)
- **User Story 4 (P2)**: Depends on US3 (needs approved violations for analytics)
- **User Story 5 (P3)**: Can start after Foundational (Phase 2) - Independent of other stories

### Within Each User Story

- Models before services
- Services before endpoints
- Backend endpoints before frontend components
- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- US1 and US6 can be developed in parallel after Phase 2
- US5 (User Management) can be developed in parallel with US1-US4
- All tasks within a story marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team members (respecting dependencies)

---

## Implementation Strategy

### MVP First (User Story 1 + 6 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1 (Upload & Extraction)
4. Complete Phase 4: User Story 6 (Data Isolation)
5. **STOP and VALIDATE**: Test upload and extraction with emirate isolation
6. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 + 6 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Add User Story 3 → Test independently → Deploy/Demo
5. Add User Story 4 → Test independently → Deploy/Demo
6. Add User Story 5 → Test independently → Deploy/Demo
7. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1 (Upload & Extraction)
   - Developer B: User Story 6 (Data Isolation) + User Story 5 (User Management)
   - Developer C: Prepare test data and documentation
3. After US1 + US6 complete:
   - Developer A: User Story 2 (Validation)
   - Developer B: User Story 4 (Analytics - can use mock data)
4. After US2 complete:
   - Developer A: User Story 3 (Approval)
5. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Use `uv` for Python package management: `uv pip install`, `uv pip sync`
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence

---

-->

---

## Task Summary (Current Scope: FastAPI + Database Setup Only)

**Active Tasks**: 32 tasks (T001-T032)

### Phase Breakdown:
- **Phase 1: Setup** (9 tasks) - Project structure, uv initialization, dependencies
- **Phase 2: Database Connection** (14 tasks) - SQLAlchemy, Alembic, FastAPI app, health check
- **Phase 3: Basic Models** (9 tasks) - User and Emirate models, first migration

**Estimated Timeline**: 1-2 days for complete setup

### What You'll Have After Completion:
1. ✅ Backend project initialized with `uv`
2. ✅ FastAPI application running
3. ✅ PostgreSQL database connected via SQLAlchemy
4. ✅ Alembic migrations configured
5. ✅ Basic models created and migrated
6. ✅ Health check endpoint working

### Commands to Execute (In Order):

```bash
# Phase 1: Setup
mkdir backend
cd backend
uv init
# ... follow tasks T001-T009

# Phase 2: Database
docker-compose up -d postgres
alembic init alembic
# ... follow tasks T010-T023

# Phase 3: Models
alembic revision --autogenerate -m "create users table"
alembic upgrade head
# ... follow tasks T024-T032

# Test
uvicorn src.main:app --reload
curl http://localhost:8000/health
```

**Full implementation tasks (138 total) are commented out above. Uncomment when ready to build features.**
