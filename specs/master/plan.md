# Implementation Plan: UAE Parking Violations Revenue Assessment System

**Branch**: `001-revenue-assessment-system` | **Date**: 2025-10-25 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-revenue-assessment-system/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

Build a web-based revenue collection assessment system for parking violations across UAE's seven emirates. The system enables operations users to upload violation documents (PDF, CSV, Excel) which are processed through AI agents for automated data extraction. Extracted data flows through validation and approval workflows before becoming available for CXO analytics dashboards. The system enforces strict emirate-based data isolation with role-based access control (Admin, Operations, Approver, CXO). Technical approach uses a modern web stack with Python backend for AI processing, PostgreSQL for data storage, and React frontend for user interfaces.

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: Python 3.11 (backend), TypeScript 5.x (frontend)  
**Primary Dependencies**: FastAPI (backend API), React 18 (frontend), PostgreSQL 15 (database), PyMuPDF + OpenAI API (document extraction), Zustand (state management)  
**Storage**: PostgreSQL 15 (structured data), S3-compatible object storage (uploaded documents)  
**Testing**: pytest (backend), Jest + React Testing Library (frontend), Playwright (E2E)  
**Target Platform**: Linux server (Docker containers), modern web browsers (Chrome, Firefox, Safari, Edge)
**Project Type**: web - full-stack web application with separate backend and frontend  
**Performance Goals**: 1000 req/s per instance, AI extraction <5 min for 50-page PDF, dashboard load <3s for 100k records  
**Constraints**: <200ms p95 API response time, <500ms p95 for write operations, <50ms p95 database queries, 80% test coverage minimum  
**Scale/Scope**: ~100 concurrent users, 7 emirates, 100k+ violation records/year, support PDF/CSV/Excel uploads up to 100MB

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### I. Code Quality Standards ✅
- **Readability First**: Use clear naming for entities (ViolationRecord, EmirateEnum, ValidationChange)
- **Single Responsibility**: Separate concerns (upload service, extraction service, validation service, approval service)
- **Type Safety**: Python type hints for all functions, TypeScript strict mode for frontend
- **Documentation**: API endpoints documented with OpenAPI, complex AI logic documented inline
- **Linting**: Black + Ruff (Python), ESLint + Prettier (TypeScript)

### II. Testing Discipline (NON-NEGOTIABLE) ✅
- **Test-First Development**: Write tests before implementation for all user stories
- **Test Coverage**: Target 80% minimum, critical paths (extraction, validation, approval) require 100%
- **Test Pyramid**: Unit tests for business logic, integration tests for API endpoints, contract tests for all APIs, E2E tests for critical workflows
- **Contract Testing**: All REST endpoints have contract tests verifying request/response schemas

### III. Consistency & Maintainability ✅
- **Naming Conventions**: PEP 8 (Python), camelCase (TypeScript), RESTful API patterns
- **Project Structure**: Standard web app structure (backend/, frontend/, tests/)
- **Error Handling**: Consistent error responses with status codes, user-friendly messages, detailed logging
- **Configuration**: Environment variables for all config (database URLs, storage credentials, AI API keys)
- **Dependency Management**: requirements.txt with pinned versions (Python), package-lock.json (Node.js)

### IV. Security Requirements ✅
- **Input Validation**: All file uploads validated (format, size, malware scan), all API inputs sanitized
- **Authentication & Authorization**: JWT-based auth, role-based access control, emirate-based data isolation
- **Secrets Management**: No secrets in code, use environment variables or secret management service
- **Dependency Scanning**: Automated vulnerability scanning in CI/CD pipeline
- **Audit Logging**: All security events logged (login, access denials, data modifications, approvals)
- **Data Protection**: Uploaded documents encrypted at rest, HTTPS for all communication

### V. Performance Benchmarks ✅
- **Response Time**: API endpoints <200ms p95 (reads), <500ms p95 (writes)
- **Throughput**: 1000 req/s per instance target
- **Resource Limits**: Backend containers 512MB memory, 1 CPU core default
- **Monitoring**: Prometheus metrics for latency, throughput, errors; Grafana dashboards
- **Performance Testing**: Load tests before releases, <10% regression tolerance
- **Database Queries**: All queries indexed, no N+1 queries, <50ms p95 query time

### Gate Status: ✅ PASS

**Justification**: System follows all constitution principles. Web architecture is standard and justified by requirements (document upload, AI processing, dashboards). No complexity violations detected.

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```text
backend/
├── src/
│   ├── models/              # SQLAlchemy models (User, ViolationRecord, etc.)
│   ├── schemas/             # Pydantic schemas for API validation
│   ├── services/            # Business logic (extraction, validation, approval)
│   ├── api/                 # FastAPI routers and endpoints
│   │   ├── auth.py
│   │   ├── upload.py
│   │   ├── validation.py
│   │   ├── approval.py
│   │   ├── analytics.py
│   │   └── users.py
│   ├── core/                # Configuration, security, database
│   └── utils/               # Helper functions
├── tests/
│   ├── contract/            # API contract tests
│   ├── integration/         # Integration tests
│   └── unit/                # Unit tests
├── alembic/                 # Database migrations
├── requirements.txt
└── Dockerfile

frontend/
├── src/
│   ├── components/          # Reusable React components
│   │   ├── common/          # Buttons, inputs, modals
│   │   ├── upload/          # Document upload components
│   │   ├── validation/      # Validation queue components
│   │   ├── approval/        # Approval workflow components
│   │   ├── analytics/       # Dashboard and chart components
│   │   └── admin/           # User management components
│   ├── pages/               # Page-level components
│   │   ├── LoginPage.tsx
│   │   ├── UploadPage.tsx
│   │   ├── ValidationPage.tsx
│   │   ├── ApprovalPage.tsx
│   │   ├── DashboardPage.tsx
│   │   └── AdminPage.tsx
│   ├── services/            # API client services
│   ├── hooks/               # Custom React hooks
│   ├── store/               # State management (Redux/Zustand)
│   ├── types/               # TypeScript type definitions
│   └── utils/               # Helper functions
├── tests/
│   ├── unit/                # Component unit tests
│   └── e2e/                 # Playwright E2E tests
├── package.json
└── Dockerfile

infra/
├── docker-compose.yml       # Local development setup
└── k8s/                     # Kubernetes manifests (if needed)
```

**Structure Decision**: Web application structure selected based on requirements for document upload UI, validation interfaces, approval workflows, and analytics dashboards. Backend handles AI processing, business logic, and data persistence. Frontend provides user interfaces for all four user roles (Admin, Operations, Approver, CXO). Separation enables independent scaling and deployment of frontend/backend services.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
