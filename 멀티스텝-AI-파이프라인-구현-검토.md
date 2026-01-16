<h2>1. 설계한 멀티스텝 체인/파이프라인의 다이어그램</h2>
<h3>1-1. OCR</h3>
<p>단순 텍스트 추출을 넘어, <strong>LLM이 활용 가능한 구조화된 입력을 안정적으로 생성하기 위한 문서 처리 체인</strong>으로 설계하였다.</p>
<pre><code class="language-mermaid">graph TD
  U[사용자 문서 업로드&lt;br/&gt;PDF 또는 이미지] --&gt; J[Job 생성 비동기&lt;br/&gt;job id 발급&lt;br/&gt;진행상태 publish]
  J --&gt; S3[원본 저장&lt;br/&gt;정책에 따라 일정시간 후 삭제]

  S3 --&gt; SPLIT[페이지 분할 및 큐잉&lt;br/&gt;페이지 단위 병렬 처리]

  SPLIT --&gt; P1[페이지 처리 워커&lt;br/&gt;텍스트 레이어 감지]
  P1 --&gt;|텍스트 존재| EXT[텍스트 추출&lt;br/&gt;PDF Text Extract]
  P1 --&gt;|텍스트 없음| OCR[OCR 수행&lt;br/&gt;Upstage API 호출]

  EXT --&gt; JOIN[페이지 결과 병합&lt;br/&gt;순서 정렬 및 중복 제거]
  OCR --&gt; JOIN

  JOIN --&gt; NORM[텍스트 정규화&lt;br/&gt;공백 줄바꿈 인코딩 정리]
  NORM --&gt; STR[조항 단위 구조화&lt;br/&gt;• 제n조 인식&lt;br/&gt;• 특약 인식&lt;br/&gt;• 페이지 및 조항 메타]
  STR --&gt; CHUNK[청크 분할&lt;br/&gt;조항 경계 우선]
  CHUNK --&gt; EMB[임베딩 생성]
  EMB --&gt; VDB[Vector DB 인덱싱]
  VDB --&gt; DONE[OCR 파이프라인 완료&lt;br/&gt;다음 단계로 전달]

</code></pre>
<ul>
<li>계약서는 스캔본과 텍스트 PDF가 혼재되어 있고 페이지 수가 많아, 단일 OCR 호출 방식만으로는 일관된 품질을 보장하기 어렵다. 이에 따라 분할해 병렬 처리하고, 텍스트 레이어 감지 단계를 통해 불필요한 OCR 호출을 줄여 <strong>처리 지연과 비용을 동시에 절감</strong>하도록 구성하였다.</li>
<li>또한 병합과 정규화 단계를 통해 OCR 결과와 텍스트 추출 결과를 하나의 일관된 포맷으로 통합하고, 조항 단위 구조화와 임베딩 생성을 통해 OCR 결과를 <strong>검색과 생성이 가능한 데이터 자산</strong>으로 전환한다.</li>
</ul>
<h3>1-2. LLM</h3>
<p><strong>LLM 모델의 경우, 근거 기반 응답 생성을 위한 단계적 처리 구조</strong>로 설계되었다.</p>
<pre><code class="language-mermaid">graph TD
  U[사용자 입력&lt;br/&gt;• 챗봇 질문&lt;br/&gt;• 체크리스트 키워드&lt;br/&gt;• 쉬운계약서 생성 요청] --&gt; J[Job 생성 비동기&lt;br/&gt;job id 발급&lt;br/&gt;진행상태 publish]
  J --&gt; G1[입력 정규화 및 가드&lt;br/&gt;• 개인정보 탐지&lt;br/&gt;• 문서 범위 확인]
  G1 --&gt; I1[의도 파악&lt;br/&gt;• 질문 유형 분류&lt;br/&gt;• 핵심 엔티티 추출]
  I1 --&gt; Q1[검색 질의 재작성&lt;br/&gt;• 계약서 용어로 정규화&lt;br/&gt;• 검색용 query 생성]
  Q1 --&gt; R1[근거 검색&lt;br/&gt;Vector DB Top k 검색]
  R1 --&gt; P1[근거 패키징&lt;br/&gt;• 조항 단위 묶기&lt;br/&gt;• 중복 제거 및 우선순위]
  P1 --&gt; L1[LLM 생성&lt;br/&gt;근거 기반 결과 생성]
  L1 --&gt; V1{결과 검증 여부}
  V1 --&gt;|실패| FIX[수정 지시 프롬프트&lt;br/&gt;부족한 부분만 보완]
  FIX --&gt; L1
  V1 --&gt;|통과| OUT[최종 출력&lt;br/&gt;v1 Markdown&lt;br/&gt;v2 JSON schema]
  OUT --&gt; SAVE[결과 저장 및 완료 publish]

</code></pre>
<ul>
<li>계약서 기반 서비스 특성상, LLM이 문서를 그대로 입력받아 답변을 생성할 경우 환각과 형식 불안정 문제가 발생할 가능성이 높다. 이에 따라 본 설계에서는 의도 파악, 검색 질의 재작성, 근거 검색, 근거 패키징을 선행 단계로 두어 LLM이 사용할 정보를 사전에 구조화한다. 이를 통해 답변 생성 단계에서는 <strong>근거 중심의 안정적인 출력</strong>이 가능하도록 한다.</li>
<li>또한 결과 검증과 수정 루프를 포함해 누락 항목이나 형식 오류를 자동으로 보완하도록 구성함으로써, LLM 출력의 일관성과 신뢰성을 강화하였다.</li>
</ul>
<hr>
<h1>2. 모델·도구·프레임워크 목록, 선택 이유와 기대 효과</h1>
<h3>2.1 LLM (대형 언어 모델)</h3>
<ul>
<li>쉬운계약서 자동 생성</li>
<li>계약서 기반 Q&amp;A 챗봇</li>
<li>라이프스타일 키워드 기반 체크리스트 생성</li>
<li>검증 실패 시 수정 지시 반영</li>
</ul>
<p>임대차 계약서는 법률 용어와 복잡한 문장이 많아, 단순 요약이 아니라 <strong>사용자 눈높이에 맞춘 재해석</strong>이 필수적이다. 자연어 이해와 재작성에 강한 LLM이 핵심 기술이다. RAG와 결합해 근거 기반 응답을 제공함으로써 <strong>신뢰도 높은 쉬운계약서·챗봇·체크리스트</strong>를 구현하고자 한다.</p>
<h3>2.2 Vector DB</h3>
<ul>
<li>계약서 조항 단위 임베딩 저장</li>
<li>문서별·페이지별·조항별 메타데이터 관리</li>
<li>RAG 단계에서 Top-K 근거 검색</li>
</ul>
<p>질문에 답하는 것이 아니라 <strong>계약서 조항을 근거로 설명하는 것</strong>이 우리 서비스의 핵심이다. 계약서를 조항 단위로 임베딩하고, 의미 기반 검색이 가능한 Vector DB가 필요하다. Vector DB를 통해 챗봇·쉬운계약서·체크리스트가 <strong>동일한 계약서 지식 베이스를 공유</strong>하게 된다. 결과적으로 사용자는 모든 기능에서 <strong>일관된 기준과 근거를 가진 답변</strong>을 받게 된다.</p>
<h3>2.3 FastAPI</h3>
<ul>
<li>AI Job 생성 및 상태 관리 API</li>
<li>OCR, 임베딩, RAG, LLM 호출을 포함한 AI 파이프라인 실행</li>
<li>Backend(Spring)와 분리된 AI 전담 서버</li>
</ul>
<p>AI 처리 시간이 길고, OCR·임베딩·LLM 호출이 연속되는 <strong>장시간 비동기 작업</strong>이 많다. 이러한 작업을 Job 기반으로 안정적으로 관리할 수 있어, AI 기능을 서비스 도메인과 분리하기에 적합하다. 이를 통해 Backend는 사용자 경험과 비즈니스 로직에 집중하고, AI 처리는 <strong>전담 Model API</strong>에서 독립적으로 운영된다. 결과적으로 AI 기능 확장이나 변경이 서비스 전체에 영향을 주지 않는 <strong>유연한 아키텍처</strong>를 기대할 수 있다.</p>
<h3>2.4 LangChain</h3>
<ul>
<li>Retriever 구성</li>
<li>Prompt Template 관리</li>
<li>LLM 호출 래핑</li>
<li>Output Parser 및 Schema Validation</li>
</ul>
<p>LangChain은 질의 이해 → 검색 → 응답 생성으로 이어지는 <strong>직선형 멀티스텝 흐름</strong>을 빠르게 구현할 수 있어, 챗봇과 체크리스트처럼 파이프라인이 비교적 단순한 AI 기능에 적합하다. 프롬프트, Retriever, 후처리 단계를 모듈화하여 각 구성 요소를 독립적으로 개선할 수 있으며, 개발 속도와 유지보수성을 동시에 높일 수 있다.</p>
<h3>2.5 LangGraph (쉬운계약서)</h3>
<ul>
<li>입력 정규화 → 의도 파악 → 질의 재작성 → RAG → 생성 → 검증 → 수정 루프</li>
<li>OCR 경로/Direct 경로 분기</li>
</ul>
<p>쉬운계약서는 OCR 스킵 분기, 페이지 병렬 처리, 검증 실패 시 재시도 등 <strong>분기·병합·루프가 필요한 복잡한 문서 파이프라인</strong>이므로, 그래프 기반 워크플로우를 지원하는 LangGraph가 가장 적합하다.</p>
<p>상태(State) 기반으로 각 단계의 결과를 관리함으로써문서 처리 과정을 투명하게 추적할 수 있고, 부분 실패에도 유연하게 대응하는 <strong>안정적인 멀티스텝 파이프라인</strong>을 구축할 수 있다.</p>
<hr>
<h1>3. 구현 코드의 일부 또는 의사코드</h1>
<h3>3-1. OCR 멀티스텝 파이프라인 의사코드</h3>
<pre><code class="language-python">defrun_ocr_pipeline(업로드_파일):
# 1. job 생성 및 상태 publish
    job_id = create_job()
    publish_status(job_id,&quot;started&quot;)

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

    publish_status(job_id,&quot;succeeded&quot;)
return {
&quot;job id&quot;: job_id,
&quot;정규화 텍스트&quot;: 정규화_텍스트,
&quot;조항 구조&quot;: 조항_구조,
&quot;청크 수&quot;:len(청크_리스트),
    }

</code></pre>
<h3>3-2. LLM 멀티스텝 체인 의사코드</h3>
<pre><code class="language-python">defrun_llm_chain(사용자_입력, 문서_컨텍스트_키):
    job_id = create_job()
    publish_status(job_id,&quot;started&quot;)

# 1. 입력 정규화 및 가드
    clean_input = normalize_user_input(사용자_입력)
if contains_personal_info(clean_input):
        publish_status(job_id,&quot;failed&quot;)
return {&quot;job id&quot;: job_id,&quot;error&quot;:&quot;개인정보 포함&quot;}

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
        output_format=&quot;markdown&quot;# v1
    )

    ok, problems = validate_output(draft, intent=intent)
    retry =0
while (not ok)and retry &lt;2:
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
        publish_status(job_id,&quot;failed&quot;)
return {&quot;job id&quot;: job_id,&quot;error&quot;:&quot;검증 실패&quot;}

# 7. 최종 출력 및 저장
    result = format_output(draft, version=&quot;v1&quot;)# v1 markdown
    save_result(job_id, result)
    publish_status(job_id,&quot;succeeded&quot;)
return {&quot;job id&quot;: job_id,&quot;result&quot;: result}

</code></pre>
<h3>3-3. 프롬프트 구성 예시 1: 검색 질의 재작성</h3>
<pre><code>역할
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

</code></pre>
<h3>3-4. 프롬프트 구성 예시 2: 근거 기반 생성 / 수정루프</h3>
<pre><code>역할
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

</code></pre>
<hr>
<h1>4. 멀티스텝 구조 도입 이점 및 서비스 요구와의 관련성</h1>
<ol>
<li>책임 분리를 통한 품질 안정화</li>
</ol>
<ul>
<li>OCR, 텍스트 정규화, 조항 구조화, 검색, 생성 단계를 분리</li>
<li>“잘못된 입력 → 잘못된 답변”의 오류 연쇄를 차단</li>
<li><strong>근거 기반 결과 품질을 시스템 차원에서 관리</strong></li>
</ul>
<ol>
<li>
<p>비동기 Job 기반으로 운영 안정성 확보</p>
<ul>
<li>OCR·임베딩·LLM 호출은 장시간 소요</li>
<li>Job 기반 멀티스텝 처리로 타임아웃 방지 및 진행 상황 제공</li>
<li><strong>사용자는 기다림이 아닌 ‘처리 중임’을 인지하는 UX</strong> 확보</li>
</ul>
</li>
<li>
<p>검증·수정 루프를 통한 서비스 품질 보장</p>
</li>
</ol>
<ul>
<li>생성 결과를 바로 노출하지 않고 <strong>검증 단계</strong>를 거침</li>
<li>형식 오류, 누락, 근거 부족 시 <strong>자동 수정 루프</strong> 수행</li>
<li>결과적으로 Markdown / JSON schema 등 <strong>서비스 요구 포맷을 안정적으로 충족</strong></li>
</ul>
<ol>
<li>
<p>문서 중심 지식 베이스 재사용</p>
<ul>
<li>OCR·임베딩 완료 후 Vector DB에 인덱싱</li>
<li>이후 챗봇·체크리스트·쉬운계약서에서 <strong>동일 지식 베이스 공유</strong></li>
<li>응답 속도 개선 / 외부 API 호출 감소 / 운영 비용 절감 등의 효과</li>
</ul>
</li>
<li>
<p>페이지 단위 병렬 처리로 확장성 확보</p>
</li>
</ol>
<ul>
<li>계약서는 다페이지 문서가 일반적</li>
<li>페이지 단위 병렬 처리 + 결과 병합 구조로 처리 시간 단축 및 트래픽 증가 시 워커 확장 가능</li>
<li><strong>실제 서비스 환경에 맞는 성능 스케일링 구조</strong></li>
</ul>

서비스 요구 | 멀티스텝 구조에서의 해결 방식
-- | --
근거 기반 설명 필요 | RAG 단계로 계약서 조항을 직접 검색하여 답변 생성
긴 처리 시간에 대한 UX 문제 | Job 기반 비동기 처리 + 진행상태 publish
결과 형식·정합성 관리 | 생성 이후 검증 단계 + 수정 루프
여러 기능의 일관성 | 하나의 Vector DB를 공통 지식 베이스로 사용
트래픽·문서 길이 변동 | 페이지 병렬 처리 + 워커 확장 구조


<!-- notionvc: 762102ba-5ff3-4a78-ade1-335906af6a4e -->