# TodoList 앱 - Database ERD (Entity Relationship Diagram)

## 1. Mermaid erDiagram

```mermaid
erDiagram
    USERS ||--o{ TASKS : owns
    
    USERS {
        int user_id PK "Primary Key - Unique identifier"
        string email UK "Unique email address for login"
        string password_hash "Hashed password (bcrypt)"
        timestamp created_at "Account creation timestamp"
    }
    
    TASKS {
        int task_id PK "Primary Key - Unique identifier"
        int user_id FK "Foreign Key - Task owner"
        string title "Task title (required, max 255 chars)"
        enum status "Status: TO_DO, DONE"
        timestamp completed_date "Actual completion timestamp (NULL if not done)"
        timestamp created_at "Task creation timestamp"
        timestamp updated_at "Last modification timestamp"
    }
```

## 2. Table Role Descriptions

| Table Name | Role Description |
|---|---|
| **USERS** | 사용자 계정 정보 및 인증 자격증명을 저장하는 테이블 (회원가입, 로그인) |
| **TASKS** | 사용자가 등록한 개별 할 일 항목 및 메타데이터를 저장하는 핵심 테이블 |

## 3. Column Definitions

### USERS Table
| Column | Type | Constraints | Role Description |
|---|---|---|---|
| `user_id` | INT | PRIMARY KEY, AUTO_INCREMENT | 각 사용자의 고유 식별자 |
| `email` | VARCHAR(254) | UNIQUE, NOT NULL | 회원가입/로그인 시 사용되는 고유 이메일 (RFC 5321 기준 최대 254자) |
| `password_hash` | VARCHAR(60) | NOT NULL | bcrypt로 암호화된 비밀번호 (bcrypt 해시는 고정 60자) |
| `created_at` | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 계정 생성 시간 (감시/감사용) |

**관련 PRD 기능:**
- US-01 (회원가입): email, password_hash로 계정 생성
- US-02 (로그인): email, password_hash로 인증, JWT 토큰 발급

---

### TASKS Table
| Column | Type | Constraints | Role Description |
|---|---|---|---|
| `task_id` | INT | PRIMARY KEY, AUTO_INCREMENT | 각 할 일의 고유 식별자 |
| `user_id` | INT | FOREIGN KEY → USERS(user_id), NOT NULL, ON DELETE CASCADE | 할 일 소유자 (사용자 삭제 시 관련 할 일도 자동 삭제됨) |
| `title` | VARCHAR(255) | NOT NULL | 할 일 제목 (필수, 최대 255자) |
| `status` | ENUM('TO_DO', 'DONE') | NOT NULL, DEFAULT 'TO_DO' | 할 일 상태: TO_DO(미완료) 또는 DONE(완료) |
| `completed_date` | TIMESTAMP | DEFAULT NULL | 할 일 완료 시간: 미완료 시 NULL, 완료 시 정확한 타임스탬프 저장 |
| `created_at` | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | 할 일 생성 시간 |
| `updated_at` | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 할 일 마지막 수정 시간 (상태 변경 시 자동 업데이트) |

**관련 PRD 기능:**
- US-03 (할 일 추가): title, created_at, user_id 저장
- US-04 (완료 체크): status, completed_date 업데이트
- US-05 (할 일 삭제): task_id로 DELETE (하드 삭제)
- US-06 (전체 목록 조회): WHERE user_id = ? AND status IN ('TO_DO', 'DONE')로 조회

---

## 4. Table Relationships and Rationale

### USERS → TASKS (1:Many)
- **관계 유형**: 한 명의 사용자가 많은 할 일을 소유
- **구현**: `TASKS.user_id` → `USERS.user_id` (Foreign Key)
- **필요한 이유**:
  1. 각 할 일은 반드시 한 명의 사용자에게 소속되어야 함 (US-06: 각 사용자는 자신의 할 일만 조회)
  2. 데이터 격리: 사용자 인증 후 `WHERE user_id = ?` 쿼리로 본인의 할 일만 조회 가능
  3. 감시/감사: 누가 언제 할 일을 생성했는지 추적
  4. 데이터 무결성: `ON DELETE CASCADE`로 사용자 삭제 시 관련 할 일도 자동 삭제

---

## 5. Data Type & Constraint Justification

### USERS.email: VARCHAR(254)
- **이유**: RFC 5321 이메일 표준에 따른 최대 길이는 254자
- **이전 설계 문제**: VARCHAR(100)은 길이 부족 (예: test+longaddress@subdomain.example.co.uk = 45자)
- **선택 근거**: 모든 유효한 이메일 주소 수용 가능

### USERS.password_hash: VARCHAR(60)
- **이유**: bcrypt 해시 결과는 항상 60자 (PRD 비기능 요구사항: bcrypt 최소 10 라운드)
- **예시**: `$2b$10$SlV...` (항상 60자)
- **이전 설계 문제**: VARCHAR(255)는 과도한 길이, 불필요한 저장소 낭비

### TASKS.status: ENUM('TO_DO', 'DONE')
- **이유**: PRD에서 "완료/미완료" 2가지 상태만 필요 (US-04 수락 기준)
- **이전 설계 문제**: ENUM('TO_DO', 'IN_PROGRESS', 'DONE') 3가지는 범위 외
- **선택 근거**: 간단하고 빠른 쿼리, 불필요한 상태 제거

### TASKS.completed_date: TIMESTAMP
- **이유**: 미완료 시 NULL, 완료 시 정확한 시간 기록 (US-04: "완료 시간이 기록되어 저장")
- **유형**: NULL 가능 (선택적)
- **예시**: 
  - 미완료: NULL
  - 완료: 2024-06-22 14:30:45

### TASKS.title: VARCHAR(255)
- **이유**: 일반적인 할 일 제목 길이 (트위터 280자, 트렐로 512자)
- **선택 근거**: 실용적인 길이, 대부분의 할 일 제목 수용 가능

### Foreign Key Constraints
| FK | Strategy | Reason |
|---|---|---|
| `TASKS.user_id → USERS.user_id` | ON DELETE CASCADE | 사용자 삭제 시 관련 할 일도 함께 삭제 (데이터 고아 방지) |

---

## 6. 기능별 필요한 컬럼 매핑

| 기능 | 필수 테이블 | 필수 컬럼 | 쿼리 예시 |
|---|---|---|---|
| **회원가입** | USERS | email, password_hash, created_at | `INSERT INTO USERS (email, password_hash) VALUES (?, ?)` |
| **로그인** | USERS | email, password_hash | `SELECT password_hash FROM USERS WHERE email = ?` |
| **할 일 추가** | TASKS | user_id, title, status, created_at | `INSERT INTO TASKS (user_id, title, status) VALUES (?, ?, 'TO_DO')` |
| **완료 체크** | TASKS | status, completed_date, updated_at | `UPDATE TASKS SET status='DONE', completed_date=NOW(), updated_at=NOW() WHERE task_id = ?` |
| **미완료 되돌리기** | TASKS | status, completed_date, updated_at | `UPDATE TASKS SET status='TO_DO', completed_date=NULL, updated_at=NOW() WHERE task_id = ?` |
| **할 일 삭제** | TASKS | task_id | `DELETE FROM TASKS WHERE task_id = ? AND user_id = ?` |
| **전체 목록 조회** | TASKS | user_id, title, status, created_at | `SELECT * FROM TASKS WHERE user_id = ? ORDER BY created_at DESC` |

---

## 7. 범위 외 기능 제외 사항

다음 기능들은 **PRD에서 "범위 외"로 명시**되었으므로 현재 ERD에서 제외됨:

### 제외된 테이블 (이전 버전에서 제거됨)
| 테이블 | 원래 용도 | 제외 사유 |
|---|---|---|
| CATEGORIES | 할 일 분류 | PRD 섹션 6: "태그 및 카테고리" 범위 외 |
| TAGS | 라벨 지정 | PRD 섹션 6: "태그 및 카테고리" 범위 외 |
| TASK_CATEGORIES | 다대다 관계 | PRD 섹션 6: "태그 및 카테고리" 범위 외 |
| TASK_TAGS | 다대다 관계 | PRD 섹션 6: "태그 및 카테고리" 범위 외 |
| TASK_COMMENTS | 협업 기능 | PRD 섹션 6: "팀 공유 및 협업" 범위 외 |
| SUBTASKS | 계층적 작업 | PRD 섹션 6: "할 일 상세 페이지" 범위 외 |

### 제외된 필드 (이전 버전에서 제거됨)
| 필드 | 원래 용도 | 제외 사유 |
|---|---|---|
| USERS.username | 대체 로그인 ID | PRD: "이메일과 비밀번호로 로그인" (username 기반 로그인 미지원) |
| USERS.is_active | 계정 활성화/비활성화 | PRD 기능 요구사항에 미포함 |
| USERS.last_login_at | 마지막 로그인 시간 | PRD 기능 요구사항에 미포함 |
| TASKS.description | 할 일 상세 설명 | PRD 섹션 6: "할 일 상세 페이지" 범위 외 |
| TASKS.priority | 우선순위 | PRD 섹션 6: "우선순위 및 기한" 범위 외 |
| TASKS.due_date | 마감 날짜 | PRD 섹션 6: "우선순위 및 기한" 범위 외 |
| TASKS.assigned_to_user_id | 다른 사용자에게 할 일 할당 | PRD 섹션 6: "팀 공유 및 협업" 범위 외 |
| TASKS.is_deleted | 소프트 삭제 플래그 | PRD US-05: "복구 불가능" → 하드 삭제 사용 |

---

## 8. 설계 결정 사항

### 정규화 수준
- **3NF (Third Normal Form) 충족**
  - 각 테이블은 단일 책임 원칙 준수
  - 이행 종속성 제거
  - 모든 비키 속성이 후보 키에 함수 종속

### Cascade Delete 정책
- `ON DELETE CASCADE`: USERS 삭제 시 관련 TASKS 자동 삭제
- **이유**: 고아 레코드 방지, 데이터 일관성 보장

### 하드 삭제 vs 소프트 삭제
- **선택: 하드 삭제** (즉시 DELETE 쿼리)
- **이유**: PRD US-05 수락 기준 "삭제된 할 일은 복구 불가능"
- **향후 변경**: 복구 기능 추가 시 `is_deleted` 필드와 `ON DELETE SET NULL` 적용 가능

### Auto-Increment Primary Key vs UUID
- **선택: Auto-Increment (INT)**
- **이유**: 
  1. Vercel 배포 환경에서 간단하고 빠른 성능
  2. PostgreSQL의 SERIAL 타입으로 자동 구현
  3. 단일 서버 환경에서 충분한 ID 공간 (INT MAX: 약 21억)

---

## 9. 향후 확장 로드맵

현재 범위 외 기능 추가 시 필요한 스키마:

### V2: 카테고리/태그 추가
```sql
-- 테이블 추가
CREATE TABLE CATEGORIES (category_id, user_id, name, ...);
CREATE TABLE TASK_CATEGORIES (task_id, category_id, ...);

-- TASKS 테이블 업그레이드
-- (현재: 필드 추가 불필요)
```

### V3: 협업 기능 추가
```sql
-- 테이블 추가
CREATE TABLE TASK_COMMENTS (comment_id, task_id, user_id, ...);
CREATE TABLE TASK_ASSIGNMENTS (task_id, assigned_to_user_id, ...);
```

### V4: 계층적 작업 추가
```sql
-- 테이블 추가
CREATE TABLE SUBTASKS (subtask_id, task_id, ...);

-- TASKS 테이블 업그레이드
ALTER TABLE TASKS ADD COLUMN priority ENUM('HIGH', 'MEDIUM', 'LOW');
ALTER TABLE TASKS ADD COLUMN due_date DATE;
ALTER TABLE TASKS MODIFY status ENUM('TO_DO', 'IN_PROGRESS', 'DONE');
```

---

## 10. 검토 결과 요약

| 항목 | 상태 | 설명 |
|---|---|---|
| **PRD 핵심 기능 지원** | ✅ 완벽 | 회원가입, 로그인, CRUD 모두 지원 |
| **범위 외 기능 제외** | ✅ 완료 | 6개 불필요 테이블, 8개 불필요 필드 제거 |
| **데이터 타입 정확성** | ✅ 개선 | email VARCHAR(254), password_hash VARCHAR(60) |
| **제약조건 적절성** | ✅ 양호 | ON DELETE CASCADE, NOT NULL 등 명확히 정의 |
| **정규화 수준** | ✅ 3NF | 이행 종속성 제거, 데이터 무결성 보장 |

**최종 결론**: 현재 ERD는 **PRD의 모든 요구사항을 정확히 반영**하며, 불필요한 요소를 제거하여 **최소 설계 원칙**을 준수합니다.

