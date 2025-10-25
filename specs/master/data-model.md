# Data Model: UAE Parking Violations Revenue Assessment System

## Core Entities

### 1. User
- `id` (UUID, PK), `email` (String, UNIQUE), `password_hash`, `full_name`, `role` (ADMIN/OPERATIONS/APPROVER/CXO)
- `is_active` (Boolean), `created_at`, `last_login_at`
- Relationships: Many-to-Many with Emirate via UserEmirateAssignment
- Indexes: email, role, is_active

### 2. UserEmirateAssignment
- `user_id` (FK User), `emirate` (Enum), `assigned_at`
- Unique constraint: (user_id, emirate)

### 3. Emirate (Enum)
- Values: ABU_DHABI, DUBAI, SHARJAH, AJMAN, UMM_AL_QUWAIN, RAS_AL_KHAIMAH, FUJAIRAH

### 4. ViolationDocument
- `id` (UUID, PK), `file_name`, `file_type` (PDF/CSV/EXCEL), `file_size_bytes`, `storage_path`
- `emirate`, `uploaded_by` (FK User), `uploaded_at`
- `processing_status` (PENDING/PROCESSING/COMPLETED/FAILED), `total_records_extracted`
- Indexes: (emirate, processing_status), uploaded_at

### 5. ViolationRecord
- `id` (UUID, PK), `violation_number`, `emirate`, `violation_date`, `location`
- `vehicle_plate_number`, `fine_amount` (Decimal), `violator_name`, `violator_contact`
- `extraction_confidence_score` (0.00-1.00), `validation_status` (EXTRACTED/VALIDATED/APPROVED/REJECTED)
- `source_document_id` (FK), `validated_by` (FK User), `approved_by` (FK User)
- Unique: (emirate, violation_number, violation_date)
- Indexes: (emirate, validation_status), (emirate, violation_date)

### 6. ValidationChange (Audit)
- `violation_record_id` (FK), `field_name`, `old_value`, `new_value`, `change_reason`
- `changed_by` (FK User), `changed_at`
- Index: (violation_record_id, changed_at)

### 7. ApprovalAction (Audit)
- `violation_record_id` (FK), `action_type` (SUBMITTED/APPROVED/REJECTED), `batch_id`
- `performed_by` (FK User), `performed_at`, `notes`
- Index: (batch_id, performed_at)

### 8. AnalyticsSnapshot (Pre-aggregated)
- `snapshot_date`, `emirate`, `total_violations`, `total_revenue`, `approval_rate`
- Index: (emirate, snapshot_date)

## State Transitions

**ViolationDocument**: PENDING → PROCESSING → COMPLETED/FAILED

**ViolationRecord**: EXTRACTED → VALIDATED → APPROVED/REJECTED
