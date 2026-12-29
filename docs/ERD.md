# ERD (v0.5)

PRD(`부품관리시스템_PRD.md`) v0.5 기준 데이터 모델.

v0.5에서는 클라이언트 QnA에 따라 **반품 처리 단위를 RO에서 부품으로 변경**했다(§11-11). 반품 상태를
`Part.status`에만 저장하고, `RepairOrder.incoming_status`는 전 단계가 Part 집계 파생값이 된다.

v0.4에서는 `공통기능_PRD.md`(로그인·지점·엔지니어 등록)와 `지점재고공유_PRD.md`(장기재고 공유)를
반영해 `ORGANIZATION`, `STOCK` 엔티티를 추가하고, 여러 지점이 하나의 시스템을 공용으로 쓰는 구조에 맞춰
`REPAIR_ORDER`/`ENGINEER`에 소속 지점을 연결했다 (부품관리시스템_PRD.md §11-15 후속 작업).
DB 스키마는 세 PRD 전체가 공유하는 하나의 스키마라, ERD 문서도 이 파일 하나로 통합 관리한다
(API 명세는 도메인별로 `부품관리시스템_API명세.md`, `재고공유_API명세.md`, `공통기능_API명세.md`로 분리).

```mermaid
erDiagram
    ORGANIZATION ||--o{ REPAIR_ORDER : "소속"
    ORGANIZATION ||--o{ ENGINEER : "소속"
    ORGANIZATION ||--o{ STOCK : "보유"
    ORGANIZATION ||--o{ STOCK_CLAIM_LOG : "조달해줌(source_org_id)"
    ENGINEER ||--o{ REPAIR_ORDER : "담당"
    REPAIR_ORDER ||--o{ PART : "포함"
    PART ||--o{ STOCK_CLAIM_LOG : "조달 이력"

    ORGANIZATION {
        bigint id PK
        varchar name UK "지점명, 로그인 드롭다운 식별자 (공통기능_PRD.md NFR-02)"
        varchar password "지점 공용 계정 비밀번호, 평문 저장 금지·해시로 저장 (공통기능_PRD.md NFR-01)"
        varchar phone "부트스트랩 직후엔 nullable, 지점이 설정 화면에서 직접 입력 (COM-05)"
        varchar address "위와 동일, 입력 시 자동 지오코딩"
        decimal latitude "address 지오코딩 결과, 거리순 정렬용 (지점재고공유_PRD.md INV-07)"
        decimal longitude "address 지오코딩 결과, 거리순 정렬용"
    }

    ENGINEER {
        bigint id PK
        bigint org_id FK "소속 지점 (공통기능_PRD.md COM-06)"
        varchar name
        varchar phone
        boolean is_active "비활성화된 엔지니어는 새 RO 배정 선택지에서 제외, 과거 RO는 유지 (COM-08)"
    }

    REPAIR_ORDER {
        bigint id PK
        bigint org_id FK "이 RO를 접수한 지점, 로그인 세션 기준으로 자동 지정"
        varchar ro_number UK "기존 전산(GSW) RO번호 그대로 사용 (지점 내에서 유일, 전역 유일 아님 — §11-16 확인 필요)"
        varchar vehicle_number
        varchar customer_name
        varchar customer_phone
        bigint engineer_id FK
        varchar incoming_status "ORDERED / RECEIVED / AWAITING_RETURN / RETURNED, 전부 Part.status 집계 파생값 (§11-1)"
        date received_date "부품 입고일 (D+0), RO 전체 부품 도착 시점 = MAX(Part.received_date)"
        date appointment_date "1차 작업 예정일, 최초 예약"
        date rebooking_date "2차 작업 예정일(재예약일), 최대 1회, nullable"
        boolean is_checked_in "차량입고 여부, 유효 작업 예정일(rebooking_date 있으면 그것, 없으면 appointment_date) + 2일 경과 후 판단 (FR-08)"
        date notified_date "안내 최초 발송일, 수동 발송 (FR-06)"
        date renotified_date "안내 자동 재전송일, notified_date 기준 영업일 3일 후 자동 (FR-06-2)"
        date no_show_notified_date "엔지니어 노쇼 알림 발송일, 중복 발송 방지용 (FR-08), nullable"
    }

    PART {
        bigint id PK
        bigint repair_order_id FK
        varchar part_number
        varchar part_name
        varchar status "ORDERED / RECEIVED / AWAITING_RETURN / RETURNED, 부품 단위 반품 (§11-11)"
        date received_date "이 부품이 실제 도착한 날, RO 상세 화면에 부품별로 표시 (§11-10)"
    }

    STOCK {
        bigint id PK
        bigint org_id FK "재고를 보유한 지점 (지점재고공유_PRD.md INV-01)"
        varchar part_number
        varchar part_name
        int quantity "0이 되어도 삭제하지 않고 유지, [전체 검색] 결과에서만 제외 (지점재고공유_PRD.md §11 확정)"
    }

    STOCK_CLAIM_LOG {
        bigint id PK
        bigint part_id FK "재고를 조달받은 Part (재고공유_API명세.md claim-stock)"
        bigint source_org_id FK "재고를 내준 지점. Stock 행이 나중에 삭제돼도 이력이 남도록 stock_id가 아닌 org_id를 직접 저장"
        date claimed_at "조달 확정 시각"
    }
```

## 공통 컬럼

- 모든 엔티티는 `created_at`(생성 시각), `updated_at`(마지막 수정 시각)을 공통으로 가진다 (`BaseEntity`, JPA Auditing으로
  자동 기록). 다이어그램에는 반복을 피하려고 생략했다
- 적용 시점: `Organization`부터 적용(#14), 기존 엔티티(`Engineer`, `RepairOrder`, `Part`)는 각 도메인 작업 이슈에서 함께 적용

## 상태 전이 요약

### Part.status (4단계)

`ORDERED → RECEIVED → AWAITING_RETURN → RETURNED`

- `ORDERED`: RO 접수(FR-01) 시 부품 목록과 함께 생성되는 기본값. 접수 즉시 모비스에 주문 처리된 것으로 간주하며, "미주문" 같은 별도 대기 상태는 두지 않는다 (§11-14 확정)
- `RECEIVED`: 개별 부품이 실제 도착했을 때 그 Part만 전환 (부품마다 도착 시점이 다름, FR-03)
- `AWAITING_RETURN`: 두 경로로 전환된다 (§11-11)
  - 전체 반품: ①안내 재전송 후 영업일 3일 무응답 ②재예약 연락두절 ③2차 작업 예정일 노쇼 재발 시 RO의 모든 Part를 일괄 전환, 이미 `RETURNED`인 Part는 제외 (FR-07, FR-09)
  - 부분 반품: 직원이 남은 Part만 골라 전환, 고객 알림 없음 (FR-14-1)
- `RETURNED`: 반품이 끝난 Part에 완료 체크 (FR-14). 실제 반품 신청은 GSW 등 외부 시스템에서 처리하고, 이 시스템은 완료 체크만 받는다 (§11-2)
- API 레벨에서 전이 순서를 강제 검증하지 않는다 (1인 운영 내부 도구, 부품관리시스템_API명세.md 참고). 반품완료를 되돌리는 기능은 화면에서 제공하지 않는다

### RepairOrder.incoming_status (Part.status 집계 파생값)

위에서부터 먼저 맞는 조건을 적용한다 (§11-1).

1. 모든 Part가 `RETURNED` → `RETURNED`
2. 모든 Part가 `AWAITING_RETURN` 또는 `RETURNED` → `AWAITING_RETURN`
3. 반품 대상이 아닌 Part 중 하나라도 `ORDERED` → `ORDERED`
4. 그 외 → `RECEIVED`

- 예: 부품 3개 중 2개 `RECEIVED`, 1개 `AWAITING_RETURN`이면 RO는 `RECEIVED`. 부분 반품 여부는 RO 값으로 드러나지 않으므로 Part를 직접 확인한다
- Part가 바뀔 때마다 다시 계산해 저장한다 (목록·배치 조회용)

### 기타 필드

- `is_checked_in`: 유효 작업 예정일(`rebooking_date`가 있으면 그것, 없으면 `appointment_date`) + 2일 경과 시점에 배치가 확인. `false`면 노쇼 → 엔지니어 알림 (FR-08)
- `rebooking_date`가 이미 있는 상태(재예약 1회 소진)에서 다시 노쇼/연락두절 발생 시 더 이상 재예약 유도 없이 모든 Part를 `AWAITING_RETURN` 전환 (FR-09, FR-10)
- `renotified_date`: `notified_date`이 있는 상태에서 영업일 3일 경과 & 예약 없음(`appointment_date` 미등록) 조건이면 배치가 이 값을 채우며 안내를 재전송 (FR-06-2). 이후 다시 영업일 3일이 지나도 예약이 없으면 모든 Part를 `AWAITING_RETURN` 전환 (FR-07, §11-12 최종 대기기간 확인 필요)
- `no_show_notified_date`: 배치가 노쇼 알림을 보낼 때 기록한다. 이 값이 없거나 유효 작업 예정일보다 이전일 때만 알림을 보내, 작업 예정일마다 한 번만 나가게 한다 (FR-08, v0.5 신규)

### Organization (지점) — 여러 도메인이 공유하는 마스터 테이블

- `Organization`는 로그인(공통기능_PRD.md), RO/엔지니어 소속(부품관리시스템_PRD.md §11-15), 재고 보유(지점재고공유_PRD.md)에서 모두 참조하는 공용 엔티티다. 어느 한 도메인 소속이 아니라 별도 문서(공통기능_PRD.md)에서 정의를 주도한다
- `name`, `password`는 부트스트랩 시점(운영자가 백엔드에서 직접 등록, 공통기능_PRD.md COM-01)에 채워지고, `phone`/`address`/`latitude`/`longitude`는 그 이후 지점이 로그인해서 설정 화면에서 직접 채운다 (COM-05). 따라서 부트스트랩 직후엔 `phone`/`address`가 비어있을 수 있음
- `latitude`/`longitude`는 `address` 저장 시 지오코딩 API로 자동 계산되는 파생 데이터다. 주소 자체(사람이 읽는 용도)와 좌표(거리 계산용 숫자)를 별도 컬럼으로 둔다 — 문자열끼리는 거리 계산이 안 되기 때문

### Stock (지점재고공유)

- `Stock.org_id`는 이 재고를 등록한(보유한) 지점이다. `[내 지점 재고]` 탭은 `org_id = 로그인한 지점`으로 필터링, `[전체 검색]` 탭은 전체 지점 대상으로 검색한다 (지점재고공유_PRD.md §6)
- `quantity = 0`이 되어도 로우를 삭제하지 않는다. 검색 결과 노출 여부만 애플리케이션 레벨에서 `quantity > 0` 조건으로 필터링한다

### StockClaimLog (재고 조달 이력)

- `claim-stock` API(재고공유_API명세.md) 호출 시 `Stock.quantity`를 차감하는 것과 별개로, "어느 RO의 어느 부품이 어느 지점에서 조달됐는지"를 이 테이블에 한 줄 남긴다
- `stock_id`가 아니라 `source_org_id`를 직접 저장한다. `Stock`은 지점이 언제든 삭제할 수 있는 행이라(INV-06), `stock_id` FK로만 연결해두면 나중에 그 Stock이 삭제됐을 때 "누구한테서 받았는지"까지 같이 사라져버림 — 조달 이력은 Stock의 생애주기와 무관하게 영구 보존되어야 하므로 지점 정보를 직접 복사해서 저장
- RO 상세 화면에서 "이 부품, OO지점에서 받아옴" 같은 표시를 하고 싶을 때 이 로그를 조회하면 됨 (화면 노출 여부는 지점재고공유_PRD.md에 아직 반영 안 됨, 필요 시 추가)

### Engineer.org_id / RepairOrder.org_id

- 여러 지점이 하나의 시스템을 공용으로 쓰게 되면서(부품관리시스템_PRD.md §11-15) 추가된 필드. 로그인 세션의 지점을 기준으로 자동 지정되며, 사용자가 직접 입력하지 않는다
- `Engineer.is_active = false`인 엔지니어는 새 RO 접수 화면의 "담당 엔지니어" 선택지에서 제외되지만, 이미 그 엔지니어가 배정된 과거 `RepairOrder.engineer_id`는 그대로 유지된다 (완전 삭제 아님, 공통기능_PRD.md COM-08)

## RO 레벨 vs Part 레벨, 왜 각각 필요한가

- **`RepairOrder.received_date`** (= 모든 Part 중 가장 늦게 도착한 날짜): **고객 안내** 기준. §11-1에 따라 일부 부품만 와서는 고객에게 오라고 할 수 없어서, 전체 도착일을 기준으로 안내 발송 여부를 판단
- **`Part.received_date`** (부품별 실제 도착일): v0.2에서는 부품별 반품기한 자동 계산·강조에 사용됐으나, 그 기능 자체가 삭제됨(§11-11). v0.3부터는 순수하게 **RO 상세 화면에 부품별 입고 이력을 보여주기 위한 표시용 데이터**로만 남음 (§11-10 확정)

## 기존 코드(v0.1/v0.2) 대비 변경 필요 필드

현재 RO 코드는 v0.1 수준이라, 아래에서 v0.5 기준의 최종 형태로 맞추면 된다.

| 기존/이전 필드 | 처리 |
|---|---|
| `appointmentDate` (v0.2, 단일 필드+덮어쓰기) | `appointment_date`(1차) / `rebooking_date`(2차) 두 컬럼으로 분리 |
| `isRebooked` (v0.2, boolean) | **삭제** — `rebooking_date` 값 존재 여부로 파생 가능 |
| `notification1SentAt` | `notified_date`으로 명칭 정리 |
| `notification2SentAt` / `finalNotificationSentAt` | 삭제 (v0.2에서 이미 삭제됨) |
| — | `renotified_date` 신규 추가 (FR-06-2 안내 자동 재전송 추적용) |
| — | `no_show_notified_date` 신규 추가 (노쇼 알림 중복 방지, v0.5) |
| `Part.status`의 `AWAITING_RETURN`/`RETURNED` | v0.3에서 삭제했다가 **v0.5에서 복원** — 반품을 부품 단위로 처리 (§11-11) |
| `Part.status`/`incoming_status`의 `AWAITING_ORDER` (v0.2) | **삭제** — 접수 즉시 `ORDERED`로 시작, "미주문" 대기 상태 자체가 불필요함 (§11-14) |
| `RepairOrder.incoming_status` | v0.3~v0.4의 RO 단위 직접 설정을 없애고 **전 단계 Part 집계 파생값**으로 변경 (v0.5) |
| `returnProcessed` (v0.1) | 삭제 — `Part.status = RETURNED`로 대체 (FR-14) |
| `Part.received` (v0.1, boolean) | `Part.status`와 `Part.received_date`로 대체 |
| — (v0.4 신규) | `Organization`, `Stock` 엔티티 신규 추가 (공통기능_PRD.md, 지점재고공유_PRD.md) |
| — (v0.4 신규) | `RepairOrder.org_id`, `Engineer.org_id` 추가 — 여러 지점 공용 시스템으로 전환 (§11-15) |
| — (v0.4 신규) | `Engineer.is_active` 추가 — 완전 삭제 대신 비활성화 (공통기능_PRD.md COM-08) |
| — (v0.4 신규) | `StockClaimLog` 엔티티 신규 추가 — 재고 조달 이력 추적, `stock_id` 대신 `source_org_id` 직접 저장 (재고공유_API명세.md claim-stock) |
| `RepairOrder.ro_number`의 UK 범위 | 현재 전역 UK로 되어있으나, 지점끼리 RO번호가 겹칠 수 있는지 확인 필요 (§11-16, 클라이언트 확인 후 `(org_id, ro_number)` 복합 UK로 변경될 수 있음) |
