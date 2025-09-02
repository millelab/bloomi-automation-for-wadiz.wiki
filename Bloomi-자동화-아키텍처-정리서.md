(웹훅 수신 서버 → AI 워커(텍스트·이미지) → 캔바용 엑셀 변환 워커)

---

## 0) 한 줄 요약

- **웹훅 수신 서버**는 설문 원본을 안전히 저장하고 “섹션 단위 작업 지시서”만 남겨 **큐(SQS)**로 넘깁니다.
- **AI 워커 서버**는 섹션별 프롬프트/이미지 파이프라인을 실행해 결과물을 **S3**에 저장합니다.
- **엑셀 변환 워커 서버**는 섹션 결과를 **캔바 Bulk Create용 시트/CSV** 스키마에 맞춰 **행/열**로 채워 넣습니다.
- 전 구간을 큐로 느슨하게 연결해 **무유실·장애 격리·자동확장**을 달성합니다.

---

## 1) 왜 이렇게 나누나? (설계 배경)

- **무유실**: 제출 한 건이 절대 사라지지 않게 “원본 저장(S3) → 최소 메시지로 큐잉 → 단계별 DLQ” 구조를 채택.
- **장애 격리**: LLM 지연/이미지 처리 폭주/캔바 API 지연이 서로 영향을 주지 않도록 **단계별 워커**로 분리.
- **확장성/속도 제어**: 섹션/단계별로 **동시성·타임아웃·레이트리밋**을 다르게 줄 수 있음.
- **운영 단순화**: 각 단계의 실패를 **그 단계만 재시도**(부분 재처리) → 운영자 개입이 쉬움.
- **스키마 진화**: 설문 필드가 늘어나도 **원본 보관 + 캐노니컬 스키마(얇게)**로 안정적으로 진화.

---

## 2) 전체 흐름 (텍스트 다이어그램)

```
[Tally Form Submit]
      │  (HTTP POST)
      ▼
(API Gateway)
      ▼
[웹훅 수신 Lambda] ──► S3(raw payload 저장) ──► DB(요약/상태)
      │
      └─► SQS: tasks-writer  {submissionId, rawS3Key, sectionIndexKey}

[SQS: tasks-writer] ──► [AI 워커 Lambda]
      │  - 섹션별 LLM 텍스트 생성
      │  - 이미지 전처리/업로드
      └─► SQS: tasks-excel   {submissionId, sectionIndexKey, outputsKey}

[SQS: tasks-excel] ──► [엑셀 변환 워커 Lambda]
      │  - Canva Bulk Create 스키마로 행/열 작성
      │  - CSV(S3) 또는 Google Sheets API 업데이트
      └─► DB 상태 갱신 + 운영자 알림

```

---

## 3) 컴포넌트별 역할·스택

### (A) 웹훅 수신 서버

- **역할**
    - Tally 웹훅 **검증**(토큰/서명) 후 **원본 payload를 S3에 무손실 저장**
    - 컨피그 기반 매핑(`fields.yml`)으로 **캐노니컬 스키마**(우리가 쓰는 최소 필드) 추출
    - **Idempotency**(submissionId) 체크 후 **SQS: tasks-writer**로 작업 지시
    - 즉시 **200 OK** 응답 (무거운 일 금지)
- **스택**
    - **Lambda(Node.js/TypeScript)** + **API Gateway** + **middy**
    - **DynamoDB** 또는 RDS(요약/상태), **SQS**
- **핵심 값**
    - Timeout 5–10s / Memory 256MB
    - 로그는 PII 마스킹, 메시지는 **작게**(S3 키만 전달)

### (B) AI(LLM·이미지) 워커 서버

- **역할**
    - 섹션 인덱스 로드 → **슬롯별 프롬프트**로 LLM 호출(제목/본문/캡션 등 **분할 호출**)
    - 길이/형식 검증(스키마/Zod) + 재생성 루프, 금칙어·톤 검사
    - 이미지 생성(캐리커쳐, 동화형 이미지 제작) URL DB에 업로드
    - 산출물을 **DB**에 저장 후 **SQS: tasks-excel**로 전달
- **스택**
    - **Lambda(Node)** (이미지 무거우면 Fargate로 분리 고려)
    - LLM SDK(OpenAI 등)
- **핵심 값**
    - Timeout 300–600s (최대 900s)
    - SQS Visibility Timeout은 람다 타임아웃의 **2~3배**
    - Reserved Concurrency로 외부 API 보호

### (C) 캔바용 엑셀 변환 워커 서버

- **역할**
    - 섹션 산출물(S3)을 읽어 **캔바 Bulk Create 스키마**(열 이름=캔바 자리표시자)로 매핑
    - 옵션 1: **CSV 생성(S3 저장)** → 운영자가 캔바에서 Bulk Create로 연결
    - 옵션 2: **Google Sheets API**로 지정 시트에 **행 추가/업데이트**
    - 상태 DB 갱신(링크/행번호/버전), 운영자 알림
- **스택**
    - **Lambda(Node)** + **S3** + (선택) **Google Sheets API**
- **핵심 값**
    - 타임아웃 60–120s, 배치 크기 조절
    - 열 이름을 **캔바 템플릿의 자리표시자와 1:1**로 맞춘다(혼선 방지)

---

## 4) 데이터 모델 & 메시지 계약

### (1) 캐노니컬 스키마(예)

```tsx
type Canonical = {
  submissionId: string;
  child: { name: string; age?: number };
  parent: { email: string };
  story?: { notes?: string };
  rawS3Key: string;             // 원본 JSON 위치
  sectionIndexKey: string;      // S3: sections/{submissionId}.json
};

```

### (2) 섹션 인덱스(예: sections/{submissionId}.json)

```json
{
  "submissionId": "sub_123",
  "pages": [
    {
      "sectionId": "P1_cover_original",
      "templateId": "canva:brand_template:abc123",
      "slots": { "title": "text.short", "subtitle": "text.short", "hero_photo": "image.main" }
    },
    {
      "sectionId": "P3_explorer_diary_v1",
      "templateId": "canva:brand_template:def456",
      "slots": {
        "title": "text.gen.explorer_title",
        "body_md": "text.gen.explorer_body",
        "photo_1": "image.day_out",
        "caption_1": "text.gen.caption_fun"
      }
    }
  ],
  "promptVersion": "v1.3"
}

```

### (3) 큐 메시지 (작게!)

- **웹훅 → AI 워커**

```json
{ "submissionId": "sub_123", "rawS3Key": "tally/sub_123.json", "sectionIndexKey": "sections/sub_123.json" }

```

- **AI 워커 → 엑셀 워커**

```json
{ "submissionId": "sub_123", "sectionIndexKey": "sections/sub_123.json", "outputsKey": "outputs/sub_123.json" }

```

### (4) 캔바용 시트/CSV 컬럼(예)

```
page_id,title,subtitle,body_md,pullquote,photo_1_url,caption_1
P3_explorer_diary_v1,숲에서 찾은 작은 용기,오늘의 발견 두 가지,"(본문 마크다운)",“해보니까…”,https://s3.../p1.jpg,처음 본 딱정벌레!

```

---

## 5) 왜 **SQS**인가? (핵심 이유)

- **백프레셔**: 제출이 몰려도 즉시 큐에 적재 → 워커는 감당 가능한 속도로 처리 (서버 안 터짐)
- **무유실 재시도**: 자동 재시도 + **DLQ**로 실패 메시지 보존
- **느슨한 결합**: 각 단계 독립 배포/스케일/타임아웃 설정 가능
- **저비용/간편**: 관리형 큐, 사용량 기반 과금, 설정이 단순

> 대안(동기 REST 체인/직접 호출)은 한 단계 장애가 전체 파이프라인을 멈추는 반면, SQS는 단계별로 흡수·격리합니다.
> 

---

## 6) 성능·가용성·안정성 포인트

- **슬롯 분할 호출**(제목/본문/캡션) → 긴 응답 한 번에 올인하지 말고 짧게 여러 번
- **타임아웃/가드**: LLM 호출 read-timeout 120–180s, 실패 시 지수 백오프
- **멱등성 키**: `submissionId + sectionId + slot` 단위로 중복 방지
- **가벼운 메시지**: 큐에는 **키만**, 실제 데이터는 전부 **S3**
- **가시성**: 단계별 메트릭(처리시간/실패율), DLQ>0 알람, 트레이스ID 로깅
- **확장**: 워커별 Reserved Concurrency로 외부 API(LLM/캔바) 보호

---

## 7) 보안/데이터 관리

- **웹훅 검증**: 고정 토큰/서명 검증 + 허용 IP
- **원본 암호화**: S3 SSE-KMS, DynamoDB KMS
- **PII 최소화/마스킹**: 로그·대시보드에는 요약만
- **프리사인드 URL**: 이미지·CSV 접근 제어
- **버전 관리**: prompts/pages 컨피그에 `version` 필드 → 롤백/AB 용이

---

## 8) 스택 제안 요약

- **런타임**: Node.js(Typescript)
- **인프라**: API Gateway, Lambda, SQS(+DLQ), S3, DynamoDB/RDS, Secrets Manager, CloudWatch
- **코드 조직**:
    - `apps/api/ingest` (웹훅)
    - `apps/api/worker-writer` (AI)
    - `apps/api/worker-excel` (엑셀)
    - `packages/shared-*` (클라이언트/스키마/유틸)
    - `infra/` (Terraform or Serverless Framework)
- **UI(옵션)**: 운영 대시보드용 **Next.js** (상태 조회/재시도/승인)

---

## 9) 운영 런북(요약)

- **DLQ 알람** 발생 → 해당 단계의 메시지 S3 키 열람 → 원인 파악 → **해당 단계만 재큐잉**
- **LLM 지연 급증** → 워커 동시성 하향 조정, 배치 크기 1–3으로 축소
- **시트/CSV 스키마 변경** → `fields.yml`, `columns.yml`만 수정 후 재배포(코드 변경 최소화)

---

## 10) 이 방식으로 개발해야 하는 이유

- **유지보수 용이**: 단계/책임이 명확 → 디버깅·확장 쉬움
- **실패에 강함**: 어디서든 멈춰도 **유실 없이** 재개 가능
- **팀 협업 최적**: 백엔드/AI/오퍼레이터가 각 단계에 집중 가능
- **비용 효율**: 호출된 만큼만 과금(람다), 큐·스토리지 저렴
- **미래 확장**: 나중에 캔바 **Autofill API**로 바꿔도 **엑셀 워커만 교체**하면 됨