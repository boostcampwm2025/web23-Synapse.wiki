# [BE] 도메인 기반 데이터 모델링: Super-Sub Type 패턴과 DB 레벨 정합성 최적화

## 1. 문제 정의 (Problem Definition)

PSI 플랫폼에서 '문서(Document)'는 포트폴리오, 자기소개서 등 다양한 형태를 가집니다. 이 도메인을 설계하고 운영하면서 다음과 같은 **데이터 정합성 및 성능 문제**가 발생했습니다.

1. **고아 데이터(Orphaned Record) 발생:** 사용자가 자기소개서를 삭제할 때, 해당 문서에 포함된 질문-답변(Q&A) 데이터가 DB에 남아서 용량을 차지하고 통계 수치를 왜곡하는 현상.
2. **삭제 성능 저하:** TypeORM의 기본 `remove()` 메서드를 사용할 경우, 관계된 모든 엔티티를 메모리에 로드(Select)한 후 하나씩 삭제(Delete) 쿼리를 날리기 때문에 데이터가 많아질수록 I/O 오버헤드가 기하급수적으로 증가함.
3. **코드 중복 및 확장성 부족:** 포트폴리오와 자기소개서가 공통으로 갖는 속성(제목, 생성일, 유저 ID 등)이 각 테이블에 파편화되어 있어, '전체 문서 목록 조회' 등의 기능을 구현할 때 복잡한 `UNION` 쿼리가 필요함.

## 2. AS-IS vs TO-BE 분석

| 구분 | AS-IS (기존 문제점) | TO-BE (해결 전략) |
| :--- | :--- | :--- |
| **데이터 무결성** | 고아(Orphaned) 레코드 발생 | **DB Level Cascade**<br>(강력한 참조 무결성 보장) |
| **삭제 성능** | **O(N)** (App 레벨 순차 삭제) | **O(1)** (DB 엔진 레벨 일괄 삭제) |
| **도메인 구조** | 중복 필드 산재 (비효율적) | **Super-Sub Type**<br>(공통/개별 속성 정규화) |
| **유지보수** | 관계 추가 시 삭제 로직 수정 필요 | **자동 관리** (설정만 하면 끝) |

## 3. 원인 분석 (Root Cause Analysis)

* **물리적 제약 조건의 부재:** 애플리케이션 레벨의 로직에만 의존하여 연관 데이터를 삭제하려 했으나, 예외 상황(서버 다운, 트랜잭션 실패 등)에서 정합성이 깨짐.
* **ORM 추상화의 함정:** TypeORM은 객체 지향적인 편리함을 제공하지만, 대량의 관계형 데이터를 처리할 때는 실제 SQL의 `ON DELETE CASCADE` 기능을 활용하지 못하면 성능 병목이 발생함.
* **잘못된 상속 전략:** 단순 테이블 분리 전략은 데이터 무결성을 유지하기 위한 조인 비용과 코드 복잡도를 높이는 원인이 됨.

## 4. 시도 및 대안 (Attempts & Alternatives)

### 대안 1: Soft Delete (소프트 딜리트) 적용

* **장점:** 데이터를 실제로 지우지 않아 복구가 쉬움.
* **단점/Trade-off:** 모든 조회 쿼리에 `deleted_at IS NULL` 조건을 붙여야 하므로 인덱스 효율이 떨어지고, 고아 데이터 문제는 여전히 해결되지 않음.

### 대안 2: 애플리케이션 레벨 수동 연쇄 삭제

* **장점:** 삭제 로직을 코드로 상세히 제어 가능.
* **단점/Trade-off:** 삭제 순서를 엔지니어가 수동으로 맞춰야 하며(예: 답변 삭제 -> 질문 삭제 -> 문서 삭제), 테이블이 추가될 때마다 삭제 로직을 수정해야 하므로 휴먼 에러 가능성이 높음.

## 5. 최종 해결 (Final Solution)

### 5.1. Super-Sub Type 패턴 (Table-per-type) 도입

공통 속성을 가진 `Document`를 부모로, 세부 필드를 가진 `Portfolio`, `CoverLetter`를 자식으로 분리하여 **논리적 상속 구조**를 구축했습니다.

* **Document (부모):** `id`, `title`, `user_id`, `type`, `created_at` 등 공통 메타데이터 관리.
* **Portfolio/CoverLetter (자식):** 각 문서 타입에 특화된 세부 필드(예: 자기소개서의 문항 세트) 관리. 부모 테이블의 `id`를 FK이자 PK로 공유.

### 5.2. DB 엔진 위임: `ON DELETE CASCADE` 전략

삭제 로직의 신뢰성과 성능을 위해 **데이터베이스 엔진 수준의 제약 조건**을 활용했습니다.

```typescript
// packages/backend/src/document/entities/cover-letter-question-answer.entity.ts
@Entity()
export class CoverLetterQnA {
  @ManyToOne(() => CoverLetter, (cl) => cl.qnas, {
    onDelete: 'CASCADE', // DB 레벨의 종속 삭제 활성화
  })
  coverLetter: CoverLetter;
}

```

* **동작 방식:** 부모 문서(Document)를 삭제하는 단 하나의 쿼리만 날리면, MySQL 엔진이 즉시 연관된 모든 포트폴리오 내용, 자기소개서 문항, 면접 기록 등을 **원자적(Atomic)**으로 일괄 삭제합니다.
* **성능 이점:** 엔티티 로딩 없이 한 번의 트랜잭션 내에서 물리적으로 처리되므로, ORM 방식 대비 삭제 속도가 약 5~10배 향상되었습니다.

### 5.3. 트랜잭션을 통한 생성/수정의 원자성 확보 (`document.service.ts`)

부모와 자식 테이블에 데이터가 동시에 들어가야 하므로, `DataSource.transaction`을 사용하여 '전부 성공하거나 전부 실패'하도록 보장했습니다.

## 6. 교훈 (Lessons Learned)

* **적재적소의 로직 배치:** 모든 로직을 TypeScript 코드로 해결하려 하기보다, 데이터 무결성과 성능이 직결된 삭제 로직은 **DB 레이어(Foreign Key Constraints)**에 맡기는 것이 훨씬 견고합니다.
* **추상화 비용의 인식:** ORM이 제공하는 편리함 이면의 쿼리 수행 과정을 이해하고, 대량 처리 시에는 Raw Query나 DB 고유 기능을 섞어 쓰는 유연함이 필요함을 배웠습니다.
* **정규화와 성능의 균형:** 상속 구조는 설계를 깔끔하게 만들지만 조인 비용을 발생시킵니다. 하지만 우리 도메인에서는 '데이터 무결성'과 '삭제 편의성'의 가치가 더 높았기에 이 설계를 선택한 것은 올바른 트레이드오프였습니다.

---

## 📚 참고 자료 (References)

### 1. 관련 소스 코드

* `packages/backend/src/document/entities/document.entity.ts`: 공통 문서 구조 정의.
* `packages/backend/src/document/entities/cover-letter.entity.ts`: 자기소개서 특화 구조 및 관계 정의.
* `packages/backend/src/document/document.service.ts`: 트랜잭션 기반의 CRUD 로직.

### 2. 기술적 배경지식

* **Class Table Inheritance (CTI):** 객체의 상속 구조를 관계형 DB 테이블로 매핑하는 설계 패턴.
* **Referential Integrity (참조 무결성):** 외래 키 제약 조건을 통해 데이터 간의 관계를 강제로 일관되게 유지하는 성질.
* **TypeORM Relations:** `onDelete: 'CASCADE'` 옵션과 물리적 DDL 생성의 상관관계 이해.

