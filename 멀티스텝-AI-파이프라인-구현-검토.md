## 1. 설계한 멀티스텝 체인/파이프라인의 다이어그램

### 1.1. OCR

단순 텍스트 추출을 넘어, **LLM이 활용 가능한 구조화된 입력을 안정적으로 생성하기 위한 문서 처리 체인**으로 설계하였다. 

```mermaid
graph TD
  U[사용자 문서 업로드<br/>PDF 또는 이미지] --> J[Job 생성 비동기<br/>job id 발급<br/>진행상태 publish]
  J --> S3[원본 저장<br/>정책에 따라 일정시간 후 삭제]

  S3 --> SPLIT[페이지 분할 및 큐잉<br/>페이지 단위 병렬 처리]

  SPLIT --> P1[페이지 처리 워커<br/>텍스트 레이어 감지]
  P1 -->|텍스트 존재| EXT[텍스트 추출<br/>PDF Text Extract]
  P1 -->|텍스트 없음| OCR[OCR 수행<br/>Upstage API 호출]

  EXT --> JOIN[페이지 결과 병합<br/>순서 정렬 및 중복 제거]
  OCR --> JOIN

  JOIN --> NORM[텍스트 정규화<br/>공백 줄바꿈 인코딩 정리]
  NORM --> STR[조항 단위 구조화<br/>• 제n조 인식<br/>• 특약 인식<br/>• 페이지 및 조항 메타]
  STR --> CHUNK[청크 분할<br/>조항 경계 우선]
  CHUNK --> EMB[임베딩 생성]
  EMB --> VDB[Vector DB 인덱싱]
  VDB --> DONE[OCR 파이프라인 완료<br/>다음 단계로 전달]

```

```mermaid
%%{init: {"themeVariables": {"fontSize": "10px"}}}%%
graph TD
  U[사용자 문서 업로드<br/>PDF 또는 이미지] --> J[Job 생성 비동기<br/>job id 발급<br/>진행상태 publish]
  J --> S3[원본 저장<br/>처리 완료 후 삭제]

  S3 --> SPLIT[페이지 분할 및 큐잉<br/>페이지 단위 병렬 처리]

  SPLIT --> P1[페이지 처리 워커<br/>텍스트 레이어 감지]
  P1 -->|텍스트 존재| EXT[텍스트 추출<br/>PDF Text Extract]
  P1 -->|텍스트 없음| OCR[OCR 수행<br/>Upstage API 호출]

  EXT --> NORM[텍스트 정규화<br/>공백·줄바꿈·인코딩 정리]
  OCR --> NORM

  NORM --> STR[조항 단위 구조화<br/>• 제n조 인식<br/>• 특약 인식]

  STR --> PROMPT[LLM 프롬프트 구성<br/>계약서 전체 삽입]

```

- 계약서는 스캔본과 텍스트 PDF가 혼재되어 있고 페이지 수가 많아, 단일 OCR 호출 방식만으로는 일관된 품질을 보장하기 어렵다. 이에 따라 분할해 병렬 처리하고, 텍스트 레이어 감지 단계를 통해 불필요한 OCR 호출을 줄여 **처리 지연과 비용을 동시에 절감**하도록 구성하였다.
- 또한 병합과 정규화 단계를 통해 OCR 결과와 텍스트 추출 결과를 하나의 일관된 포맷으로 통합하고, 조항 단위 구조화와 임베딩 생성을 통해 OCR 결과를 **검색과 생성이 가능한 데이터 자산**으로 전환한다.

### 1.2. LLM

**LLM 모델의 경우, 근거 기반 응답 생성을 위한 단계적 처리 구조**로 설계되었다.

```mermaid
graph TD
  U[사용자 입력<br/>• 챗봇 질문<br/>• 체크리스트 키워드<br/>• 쉬운계약서 생성 요청] --> J[Job 생성 비동기<br/>job id 발급<br/>진행상태 publish]
  J --> G1[입력 정규화 및 가드<br/>• 개인정보 탐지<br/>• 문서 범위 확인]
  G1 --> I1[의도 파악<br/>• 질문 유형 분류<br/>• 핵심 엔티티 추출]
  I1 --> Q1[검색 질의 재작성<br/>• 계약서 용어로 정규화<br/>• 검색용 query 생성]
  Q1 --> R1[근거 검색<br/>Vector DB Top k 검색]
  R1 --> P1[근거 패키징<br/>• 조항 단위 묶기<br/>• 중복 제거 및 우선순위]
  P1 --> L1[LLM 생성<br/>근거 기반 결과 생성]
  L1 --> V1{결과 검증 여부}
  V1 -->|실패| FIX[수정 지시 프롬프트<br/>부족한 부분만 보완]
  FIX --> L1
  V1 -->|통과| OUT[최종 출력<br/>v1 Markdown<br/>v2 JSON schema]
  OUT --> SAVE[결과 저장 및 완료 publish]

```

- 계약서 기반 서비스 특성상, LLM이 문서를 그대로 입력받아 답변을 생성할 경우 환각과 형식 불안정 문제가 발생할 가능성이 높다. 이에 따라 본 설계에서는 의도 파악, 검색 질의 재작성, 근거 검색, 근거 패키징을 선행 단계로 두어 LLM이 사용할 정보를 사전에 구조화한다. 이를 통해 답변 생성 단계에서는 **근거 중심의 안정적인 출력**이 가능하도록 한다.
- 또한 결과 검증과 수정 루프를 포함해 누락 항목이나 형식 오류를 자동으로 보완하도록 구성함으로써, LLM 출력의 일관성과 신뢰성을 강화하였다.

---

# 2. 모델·도구·프레임워크 목록, 선택 이유와 기대 효과

### 2.1. LLM : **LGAI EXAONE-3.5 2.4B Instruct**

- 쉬운계약서 자동 생성
- 계약서 기반 Q&A 챗봇
- 라이프스타일 키워드 기반 체크리스트 생성
- 검증 실패 시 수정 지시 반영

임대차 계약서는 법률 용어와 복잡한 문장이 많아, 단순 요약이 아니라 **사용자 눈높이에 맞춘 재해석**이 필수적이다. 자연어 이해와 재작성에 강한 LLM이 핵심 기술이다. RAG와 결합해 근거 기반 응답을 제공함으로써 **신뢰도 높은 쉬운계약서·챗봇·체크리스트**를 구현하고자 한다.

### 2.2. Vector DB : ChromaDB

- 계약서 조항 단위 임베딩 저장
- 문서별·페이지별·조항별 메타데이터 관리
- RAG 단계에서 Top-K 근거 검색

질문에 답하는 것이 아니라 **계약서 조항을 근거로 설명하는 것**이 우리 서비스의 핵심이다. 계약서를 조항 단위로 임베딩하고, 의미 기반 검색이 가능한 Vector DB가 필요하다. Vector DB를 통해 챗봇·쉬운계약서·체크리스트가 **동일한 계약서 지식 베이스를 공유**하게 된다. 결과적으로 사용자는 모든 기능에서 **일관된 기준과 근거를 가진 답변**을 받게 된다.

### 2.3. FastAPI

- AI Job 생성 및 상태 관리 API
- OCR, 임베딩, RAG, LLM 호출을 포함한 AI 파이프라인 실행
- Backend(Spring)와 분리된 AI 전담 서버

AI 처리 시간이 길고, OCR·임베딩·LLM 호출이 연속되는 **장시간 비동기 작업**이 많다. 이러한 작업을 Job 기반으로 안정적으로 관리할 수 있어, AI 기능을 서비스 도메인과 분리하기에 적합하다. 이를 통해 Backend는 사용자 경험과 비즈니스 로직에 집중하고, AI 처리는 **전담 Model API**에서 독립적으로 운영된다. 결과적으로 AI 기능 확장이나 변경이 서비스 전체에 영향을 주지 않는 **유연한 아키텍처**를 기대할 수 있다.

### 2.4. LangChain

- Retriever 구성
- Prompt Template 관리
- LLM 호출 래핑
- Output Parser 및 Schema Validation

LangChain은 질의 이해 → 검색 → 응답 생성으로 이어지는 **직선형 멀티스텝 흐름**을 빠르게 구현할 수 있어, 챗봇과 체크리스트처럼 파이프라인이 비교적 단순한 AI 기능에 적합하다. 프롬프트, Retriever, 후처리 단계를 모듈화하여 각 구성 요소를 독립적으로 개선할 수 있으며, 개발 속도와 유지보수성을 동시에 높일 수 있다.

### 2.5 LangGraph (쉬운계약서)

- 입력 정규화 → 의도 파악 → 질의 재작성 → RAG → 생성 → 검증 → 수정 루프
- OCR 경로/Direct 경로 분기

쉬운계약서는 OCR 스킵 분기, 페이지 병렬 처리, 검증 실패 시 재시도 등 **분기·병합·루프가 필요한 복잡한 문서 파이프라인**이므로, 그래프 기반 워크플로우를 지원하는 LangGraph가 가장 적합하다.

상태(State) 기반으로 각 단계의 결과를 관리함으로써문서 처리 과정을 투명하게 추적할 수 있고, 부분 실패에도 유연하게 대응하는 **안정적인 멀티스텝 파이프라인**을 구축할 수 있다.

---

# 3. 구현 코드의 일부 또는 의사코드

### 3.1. OCR 멀티스텝 파이프라인 의사코드

```python
defrun_ocr_pipeline(업로드_파일):
# 1. job 생성 및 상태 publish
    job_id = create_job()
    publish_status(job_id,"started")

# 2. 원본 저장
    원본_경로 = save_to_object_storage(업로드_파일)

# 3. 페이지 분할
    페이지_리스트 = split_to_pages(원본_경로)# PDF면 페이지, 이미지면 단일 페이지

# 4. 페이지 단위 병렬 처리
defprocess_page(페이지):
if has_text_layer(페이지):# 텍스트 레이어 감지
return extract_text(페이지)# PDF Text Extract
else:
return call_upstage_ocr(페이지)# Upstage API 호출

    페이지_텍스트_리스트 = parallel_map(process_page, 페이지_리스트)

# 5. 병합
    병합_텍스트 = join_pages(페이지_텍스트_리스트)

# 6. 정규화
    정규화_텍스트 = normalize_text(병합_텍스트)

# 7. 조항 단위 구조화
    조항_구조 = build_clause_structure(정규화_텍스트)
# 예: 제n조, 특약, 페이지 메타 등

# 8. 청크 분할
    청크_리스트 = split_by_clause_boundary(조항_구조)

# 9. 임베딩 생성 및 Vector DB 인덱싱
    벡터_리스트 = embed_chunks(청크_리스트)
    index_to_vector_db(벡터_리스트, 청크_리스트)

    publish_status(job_id,"succeeded")
return {
"job id": job_id,
"정규화 텍스트": 정규화_텍스트,
"조항 구조": 조항_구조,
"청크 수":len(청크_리스트),
    }

```

### 3.2. LLM 멀티스텝 체인 의사코드

```python
defrun_llm_chain(사용자_입력, 문서_컨텍스트_키):
    job_id = create_job()
    publish_status(job_id,"started")

# 1. 입력 정규화 및 가드
    clean_input = normalize_user_input(사용자_입력)
if contains_personal_info(clean_input):
        publish_status(job_id,"failed")
return {"job id": job_id,"error":"개인정보 포함"}

# 2. 의도 파악
    intent = classify_intent(clean_input)
    entities = extract_entities(clean_input)

# 3. 검색 질의 재작성
    search_query = rewrite_query_prompt(
        user_input=clean_input,
        intent=intent,
        entities=entities
    )

# 4. 근거 검색
    evidence_list = retrieve_from_vector_db(
        query=search_query,
        context_key=문서_컨텍스트_키,
        top_k=5
    )

# 5. 근거 패키징
    evidence_pack = pack_evidence(evidence_list)# 조항 단위 묶기, 중복 제거

# 6. 생성 및 검증 루프
    draft = generate_answer_prompt(
        user_input=clean_input,
        intent=intent,
        evidence=evidence_pack,
        output_format="markdown"# v1
    )

    ok, problems = validate_output(draft, intent=intent)
    retry =0
while (not ok)and retry <2:
        draft = fix_output_prompt(
            user_input=clean_input,
            intent=intent,
            evidence=evidence_pack,
            draft=draft,
            problems=problems
        )
        ok, problems = validate_output(draft, intent=intent)
        retry +=1

ifnot ok:
        publish_status(job_id,"failed")
return {"job id": job_id,"error":"검증 실패"}

# 7. 최종 출력 및 저장
    result = format_output(draft, version="v1")# v1 markdown
    save_result(job_id, result)
    publish_status(job_id,"succeeded")
return {"job id": job_id,"result": result}

```

### 3.3. 프롬프트 구성 예시 1: 검색 질의 재작성

```
역할
당신은 계약서 검색 질의 작성 도우미이다

입력 정보
• 사용자 입력
• 의도 분류 결과
• 핵심 엔티티

목표
Vector DB에서 관련 조항을 잘 찾을 수 있도록 검색 질의를 한 줄로 만든다

규칙
• 계약서 표현을 우선 사용한다
• 불필요한 수식어는 제거한다
• 핵심 키워드는 유지한다

출력
검색 질의 한 줄만 출력한다

```

### 3.4. 프롬프트 구성 예시 2: 근거 기반 생성 / 수정루프

```
역할
당신은 임대차 계약 지원 어시스턴트이다

입력 정보
• 사용자 입력
• 근거 조항 묶음

목표
근거 조항에 기반해 답변을 생성한다
근거에 없는 내용은 추측하지 않는다

출력 규칙
• v1은 Markdown으로 작성한다
• 필요한 경우 근거 조항 번호를 함께 제시한다
• 근거가 부족하면 부족하다고 명시한다

---

역할
당신은 답변 수정자이다

입력 정보
• 기존 초안
• 발견된 문제 목록
• 근거 조항 묶음

목표
문제 목록을 해결하도록 초안을 최소 변경으로 수정한다
근거에 없는 내용은 추가하지 않는다

출력
수정된 최종 결과만 출력한다

```

---

# 4. 멀티스텝 구조 도입 이점 및 서비스 요구와의 관련성

1.  책임 분리를 통한 품질 안정화

- OCR, 텍스트 정규화, 조항 구조화, 검색, 생성 단계를 분리
- “잘못된 입력 → 잘못된 답변”의 오류 연쇄를 차단
- **근거 기반 결과 품질을 시스템 차원에서 관리**

1. 비동기 Job 기반으로 운영 안정성 확보
    - OCR·임베딩·LLM 호출은 장시간 소요
    - Job 기반 멀티스텝 처리로 타임아웃 방지 및 진행 상황 제공
    - **사용자는 기다림이 아닌 ‘처리 중임’을 인지하는 UX** 확보

3. 검증·수정 루프를 통한 서비스 품질 보장

- 생성 결과를 바로 노출하지 않고 **검증 단계**를 거침
- 형식 오류, 누락, 근거 부족 시 **자동 수정 루프** 수행
- 결과적으로 Markdown / JSON schema 등 **서비스 요구 포맷을 안정적으로 충족**

1. 문서 중심 지식 베이스 재사용
    - OCR·임베딩 완료 후 Vector DB에 인덱싱
    - 이후 챗봇·체크리스트·쉬운계약서에서 **동일 지식 베이스 공유**
    - 응답 속도 개선 / 외부 API 호출 감소 / 운영 비용 절감 등의 효과

5. 페이지 단위 병렬 처리로 확장성 확보

- 계약서는 다페이지 문서가 일반적
- 페이지 단위 병렬 처리 + 결과 병합 구조로 처리 시간 단축 및 트래픽 증가 시 워커 확장 가능
- **실제 서비스 환경에 맞는 성능 스케일링 구조**

| 서비스 요구 | 멀티스텝 구조에서의 해결 방식 |
| --- | --- |
| 근거 기반 설명 필요 | RAG 단계로 계약서 조항을 직접 검색하여 답변 생성 |
| 긴 처리 시간에 대한 UX 문제 | Job 기반 비동기 처리 + 진행상태 publish |
| 결과 형식·정합성 관리 | 생성 이후 검증 단계 + 수정 루프 |
| 여러 기능의 일관성 | 하나의 Vector DB를 공통 지식 베이스로 사용 |
| 트래픽·문서 길이 변동 | 페이지 병렬 처리 + 워커 확장 구조 |