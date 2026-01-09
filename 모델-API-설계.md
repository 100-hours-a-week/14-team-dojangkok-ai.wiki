## 1. 설계 목표

주택 임대차 계약 지원 서비스 도장콕에서 사용되는 모델 api를 설계한다. 본 서비스에서 AI를 활용한 기능은 다음과 같다. 

- **쉬운계약서** 생성: OCR → 임베딩(RAG) → LLM
- 계약서에 대한 질의응답 **챗봇**: 임베딩(RAG) → LLM
- 라이프스타일 키워드 기반 계약 **체크리스트** 생성: 임베딩(RAG) → LLM

AI 모델 기능을 서비스 로직과 분리하여 **유지보수성과 확장성 확보하는 것**을 목표로 하였으며 단순한 모델 호출이 아니라, **AI 기능을 서비스 아키텍처 안에 안정적으로 통합하는 핵심 계층**으로써 설계를 진행하였다.

---

## 2. 서비스 구조에서의 역할

본 Model API는 서비스 아키텍처에서 **AI 처리 전담 계층**으로 동작한다.


```mermaid
sequenceDiagram
  autonumber
  participant U as Client
  participant B as Backend(Spring)
  participant M as ModelAPI(FastAPI)
  participant R as Redis(State)
  participant P as RedisPubSub(Events)
  participant OCR as OCRProvider
  participant LLM as LLMProvider
  participant V as VectorDB

  U->>B: Request easy contract creation

  B->>M: POST /api/easycontract/{uuid} (file_ids or files)
  M->>R: Save state = queued
  M->>P: Publish event (queued)
  M-->>B: 202 Accepted

  par Progress updates
    B->>P: Subscribe events (ai:jobs:{uuid}:events)
    P-->>B: stage=extracting_text percent=10
    P-->>B: stage=ocr percent=30
    P-->>B: stage=analyzing_contract percent=60
    P-->>B: stage=easy_contract_generating percent=85
  end


  alt PDF has text layer
    M->>R: Update state stage=extracting_text
  else OCR required
    M->>OCR: OCR request
    OCR-->>M: Extracted text
  end

  opt RAG enabled
    M->>V: Upsert embeddings / Search context
    V-->>M: Retrieved chunks
  end

  M->>LLM: Generate easy contract (Markdown)
  LLM-->>M: Markdown text

  M->>R: Save result + state = succeeded
  M->>P: Publish event (succeeded)

  B->>M: GET /api/easycontract/{uuid}
  M-->>B: 200 Markdown text
  B-->>U: Display markdown


```


- Client는 Model API를 **직접 호출하지 않는다**.
- Model API는 AI 처리만 담당하여 서비스 코드와 분리된다.
- 쉬운계약서 생성 과정에서의 진행 상태는 **HTTP API가 아닌 Redis Pub/Sub 이벤트로 전달**된다.
- Redis에 진행 상태를 저장하여 구독자가 잠시 중단되어도 재동기화가 가능하게 한다.

---

## 3. API 설계 개요

- 통신 방식: **RESTful API**
- 처리 방식:
    - **쉬운계약서**: 동기 처리(v1, v2 기준), 비동기 Job 기반(v3)
    - **챗봇 / 체크리스트**: 동기 처리
- 데이터 형식: **JSON**
- 쉬운 계약서 생성 시 진행 상태는 Redis를 활용하여 백엔드와 공유(v3 기준)

---

## 4. 엔드포인트 목록

### 4.1 쉬운 계약서 생성

V1, V2 기준 (진행 상태 공유 X)

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/api/easycontract/{uuid}` | 쉬운계약서 생성 요청 |

```mermaid
sequenceDiagram
  autonumber
  participant U as Client
  participant B as Backend(Spring)
  participant M as ModelAPI(FastAPI)
  participant O as OCR/LLM

  U->>B: Easy contract request
  B->>M: POST /api/easycontract/{uuid}
  M->>O: OCR + LLM processing
  O-->>M: Analysis result
  M-->>B: 200 Markdown text
  B-->>U: Display result

```

---

V3 기준 (진행 상태 공유 O)

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/api/easycontract/{uuid}` | 쉬운계약서 생성 요청 |
| GET | `/api/easycontract/{uuid}` | 쉬운계약서 결과 조회 |

```mermaid
sequenceDiagram
  autonumber
  participant U as Client
  participant B as Backend(Spring)
  participant M as ModelAPI(FastAPI)
  participant R as Redis
  participant O as OCR/LLM

  U->>B: Easy contract request
  B->>M: POST /api/easycontract/{uuid}
  M->>R: Save state = queued
  M->>R: Publish queued event
  M-->>B: 202 Accepted

  B->>R: Subscribe progress events
  R-->>B: ocr / analyze / generate

  M->>O: OCR + LLM processing
  O-->>M: Result

  M->>R: Save state = succeeded
  M->>R: Publish completed event

  B->>M: GET /api/easycontract/{uuid}
  M-->>B: 200 Markdown text
  B-->>U: Display result
```

---

### 4.2 계약서 질의응답 챗봇

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/api/chat/{uuid}` | 질문/답변 생성 |

```mermaid
sequenceDiagram
  autonumber
  participant U as Client
  participant B as Backend(Spring)
  participant M as ModelAPI(FastAPI)
  participant LLM as LLMProvider

  U->>B: Ask question about contract
  B->>M: POST /api/chat/{uuid} (message, history)

  M->>LLM: Answer with context
  LLM-->>M: Answer text

  M-->>B: 200 { answer }
  B-->>U: Show answer
```

---

### 4.3 라이프스타일 키워드 기반 체크리스트

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/api/checklists` | 체크리스트 생성 요청 |

```mermaid
sequenceDiagram
  autonumber
  participant U as Client
  participant B as Backend(Spring)
  participant M as ModelAPI(FastAPI)
  participant LLM as LLMProvider

  U->>B: Request checklist
  B->>M: POST /api/checklists (keywords optional)

  alt keywords missing or empty
    M->>M: Build common checklist only
  else keywords provided
    M->>LLM: Generate personalized items from keywords
    LLM-->>M: Personalized checklist items
    M->>M: Merge common + personalized (dedupe)
  end

  M-->>B: 200 { checklists: [...] }
  B-->>U: Show checklist
```

---

## 5. API 명세

### 5.1. 쉬운 계약서 생성(V1, V2 기준)

### **POST** `/api/easycontract/{uuid}`

- `{uuid}`에 해당하는 케이스에 대해 업로드된 문서를 기반으로 OCR(필요 시) → LLM 분석 → 쉬운 계약서 마크다운을 생성하여 반환한다.
- V1/V2에서는 진행 상태 공유 없이 요청 완료 시 최종 결과를 즉시 반환한다.

**Path Parameters**

- `uuid`: 쉬운계약서 식별자, String

### Request

**Headers**

- `Content-Type: multipart/form-data`

**Form Fields**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| files | file[] | Y | pdf/png/jpg 최대 5개 |
| doc_types | string[] | Y | 각 파일의 타입 예: `contract`, `registry` (files와 같은 순서) |

**예시**

- `files`: contract.pdf, registry.pdf
- `doc_types`: ["contract","registry"]

### Response

- `200 OK`

```json
Content-Type: text/markdown; charset=utf-8
```

- `400 Bad Request` — 입력값 오류
    - 파일 누락, 파일 개수 오류, 지원하지 않는 확장자, doc_types 길이 불일치
    - `INVALID_INPUT` (필드 누락/형식 오류)
    - `UNSUPPORTED_FILE_TYPE` (pdf/png/jpg 외 업로드)
    - `DOC_TYPES_MISMATCH` (doc_types 길이 불일치)

```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "files는 1개 이상 5개 이하로 업로드해야 합니다."
  }
}
```

- `422 Unprocessable Entity` — 파라미터는 맞지만 의미적으로 처리 불가
    - 손상된 PDF, 비어있는 파일, 암호화 PDF 등

```json
{
  "error": {
    "code": "UNPROCESSABLE_DOCUMENT",
    "message": "문서를 처리할 수 없습니다. 파일이 손상되었거나 암호화되어 있을 수 있습니다."
  }
}
```

- `500 Accepted`

```json
{
  "error": {
    "code": "failed",
    "message": "쉬운 계약서 생성 중 오류가 발생하였습니다."
  }
}
```

---

### 5.2. 쉬운 계약서 생성(V3 기준)

### **POST** `/api/easycontract/{uuid}`

- `{uuid}` 케이스에 대해 분석 작업을 시작한다.
- 진행 상태는 Redis(예: `ai:jobs:{uuid}:events`)로 발행된다.
- 최종 결과는 `GET /api/easycontract/{uuid}`로 조회한다.

**Path Parameters**

- `uuid`: 쉬운계약서 식별자, String

### Request

**Headers**

- `Content-Type: multipart/form-data`

**Form Fields**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| files | file[] | Y | pdf/png/jpg 최대 5개 |
| doc_types | string[] | Y | 각 파일의 타입 예: `contract`, `registry`, `building_register` (files와 같은 순서) |

**예시**

- `files`: contract.pdf, registry.pdf
- `doc_types`: ["contract","registry"]

### Response

- `200 OK`

```json
{
  "uuid": "case_001_uuid",
  "status": "queued",
  "message": "요청이 접수되었습니다. 진행 상태는 Redis를 통해 전달됩니다."
}
```

- `400 Bad Request` — 입력값 오류
    - 파일 누락, 파일 개수 오류, 지원하지 않는 확장자, doc_types 길이 불일치
    - `INVALID_INPUT` (필드 누락/형식 오류)
    - `UNSUPPORTED_FILE_TYPE` (pdf/png/jpg 외 업로드)
    - `DOC_TYPES_MISMATCH` (doc_types 길이 불일치)

```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "files는 1개 이상 5개 이하로 업로드해야 합니다."
  }
}
```

- `422 Unprocessable Entity` — 파라미터는 맞지만 의미적으로 처리 불가
    - 손상된 PDF, 비어있는 파일, 암호화 PDF 등

```json
{
  "error": {
    "code": "UNPROCESSABLE_DOCUMENT",
    "message": "문서를 처리할 수 없습니다. 파일이 손상되었거나 암호화되어 있을 수 있습니다."
  }
}
```

### GET `/api/easycontract/{uuid}`

- `{uuid}` 케이스의 최종 결과를 조회한다.

**Path Parameters**

- `uuid`: 쉬운계약서 식별자, String

### Response

- `200 OK`

```json
Content-Type: text/markdown; charset=utf-8
```

- `202 Accepted`

```json
{
  "uuid": "case_001_uuid",
  "status": "processing",
  "message": "처리 중입니다. 완료 후 다시 조회하세요."
}
```

- `404 Not Found` — uuid 자체가 존재하지 않음(케이스 없음)

```json
{
	"error":{
		"code":"NOT_FOUND",
		"message":"해당 uuid의 요청을 찾을 수 없습니다."
	}
}
```

- `500 Accepted`

```json
{
  "error": {
    "code": "failed",
    "message": "쉬운 계약서 생성 중 오류가 발생하였습니다."
  }
}
```

---

### 5.3. 계약서 질의응답 챗봇

### **POST `/api/chat/{uuid}`**

- `{uuid}`에 해당하는 쉬운계약서를 기반으로 답변을 생성한다.
- `history`를 함께 보내면 대화 문맥을 고려하여 답변한다.

**Path Parameters**

- `uuid`: 쉬운계약서 식별자, String

### Request

**Headers**

- `Content-Type: application/json`

**Body**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| message.role | string | Y | `"user"` 고정 권장 |
| message.content | string | Y | 사용자 질문 |
| history | array | N | 이전 대화 목록(멀티턴 문맥) |
| history[].role | string | Y | `"user"` 또는 `"ai"` |
| history[].content | string | Y | 발화 내용 |

**예시**

```json
{
  "message": {
    "role": "user",
    "content": "중도 해지하면 위약금이 꼭 발생하나요?"
  },
  "history": [
	  {
	    "role": "user",
	    "content": "묵시적 갱신이 무엇인가요?"
	  },
	  {
	    "role": "ai",
	    "content": "묵시적 갱신은 ...... 자동으로 연장되는 것입니다."
	  },
  ]
}
```

### Response

- `200 OK`

```json
{
  "answer": "계약서 특약에 중도해지 위약금 문구가 있어 ...",
}
```

- `400 Bad Request` — 입력값 오류
    - 질문이 비어있음, message 구조가 잘못됨, role 값이 잘못됨 등
    - `INVALID_INPUT`
    - `INVALID_ROLE` (role이 user/ai 외)
    - `CONTENT_TOO_LONG` (질문 길이 제한 초과)

```json
{
	"error":{
		"code":"INVALID_INPUT",
		"message":"message.content 필드는 비어 있을 수 없습니다."
	}
}
```

- `404 Not Found` — uuid 자체가 존재하지 않음(케이스 없음)

```json
{
	"error":{
		"code":"NOT_FOUND",
		"message":"해당 uuid의 분석 컨텍스트를 찾을 수 없습니다."
	}
}
```

---

### 5.4. 라이프스타일 키워드 기반 체크리스트

### **POST `/api/checklists`**

- 사용자의 라이프스타일 키워드를 입력받아 체크리스트를 반환한다.

### Request

**Headers**

- `Content-Type: application/json`

**Body**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| keywords | array(string) | N | 라이프스타일 키워드 목록(자연어 가능) |

```json
{
  "keywords": [
	  "강아지를 키우고 있음",
	  "대출을 받아야 해서 근저당이 걱정.",
	  "오래 살 예정이라 갱신도 중요해요."
	]
}
```

### Response

- `200 OK`

```json
{
  "checklists": [
	  "계약서에 임대인 실명과 주민등록번호 일부가 정확히 기재되어 있는지 확인하세요.", 
	  "임대차 기간과 입주일이 명확히 기재되어 있는지 확인하세요.", 
	  "보증금 및 지급일이 명확한지 확인하세요.", 
	  "반려동물 사육 가능 여부가 특약에 명시되어 있는지 확인하세요.", 
	  "반려동물로 인한 원상복구 범위가 과도하지 않은지 확인하세요.", 
	  "등기부등본상 근저당권 설정 여부 확인하세요.",
  ]
}
```

- `400 Bad Request` — 입력값 오류
    - keywords가 배열이 아님, 원소가 문자열이 아님 등
    - `INVALID_INPUT`

```json
{
	"error":{
		"code":"INVALID_INPUT",
		"message":"keywords는 문자열 배열이어야 합니다."
	}
}
```

---

## 6. Redis를 활용한 쉬운계약서 생성 진행 상태 공유

쉬운계약서 생성 Job의 진행 상태는 다음 두 방식으로 제공한다.

1. **실시간 이벤트**: Redis Pub/Sub으로 즉시 전달
2. **최신 상태 저장**: Redis에 Job 상태를 저장하여 조회/복구 가능

즉, 구독자가 잠시 중단되어도 **최신 상태를 Redis에서 재동기화**할 수 있다.

---

### 6.1. 채널(Channel) 규칙

- 이벤트 채널: `ai:jobs:{job_id}:events`
- 상태 저장 키: `ai:jobs:{job_id}:state`

---

### 6.2. Job 상태(Status)

| status | 설명 |
| --- | --- |
| queued | 대기 |
| processing | 처리 중 |
| succeeded | 성공(완료) |
| failed | 실패 |

---

### 6.3. Job 단계(stage)

| stage | 설명 |
| --- | --- |
| validating | 입력 검증 |
| extracting_text | PDF 텍스트 추출 |
| ocr | OCR 수행 |
| analyzing_contract_start | 계약서 분석 시작 |
| analyzing_contract_end | 계약서 분석 종료 |
| analyzing_registry_start | 등기부등본 분석 시작 |
| analyzing_registry_end | 등기부등본 분석 종료 |
| analyzing_building_register_start | 건축물대장 분석 시작 |
| analyzing_building_register_end | 건축물대장 분석 종료 |
| easy_contract_generating | 쉬운 계약서 생성 |

---

### 6.4. 이벤트 메시지 포맷(JSON) — Pub/Sub

**필드 정의**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| uuid | string | Y | 쉬운계약서 분석 UUID |
| status | string | Y | `queued/processing/succeeded/failed` |
| stage | string | N | 처리 단계 |
| timestamp | string | Y | 이벤트 발생 시간 |

**예시**

```json
{
  "uuid": "case_001_uuid",
  "status": "processing",
  "stage": "analyzing_contract_start",
  "timestamp": "2026-01-07T10:22:40+09:00"
}
```

---

### 6.5. 상태 저장 스키마 — Redis HASH

**Key**

- `ai:jobs:{job_id}:state`

**Type**

- HASH

**Fields**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| uuid | string | Y | 쉬운계약서 분석 UUID |
| status | string | Y | `queued/processing/succeeded/failed` |
| stage | string | N | 현재 단계 |
| updated_at | string | Y | 마지막 업데이트 시각 |
| error_code | string | N | 실패 시 오류 코드 |

**예시**

```json
{
  "uuid": "case_001_uuid",
  "status": "processing",
  "stage": "analyzing_contract_start",
  "updated_at": "2026-01-07T10:24:10+09:00"
}
```

---

## 7. 공통 오류 처리

| HTTP | code | 설명 |
| --- | --- | --- |
| 400 | INVALID_INPUT | 요청 형식/파라미터 오류 |
| 401 | UNAUTHORIZED | 인증 실패 |
| 403 | FORBIDDEN | 권한 없음 |
| 404 | NOT_FOUND | 리소스 없음(일부 엔드포인트에 한함) |
| 413 | FILE_TOO_LARGE | 업로드 용량 초과 |
| 415 | UNSUPPORTED_MEDIA_TYPE | Content-Type 미지원(예: multipart 아님) |
| 422 | UNPROCESSABLE_DOCUMENT | 문서 파싱/추출 불가(손상/암호화/빈 파일 등) |
| 429 | RATE_LIMITED | 과도한 요청(레이트 리밋) |
| 500 | INTERNAL_ERROR | 서버 내부 오류 |
| 502 | UPSTREAM_ERROR | 외부 OCR/LLM 제공자 오류 |
| 504 | UPSTREAM_TIMEOUT | 외부 OCR/LLM 시간 초과 |