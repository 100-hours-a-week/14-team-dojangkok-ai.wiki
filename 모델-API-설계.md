<h1><strong>주택 임대차 계약 지원 서비스 – AI 분석 파이프라인 API</strong></h1>
<hr>
<h2>1. 설계 목적</h2>
<p>본 과제에서는 주택 임대차 계약 지원 서비스에 사용되는 <strong>OCR → 임베딩(RAG) → LLM 분석</strong> 기능을 하나의 표준화된 <strong>Model API</strong>로 설계한다.</p>
<p>본 API의 목적은 다음과 같다.</p>
<ul>
<li>AI 모델 기능을 서비스 로직과 분리하여 <strong>유지보수성과 확장성 확보</strong></li>
<li>외부 모듈에서도 동일한 방식으로 모델을 호출할 수 있도록 <strong>일관된 인터페이스 제공</strong></li>
<li>문서 분석 결과를 <strong>구조화된 데이터</strong>로 반환하여 서비스 기능(쉬운 계약서, 체크리스트, 챗봇 등)을 안정적으로 구현</li>
</ul>
<p>본 API는 단순한 모델 호출이 아니라, <strong>AI 기능을 서비스 아키텍처 안에 안정적으로 통합하기 위한 핵심 계층</strong>이다.</p>
<hr>
<h2>2. 서비스 구조에서의 역할</h2>
<p>본 Model API는 서비스 아키텍처에서 <strong>AI 처리 전담 계층</strong>으로 동작한다.</p>
<pre><code>[Client]
   │
   ▼
[Backend Server]
   │  - 인증/권한 관리
   │  - 파일 업로드 및 저장
   │  - 사용자 요청 처리
   ▼
[Model API]
   │  - OCR 및 텍스트 추출
   │  - 임베딩 생성 및 RAG 검색
   │  - LLM 기반 분석 및 구조화
   ▼
[Backend Server]
   │
   ▼
[Client] (분석 결과 표시)

</code></pre>
<ul>
<li>Client는 Model API를 직접 호출하지 않는다.</li>
<li>Model API는 AI 처리만 담당하여 서비스 코드와 분리된다.</li>
<li>진행 상태는 <strong>HTTP API가 아닌 Redis Pub/Sub 이벤트로 전달</strong>된다.</li>
</ul>
<hr>
<h2>3. API 설계 개요</h2>
<ul>
<li>통신 방식: <strong>RESTful API</strong></li>
<li>처리 방식:
<ul>
<li><strong>문서 분석</strong>: 비동기 Job 기반</li>
<li><strong>챗봇 / 체크리스트</strong>: 동기 처리</li>
</ul>
</li>
<li>데이터 형식: <strong>JSON</strong></li>
<li>문서 분석 Job
<ul>
<li>Job 생성</li>
<li>Job 진행 상태 조회</li>
<li>Job 결과 조회</li>
</ul>
</li>
</ul>
<hr>
<h2>4. PDF 텍스트 레이어 검사 및 OCR 스킵 정책</h2>
<p>PDF 업로드 시 먼저 <strong>텍스트 레이어 추출(<code>extracting_text</code>)</strong> 을 시도한다.</p>
<ul>
<li>텍스트가 정상적으로 추출되면 → <strong>OCR 생략</strong></li>
<li>텍스트가 없거나 품질이 낮으면 → <strong>OCR 수행</strong></li>
<li>이미지 파일(JPG/PNG)은 → <strong>항상 OCR 수행</strong></li>
</ul>
<p>이 정책을 통해 OCR 비용/시간을 절감한다.</p>
<hr>
<h2>5. 문서 분석 Job 규약</h2>
<h3>5.1 Job 상태(Status)</h3>

status | 설명
-- | --
queued | 큐 대기
processing | 처리 중
succeeded | 성공(완료)
failed | 실패

<h3>5.2 Job 단계(stage)</h3>

stage | 설명
-- | --
validating | 입력 검증
fetching_files | 파일 조회
extracting_text | PDF 텍스트 추출
ocr | OCR 수행
analyzing_contract | 계약서 분석
analyzing_registry | 등기부등본 분석
cross_checking | 계약서-등기부 비교
easy_contract_generating | 쉬운 계약서 생성
finalizing | 결과 정리


<h3>5.3 문서 분석 Job 상태 조회 응답 스키마</h3>
<p><strong>GET <code>/api/ai/jobs/{job_id}</code></strong></p>
<pre><code class="language-json">{
  &quot;job_id&quot;: &quot;job_a1b2c3&quot;,
  &quot;status&quot;: &quot;processing&quot;,
  &quot;progress&quot;: {
    &quot;stage&quot;: &quot;analyzing_contract&quot;,
    &quot;percent&quot;: 70,
    &quot;message&quot;: &quot;계약서 분석 진행 중&quot;
  }
}

</code></pre>
<h3>5.4 문서 분석 오류(요청 단계) 응답 스키마</h3>
<p>문서 분석 요청이 유효하지 않은 경우 Job을 생성하지 않고 즉시 오류를 반환한다.</p>
<pre><code class="language-json">{
  &quot;error&quot;: {
    &quot;code&quot;: &quot;INVALID_INPUT&quot;,
    &quot;message&quot;: &quot;documents 필드가 비어 있습니다.&quot;,
    &quot;detail&quot;: { &quot;field&quot;: &quot;documents&quot; }
  }
}

</code></pre>
<hr>
<!-- notionvc: f17f1a45-3548-42b9-92e7-caf21cbd2db9 -->

<h2>6. 엔드포인트 목록(통합)</h2>
<h3>6.1 Job 엔드포인트</h3>

Method | Endpoint | 설명
-- | -- | --
GET | /api/ai/jobs/{job_id} | Job 진행 상태 조회


<hr>
<!-- notionvc: b54b2c6e-cd56-455d-bf70-2b6986a36792 -->

# 7. API 명세

---

## 7.1 문서 분석 + 쉬운 계약서 생성

**POST `/api/ai/jobs`**

### Request

```json
{
  "case_id": "case_001",
  "documents": [
    { "type": "contract", "file_id": "file_123" },
    { "type": "registry", "file_id": "file_456" },
    { "type": "building_register", "file_id": "file_789" }
  ]
}
```

### Response

```json
Content-Type: text/markdown; charset=utf-8
```

---

---

## 7.3 챗봇(Q&A) API

### 7.3.3 질문/답변 생성

**POST `/api/chat/{**easy_contract_id**}/messages**`

### Request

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
	    "content": "묵시적 갱신은 주택 임대차 계약 만료 6개월 전부터 2개월 전까지 임대인과 임차인 양측이 계약 갱신 거절이나 조건 변경 통지를 하지 않으면, 이전과 동일한 조건으로 계약이 자동으로 연장되는 것입니다."
	  },
  ]
}

```

### Response (succeeded)

```json
{
  "answer": "계약서 특약에 중도해지 위약금 문구가 있어 ...",
}
```

---

## 7.4 개인 키워드 기반 체크리스트 생성 요청

**POST `/api/checklists/jobs`**

### Request

```json
{
  "keywords": [
	  "강아지를 키우고 있고 전세로 생각 중이에요.",
	  "대출을 받아야 해서 근저당이 걱정.",
	  "오래 살 예정이라 갱신도 중요해요.",
	]
}
```

### Response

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

---


<h2>8. 입력·출력 스키마(요약)</h2>
<h3>8.1 문서 분석 요청 스키마</h3>

필드 | 타입 | 필수 | 설명
-- | -- | -- | --
case_id | string | Y | 분석 단위 식별자
documents | array | Y | 분석 대상 문서 목록
documents[].type | string | Y | contract
documents[].file_id | string | Y | 파일 저장소 식별자


<h2>9. 오류 처리 정책</h2>
<h3>9.1 요청 단계 오류(HTTP 오류)</h3>

HTTP | code | 설명
-- | -- | --
400 | INVALID_INPUT | 요청 형식 오류
401 | UNAUTHORIZED | 인증 실패
403 | FORBIDDEN | 권한 없음
404 | NOT_FOUND | 리소스 없음


<h3>9.2 처리 단계 오류(Job 실패)</h3>
<ul>
<li><code>status = failed</code> 로 반환하며 <code>failure</code> 또는 <code>error</code> 필드 포함</li>
</ul>
<hr>
<!-- notionvc: a8a824a6-1eba-456a-a315-4cdc7b768df5 -->

## 10. 파이프라인 단계 정의

- validating
- fetching_files
- extracting_text *(PDF 텍스트 레이어 추출)*
- ocr *(필요 시에만 / 이미지는 항상)*
- chunking
- embedding
- indexing
- analyzing *(RAG 기반 LLM 분석 및 구조화)*
- finalizing

---

## 11. 주요 오류 코드


error_code | 설명 | retryable
-- | -- | --
FILE_FETCH_FAILED | 파일 조회 실패 | 원인에 따라
OCR_FAILED | OCR 처리 실패 | true
OCR_PROVIDER_TIMEOUT | OCR 시간 초과 | true
EMBEDDING_FAILED | 임베딩 실패 | true
VECTOR_DB_WRITE_FAILED | 벡터 DB 저장 실패 | true
LLM_RATE_LIMITED | LLM 호출 제한 | true
LLM_TIMEOUT | LLM 시간 초과 | true
LLM_FAILED | LLM 처리 실패 | true
PIPELINE_FAILED | 기타 오류 | false


<!-- notionvc: 85ca56fa-ca21-45b8-9ea2-11d591a56ef1 -->

---


<hr>
<h2>12. 비동기 처리 구조</h2>
<ul>
<li>Job 메타데이터 저장소: Redis</li>
<li>프로세스: Redis pub/sub</li>
<li>작업 큐: Redis Queue / RabbitMQ / SQS</li>
<li>워커: Model Worker가 큐를 소비하여 파이프라인 실행</li>
</ul>
<hr>
<h2>13. 인증 및 권한 관리</h2>
<ul>
<li>내부 전용 API</li>
<li>인증 방식: Bearer Token 기반 Service-to-Service 인증</li>
<li>oauth2.0 jwt</li>
<li>Client는 Model API 직접 접근 불가</li>
</ul>
<!-- notionvc: 2a3f6be9-9faa-48b0-8373-6b75f12e57e9 -->