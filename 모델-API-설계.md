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

### 5.3 문서 분석 Job 상태 조회 응답 스키마

**GET `/api/ai/jobs/{job_id}`**

```json
{
  "job_id": "job_a1b2c3",
  "status": "processing",
  "progress": {
    "stage": "analyzing_contract",
    "percent": 70,
    "message": "계약서 분석 진행 중"
  }
}

```

### 5.4 문서 분석 오류(요청 단계) 응답 스키마

문서 분석 요청이 유효하지 않은 경우 Job을 생성하지 않고 즉시 오류를 반환한다.

```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "documents 필드가 비어 있습니다.",
    "detail": { "field": "documents" }
  }
}

```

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
<!-- notionvc: 404d66f2-587f-4d09-8f3f-afc4eb9c19b2 -->