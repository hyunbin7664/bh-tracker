# 부품관리시스템 API 명세 (v0.5)

Base path: `/api/repair-orders`. PRD(`부품관리시스템_PRD.md`) FR 번호 기준으로 정리.
ERD는 `ERD.md` 참고.

**v0.5 변경**: 반품을 부품 단위로 처리한다(§11-11). 반품 상태는 `parts[].status`에만 저장하고,
`incomingStatus`는 항상 부품 상태를 집계한 값이다(집계 규칙은 `ERD.md` 참고). 목록에 차량번호 검색과
오래된 순 정렬을 추가했다(FR-17).

**v0.4 변경**: 여러 지점이 하나의 시스템을 공용으로 쓰게 되면서(§11-15), 모든 엔드포인트는 로그인
세션(`공통기능_PRD.md` 참고)의 지점으로 자동 스코핑된다. 즉 조회는 항상 로그인한 지점의 RO만
대상이며, 생성 시 `orgId`를 요청 본문에 담지 않고 세션에서 자동으로 채운다.

**설계 방향**: 상태 전이별로 액션 엔드포인트를 잘게 나누지 않고, 데이터 수정은 `PATCH` 하나로 통합한다.
상태값(`parts[].status`, `isCheckedIn` 등)도 그냥 필드로 취급해서 자유롭게
수정 가능하며, 서버가 전이 유효성을 검증해서 막지 않는다 (1인 운영 내부 도구라 유효성 검증보다 단순함을
우선). 외부로 실제 메시지를 발송하는 `/notice`, `/return-notice`만 부수효과가 있는 별도 액션으로 분리한다.

**응답 형식**: 모든 응답은 `공통기능_API명세.md`의 "공통 응답 형식"(`success`/`code`/`message`/`data`)으로
감싸서 내려가며, 이 문서의 응답 예시는 `data` 안의 내용만 적은 것이다.

**공통 응답 객체 (`RepairOrder`)**

```json
{
  "id": 1,
  "orgId": 5,
  "roNumber": "RO-20260904-001",
  "vehicleNumber": "12가3456",
  "customerName": "홍길동",
  "customerPhone": "010-1234-5678",
  "engineerId": 3,
  "engineerName": "김엔지니어",
  "incomingStatus": "RECEIVED",
  "receivedDate": "2026-09-01",
  "appointmentDate": "2026-09-10",
  "rebookingDate": null,
  "isCheckedIn": false,
  "notifiedDate": null,
  "renotifiedDate": null,
  "noShowNotifiedDate": null,
  "parts": [
    { "id": 10, "partNumber": "P-1001", "partName": "브레이크 패드", "status": "RECEIVED", "receivedDate": "2026-09-01" },
    { "id": 11, "partNumber": "P-2002", "partName": "오일필터", "status": "RECEIVED", "receivedDate": "2026-08-28" }
  ]
}
```

## 접수

| Method | Path | 설명 | FR |
|---|---|---|---|
| POST | `/api/repair-orders` | RO 접수 + 필요 부품 목록 등록 (부품별 `status=ORDERED` 기본값, 접수 즉시 주문중으로 시작 §11-14). `orgId`는 요청 본문에 담지 않고 로그인 세션에서 자동 지정 (v0.4). `engineerId`는 `is_active=true`인 엔지니어만 선택 가능 | FR-01 |

**Request Body**

```json
{
  "roNumber": "RO-20260904-001",
  "vehicleNumber": "12가3456",
  "customerName": "홍길동",
  "customerPhone": "010-1234-5678",
  "engineerId": 3,
  "parts": [
    { "partNumber": "P-1001", "partName": "브레이크 패드" },
    { "partNumber": "P-2002", "partName": "오일필터" }
  ]
}
```

**Response Body**: 공통 `RepairOrder` 객체, `incomingStatus`/부품 전부 `ORDERED`

## 조회

| Method | Path | 설명 | FR |
|---|---|---|---|
| GET | `/api/repair-orders/{id}` | RO 상세 조회 (부품 포함, 부품별 `receivedDate` 표시 §11-10) | FR-16 |
| GET | `/api/repair-orders` | `tab`, `roNumber`, `vehicleNumber`, `engineerId` 쿼리 파라미터로 목록 필터링 (각각 optional, 조합 가능). 항상 로그인한 지점(`orgId`)으로 스코핑되어 다른 지점 RO는 조회되지 않음 (v0.4) | FR-12, FR-13, FR-17 |

**검색·정렬** (FR-17): `roNumber`, `vehicleNumber`로 검색한다. 고객명 검색은 제공하지 않는다. 기본 정렬은
오래된 순(접수일 `created_at` 오름차순, 기준 날짜는 §11-20 확인 필요)

**탭 판별 로직** (§11-11, 부분 반품이 있는 RO는 두 탭에 함께 나올 수 있음)

- **반품필요**: `parts[].status = AWAITING_RETURN`인 부품이 하나라도 있음
- **진행중**: `isCheckedIn = false` **AND** `incomingStatus`가 `AWAITING_RETURN`, `RETURNED`가 아님
- **작업완료**: `isCheckedIn = true` **OR** `incomingStatus = RETURNED`

**사무실 모니터링 표시** (FR-06-1, 배치 아닌 조회 시점 계산): `incomingStatus = RECEIVED` **AND** `appointmentDate`가 없음 **AND** `notifiedDate`이 없음 인 건은 목록에서 별도로 표시해 사무실이 인지하고 엔지니어에게 직접 연락을 지시할 수 있게 한다 (고객에게 나가는 자동 문자는 아님)

**Response Body** (`{id}` 상세): 공통 `RepairOrder` 객체

**Response Body** (목록): `{ "items": [공통 RepairOrder 객체, ...] }`

## 수정

| Method | Path | 설명 | FR |
|---|---|---|---|
| PATCH | `/api/repair-orders/{id}` | RO 필드 + `parts` 배열로 하위 부품까지 한 번에 수정, 상태 전이 검증 없음 | FR-03, FR-05, FR-08, FR-09, FR-10, FR-14, FR-14-1, FR-15, FR-18 |

**Request Body** (보낸 필드만 수정, `parts[].id`만 필수)

- `engineerId`: 담당 엔지니어 변경, RO마다 하나씩 (FR-18)
- `appointmentDate`: 1차 작업 예정일 등록
- `rebookingDate`: 2차 작업 예정일(재예약일) 등록 — 노쇼 후 재예약 시 `appointmentDate`를 덮어쓰지 않고 이 필드에 별도로 저장 (둘 다 화면에 표시, §11-8)
- `isCheckedIn`: 차량입고(방문) 등록
- `parts[].status`: `ORDERED` / `RECEIVED` / `AWAITING_RETURN` / `RETURNED` 중 하나
  - 부분 반품: 남은 부품만 `AWAITING_RETURN`으로 보낸다. 고객 알림은 발송되지 않는다 (FR-14-1)
  - 반품 완료: 해당 부품을 `RETURNED`로 보낸다 (FR-14)
- `incomingStatus`는 집계값이라 수정할 수 없으며, 보내도 무시된다

```json
{
  "rebookingDate": "2026-09-15",
  "parts": [
    { "id": 10, "status": "RECEIVED", "receivedDate": "2026-09-01" }
  ]
}
```

**Response Body**: 수정 반영된 최신 공통 `RepairOrder` 객체. `parts[].status`가 바뀌면 `incomingStatus`를 다시
계산한다. 부품 입고로 `incomingStatus`가 `ORDERED`에서 `RECEIVED`로 바뀔 때만 담당 엔지니어에게 카톡이 자동
발송된다 (FR-04)

## 안내

| Method | Path | 설명 | FR |
|---|---|---|---|
| POST | `/api/repair-orders/{id}/notice` | 안내 최초 발송 — 전화 연결 실패 시 엔지니어가 클릭. `notifiedDate` 기록. 카카오 알림톡 실제 발송 부수효과 때문에 `PATCH`로 통합하지 않음 | FR-06 |

**Response Body**

```json
{ "id": 1, "notifiedDate": "2026-09-04" }
```

| Method | Path | 설명 | FR |
|---|---|---|---|
| POST | `/api/repair-orders/{id}/return-notice` | 재예약 연락두절 시 엔지니어가 클릭. 고객에게 반품 예정 통지를 발송하고 모든 부품을 `AWAITING_RETURN`으로 일괄 전환 (`RETURNED` 부품 제외). 연락두절은 시스템이 감지할 수 없어 배치가 아닌 수동 액션으로 둠 (v0.5) | FR-09 |

**Response Body**: 수정 반영된 최신 공통 `RepairOrder` 객체

## 배치 (API 아님, 내부 스케줄러)

**공통 조건**: 모든 배치는 `incomingStatus = RECEIVED`인 RO만 대상으로 한다. 이미 반품으로 넘어간 RO가 다음
실행 때 다시 걸려 고객에게 통지가 반복 발송되는 것을 막기 위함이다.

**일괄 전환**: "모든 부품 일괄 전환"은 이미 `RETURNED`인 부품을 제외한다 (§11-11).

| 배치 | 조건 | 동작 | FR |
|---|---|---|---|
| 안내 자동 재전송 | `notifiedDate` 존재 & 영업일 3일 경과 & `appointmentDate` 미등록 & `renotifiedDate` 미기록 | 안내를 동일 내용으로 1회 자동 재전송, `renotifiedDate` 기록. 영업시간 내 실행 | FR-06-2 |
| 미예약 반품 전환 | `renotifiedDate` 존재 & 영업일 3일(잠정, §11-12) 경과 & `appointmentDate` 미등록 | 반품 예정 통지 발송 + 모든 부품 `AWAITING_RETURN` 일괄 전환 | FR-07 |
| 노쇼 감지 | 유효 작업 예정일(`rebookingDate` 있으면 그것, 없으면 `appointmentDate`) + 2일 경과(영업일/캘린더일 기준 §11-13 확인 필요) & `isCheckedIn=false` & 그 작업 예정일에 대한 노쇼 알림 미발송(`noShowNotifiedDate`가 없거나 유효 작업 예정일보다 이전) | 담당 엔지니어에게 노쇼 알림, `noShowNotifiedDate` 기록 (예정일마다 1회) | FR-08 |
| 재예약 실패 반품 전환 | 2차 작업 예정일 노쇼 재발 (재예약 연락두절은 `/return-notice`로 수동 처리) | 반품 예정 통지 발송 + 모든 부품 `AWAITING_RETURN` 일괄 전환 | FR-09, FR-10 |

## Open Questions (구현 전 확인 필요)

- 안내 재전송 후 반품예정 전환까지의 대기기간(영업일 3일, 잠정)은 PRD §11-12 클라이언트 최종 확정 후 구현
- 노쇼 유예기간(+2일)이 영업일 기준인지 캘린더일 기준인지는 PRD §11-13 클라이언트 확정 후 구현
- 같은 부품을 여러 개 주문하는 경우의 등록 방식은 PRD §11-18 클라이언트 확정 필요 — 확정 전까지는 수량 필드 없이 부품 1개당 `parts` 1줄로 등록
- 부분 반품 시 고객 알림 여부(§11-19), 목록 정렬 기준 날짜(§11-20)는 잠정안으로 작성했으며 클라이언트 확정 필요
- 노쇼 감지 배치 실행 주기는 PRD에 명시되지 않은 순수 구현 디테일 — 하루 1회로 충분, 단 실행 시각은 자정이 아니라 **영업시간 내**로 스케줄링 (NFR-05 알림톡 야간 발송 제한 때문에 자정에 돌리면 엔지니어 알림이 못 나가거나 다음날로 밀림)
- (v0.2 대비 삭제됨) 반품기한 임박 자동 전환/강조 기능(구 FR-11-1)과 그 D-N 기준일 관련 Open Question은 PRD §11-11에서 기능 자체가 불필요한 것으로 확정되어 더 이상 유효하지 않음
