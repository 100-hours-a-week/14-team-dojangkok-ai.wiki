## 1. 설계 목표

주택 임대차 계약 지원 서비스 도장콕에서 사용되는 모델 api를 설계한다. 본 서비스에서 AI를 활용한 기능은 다음과 같다. 

- **쉬운계약서** 생성: OCR → RAG → LLM
- 계약서에 대한 질의응답 **챗봇**: RAG → LLM
- 라이프스타일 키워드 기반 계약 **체크리스트** 생성: RAG → LLM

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
  participant R as Redis
  participant OCR as OCR
  participant LLM as LLM
  participant V as VectorDB

  U->>B: Request

  B->>M: Request easy contract creation, chatbot, checklist
  M->>R: Save state = queued
  M->>R: Publish event
  M-->>B: 202 Accepted
  
  B->>R: Subscribe events (ai:jobs:{id}:events)
  R-->>B: state = queued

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

  M->>LLM: Generate easy contract creation, chatbot, checklist
  LLM-->>M: easy contract creation, chatbot, checklist text

  M->>R: Save result + state = succeeded
  M->>R: Publish event (succeeded)

  M-->>B: Response easy contract creation, chatbot, checklist
  B-->>U: Display response

```

- **Client는 Model API를 직접 호출하지 않고 백엔드서버(spring)에서만 호출하게 한다.**
- Model API는 AI 처리만 담당하여 서비스 코드와 분리된다.
- 생성 결과는 백엔드로 Post로 바로 전달한다.
- 쉬운계약서 생성 과정에서의 진행 상태는 **HTTP API가 아닌 Redis Pub/Sub 이벤트로 전달**된다.
- Redis에 진행 상태를 저장하여 구독자가 잠시 중단되어도 재동기화가 가능하게 한다.

---

## 3. API 설계 개요

- 통신 방식: **RESTful API**
- 처리 방식
    - **쉬운계약서**
        - v1, v2: 진행상태 공유 X, 비동기 처리
        - v3: redis pub/sub 기반 진행상태 공유 O, 비동기 처리
    - **챗봇** : 스트리밍
    - **체크리스트**: 비동기 처리
- 데이터 형식: **JSON**

---

## 4. 엔드포인트 목록

### 4.1 쉬운 계약서 생성

Backend(Spring) → ModelAPI(FastAPI)

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/api/easycontract/{id}` | 쉬운계약서 생성 요청 |

ModelAPI(FastAPI) → Backend(Spring)

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/internal/callbacks/easy-contracts/{id}/complete` | 쉬운계약서 결과 전달 |

V1, V2 기준 (진행 상태 공유 X)

```mermaid
sequenceDiagram
  autonumber
  participant U as Client
  participant B as Backend(Spring)
  participant M as ModelAPI(FastAPI)
  participant O as OCR/LLM

  U->>B: Easy contract request
  B->>M: POST /api/easycontract/{id}
  M-->>B: 202 Accepted
  
  M->>O: OCR + LLM processing
  O-->>M: Analysis result
  
  M->>B: POST /api/easycontract/{id}
  B-->>M: 200 OK
  B-->>U: Display result

```

V3 기준 (진행 상태 공유 O)

```mermaid
sequenceDiagram
  autonumber
  participant U as Client
  participant B as Backend(Spring)
  participant M as ModelAPI(FastAPI)
  participant R as Redis
  participant O as OCR/LLM

  U->>B: Easy contract request
  B->>M: POST /api/easycontract/{id}
  M->>R: Save status = queued
  M->>R: Publish queued event
  M-->>B: 202 Accepted

  B->>R: Subscribe progress events

  M->>O: OCR + LLM processing
  M->>R: Save status = processing
  M->>R: Save stage = ocr / analyze / generate
  B->>R: Read stage
  O-->>M: Result

  M->>R: Save status = succeeded
  M->>R: Publish completed event

  M->>B: POST /api/easycontract/{id}
  B-->>M: 200 OK
  B-->>U: Display result

```

---

### 4.2 계약서 질의응답 챗봇

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/api/chat/{id}` | 질문/답변 생성 |

```mermaid
sequenceDiagram
  autonumber
  participant U as Client
  participant B as Backend(Spring)
  participant M as ModelAPI(FastAPI)
  participant LLM as LLMProvider

  U->>B: Ask question about contract
  B->>M: POST /api/chat/{id} (message, history)
  M-->>B: HTTP 200 (SSE open)\nevent: meta {model, started_at, request_id}

  M->>LLM: Answer with context
 
  loop 생성 청크 반복
    LLM-->>M: delta text chunk
    M-->>B: event: chunk\n{index, delta}
    B-->>U: (중개) chunk 전달\n(클라이언트 표시)
  end

  LLM-->>M: generation complete\n{usage: output_tokens, latency_ms}

  M-->>B: event: done\n{output_tokens, total_latency_ms}

  B->>B: 최종 답변 저장 (assistant message)
  B-->>U: 완료 상태 / 최종 메시지 확정

```

---

### 4.3 라이프스타일 키워드 기반 체크리스트

Backend(Spring) → ModelAPI(FastAPI)

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/api/checklists/{id}` | 체크리스트 생성 요청 |

ModelAPI(FastAPI) → Backend(Spring)

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/internal/callbacks/checklists/{id}/complete` | 체크리스트 결과 전달 |

```mermaid
sequenceDiagram
  autonumber
  participant U as Client
  participant B as Backend(Spring)
  participant M as ModelAPI(FastAPI)
  participant LLM as LLMProvider

  U->>B: Request checklist
  B->>M: POST /api/checklists (keywords optional)
  M-->>B: 202 Accepted

  alt keywords missing or empty
    M->>M: Build common checklist only
  else keywords provided
    M->>LLM: Generate personalized items from keywords
    LLM-->>M: Personalized checklist items
    M->>M: Merge common + personalized (dedupe)
  end

  M->>B: POST /api/checklists
  B-->>M: 200 OK
  B-->>U: Show checklist

```

---

## 5. API 명세

### 5.1. 쉬운 계약서 생성

### Backend(Spring) → ModelAPI(FastAPI)

### **POST** `/api/easycontract/{id}`

- `{id}`에 해당하는 케이스에 대해 업로드된 문서를 기반으로 OCR → LLM 분석 → 쉬운 계약서 마크다운을 생성하여 반환한다.
- 진행 상태는 Redis(예: `ai:jobs:{id}:events`)로 발행된다.(v3기준)
- 최종 결과는 생성 즉시 백엔드서버(spring) `POST /api/easycontract/{id}`로 전송한다.

**Path Parameters**

- `id`: 쉬운계약서 식별자, int

### Request

**Headers**

- `Content-Type: application/json`

**Body(json)**

| 필드 | 타입 | 필수 | 설명 |
|-- | -- | -- | -- |
| files | object[] | Y | 파일 메타데이터 배열 (최대 5개) |
| files[].url | string | Y | S3 presigned URL (pdf/png/jpg) |
| files[].filename | string | N | 원본 파일명(로그/추적용) |
| files[].doc_type | string | Y | 문서 타입 예: contract, registry, building_register |

```json
{
  "files": [
    {
      "url": "https://s3...presigned-url-1",
      "filename": "contract.pdf",
      "doc_type": "contract"
    },
    {
      "url": "https://s3...presigned-url-2",
      "filename": "registry.png",
      "doc_type": "registry"
    }
  ]
}

```

### Response

- `202 OK`

```json
{
  "id": "case_001_id",
  "status": "queued",
  "message": "요청이 접수되었습니다."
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

- `404 Not Found` — id 자체가 존재하지 않음(케이스 없음)

```json
{
	"error":{
		"code":"NOT_FOUND",
		"message":"해당 id의 요청을 찾을 수 없습니다."
	}
}
```

### ModelAPI(FastAPI) → Backend(Spring)

### POST `/internal/callbacks/easy-contracts/{id}/complete`

- `{id}` 케이스의 쉬운계약서 생성 결과를 전송한다.

**Path Parameters**

- `id`: 쉬운계약서 식별자, int

### Request

- 쉬운계약서 생성 성공

```json
Content-Type: text/markdown; charset=utf-8
```

- 처리할 수 없는 파일로 인한 오류
    - 손상된 PDF, 비어있는 파일, 암호화 PDF 등

```json
{
  "error": {
    "code": "UNPROCESSABLE_DOCUMENT",
    "message": "문서를 처리할 수 없습니다. 파일이 손상되었거나 암호화되어 있을 수 있습니다."
  }
}
```

- 쉬운 계약서 생성 과정에서의 오류 발생

```json
{
  "error": {
    "code": "failed",
    "message": "쉬운 계약서 생성 중 오류가 발생하였습니다."
  }
}
```

### Response

- `200 OK`

```json
{
  "id": "case_001_id",
  "message": "쉬운 계약서 결과 수신완료하였습니다."
}
```

- `400 Bad Request`

```json
{
  "id": "case_001_id",
  "message": "쉬운 계약서 결과를 찾을 수 없습니다."
}
```

---

### 5.2. 계약서 질의응답 챗봇

### **POST `/api/chat/{id}`**

- `{id}`에 해당하는 쉬운계약서를 기반으로 답변을 생성한다.
- `history`를 함께 전달받아 대화 문맥을 고려하여 답변한다.
- http streaming으로 답변을 전송한다.
- 백엔드(spring)서버에서는 생성된 청크들을 이어 붙여 최종 답변을 구성한다.

**Path Parameters**

- `id`: 쉬운계약서 식별자, int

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

### Response(SSE Streaming)

- `200 OK`
    
    **Headers**
    
    - `Content-Type: text/event-stream; charset=utf-8`
    - `Cache-Control: no-cache`
    - `Connection: keep-alive`
    
    **Event**
    
    - SSE는 event: + data: 포맷으로 전송한다. data는 JSON 문자열이다.
    - **`event: meta` (초기 1회)**
    
    ```
    event: meta
    data: {"request_id":4565}
    ```
    
    - **`event: chunk` (추가로 생성된 텍스트 전송)**
    
    ```
    event: chunk
    data: {"request_id":4565, "index":0,"delta":"중도 해지의 경우, 계약서에 별도 약정이 없다면 ..."}
    ```
    
    - **`event: done` (마지막 1회)**
    
    ```
    event: done
    data: {"request_id":4565,"output_tokens":512,"total_latency_ms":2450}
    ```
    
    - **`event: error` (에러 시)**
    
    ```
    event: error
    data: {"request_id":4565, "code":"MODEL_TIMEOUT","message":"모델 응답 시간이 초과되었습니다."}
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

- `404 Not Found` — id 자체가 존재하지 않음(케이스 없음)

```json
{
	"error":{
		"code":"NOT_FOUND",
		"message":"해당 id의 분석 컨텍스트를 찾을 수 없습니다."
	}
}
```

---

### 5.4. 라이프스타일 키워드 기반 체크리스트

### Backend(Spring) → ModelAPI(FastAPI)

### **POST `/api/checklists/{id}`**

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
  "id": "case_001_id",
  "message": "요청이 접수되었습니다."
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

### ModelAPI(FastAPI) → Backend(Spring)

### POST `/internal/callbacks/checklists/{id}/complete`

- `{id}` 케이스의 쉬운계약서 생성 결과를 전송한다.

**Path Parameters**

- `id`: 쉬운계약서 식별자, int

### Request

- 체크리스트 생성 성공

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

- 체크리스트 생성 과정에서의 오류 발생

```json
{
  "error": {
    "code": "failed",
    "message": "체크리스트 생성 중 오류가 발생하였습니다."
  }
}
```

### Response

- `200 OK`

```json
{
  "id": "case_001_id",
  "message": "체크리스트 결과 수신완료하였습니다."
}
```

- `400 Bad Request`

```json
{
  "id": "case_001_id",
  "message": "체크리스트 결과를 찾을 수 없습니다."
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
| id | string | Y | 쉬운계약서 분석 ID |
| status | string | Y | `queued/processing/succeeded/failed` |
| stage | string | N | 처리 단계 |
| timestamp | string | Y | 이벤트 발생 시간 |

**예시**

```json
{
  "id": "case_001_id",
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
| id | string | Y | 쉬운계약서 분석 ID |
| status | string | Y | `queued/processing/succeeded/failed` |
| stage | string | N | 현재 단계 |
| updated_at | string | Y | 마지막 업데이트 시각 |
| error_code | string | N | 실패 시 오류 코드 |

**예시**

```json
{
  "id": "case_001_id",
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