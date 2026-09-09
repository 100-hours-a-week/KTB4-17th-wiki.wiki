<p>작성일 : 2026년 09월 09일<br/><br>
작성자 : lena.cho, yuta.jeong</p>
<h3 data-heading="목차">목차</h3>
<ol>
<li>데이터 설명</li>
<li>보강 설계 전략</li>
<li>데이터 흐름 -색인과 조회</li>
<li>구현 - 검색 · 임베딩 · 인덱싱</li>
<li>검증 계획</li>
<li>예상 효과</li>
<li>서비스 적용 방식</li>
</ol>
<hr>
<h2 data-heading="1. 데이터 설명">1. 데이터 설명</h2>
<p><strong>사용 데이터</strong> : 관상·명리 문헌 지식</p>
<p><strong>상세 설명</strong> : 결정적 엔진이 산출한 계측값(이마 폭 비, 턱선 각도)과 간지(일간·십신·오행 분포)를 사람이 읽는 해석으로 옮기는 규칙을 문헌에서 수집한 데이터</p>
<p><strong>수집 채널</strong> :</p>

계층 | 내용 | 저작권
-- | -- | --
고전 원문 | 관상 - 마의상법, 유장상법, 신상전편명리 - 연해자평, 삼명통회, 자평진전 | 만료(PD) · 사용 가능
지식 카드 | 위 원문을 읽고 직접 작성한 해석 규칙 카드 | 자사 저작물
현대 출판 서적 | - | 본문 임베딩 금지. 읽고 규칙만 추출해 카드로 재작성


<h3 data-heading="RAG">RAG</h3>
<p>계측 라벨을 문헌 카드에서 검색합니다. <strong>Rule-Based로 갈 수 없는 이유</strong>는 같은 개념이 문헌마다 다르게 표현되어 있기 때문입니다.</p>
<ul>
<li>"이마가 넓다" = "천정(天庭)이 넓다" = "액각이 풍륭하다"</li>
<li>"일간이 약하다" = "신약(身弱)하다" = "일주가 무근(無根)하다"</li>
</ul>
<h3 data-heading="KAG">KAG</h3>
<p>사주는 오행 상생·상극, 천간 합·충 등으로 이루어짐 -> <strong>그래프 구조</strong></p>
<pre><code class="language-json">{
  "saju_graph": {
    "갑목": {
      "parent": "목",
      "generates": "화",
      "controls": "토",
      "conflicts": ["경금"],
      "combines": ["기토"]
    },
    "목": {
      "children": ["갑목", "을목"],
      "excess": "고집 · 경직",
      "deficient": "결단 부족"
    }
  }
}
</code></pre>
<p>일간 "갑목"으로 검색하면 갑목 카드뿐 아니라 <strong>상위 오행(목) 일반 카드</strong>, 궁합에서는 <strong>상극 관계(경금) 카드</strong>까지 함께 끌어옵니다. 관상도 오행 5분류가 상위 계층이라 같은 구조를 씁니다.</p>
<hr>
<h2 data-heading="3. 데이터 흐름 - 색인과 조회">3. 데이터 흐름 - 색인과 조회</h2>
<h3 data-heading="3-1) 오프라인 색인 (배치 · 사용자 요청 경로 밖)">3-1) 오프라인 색인 (배치 · 사용자 요청 경로 밖)</h3>
<pre><code class="language-mermaid">flowchart LR
    SRC["원천 자료&#x3C;br/>고전 원문 · 라이선스 확보본&#x3C;br/>내부 편집 지식 카드"] --> N1["반입 심사&#x3C;br/>라이선스 등급 판정&#x3C;br/>결정적"]
    N1 --> N2["정규화&#x3C;br/>한자 · 이체자 통일&#x3C;br/>국역문 병기"]
    N2 --> N3["청킹&#x3C;br/>절 단위 · 카드 1장=1청크"]
    N3 --> N4["메타데이터 태깅&#x3C;br/>part · element · day_master&#x3C;br/>relation · topic"]
    N4 --> N5["임베딩 생성&#x3C;br/>BGE-M3 dense + sparse"]
    N5 --> N6["knowledge_chunk 적재&#x3C;br/>HNSW 인덱스 구축"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class N5 model
    class SRC,N1,N2,N3,N4,N6 rule
</code></pre>
<ul>
<li>색인은 <code>ai-worker</code>의 <strong>배치 커맨드</strong>로 돌립니다. </li>
<li>메타데이터 태깅은 필요에 따라 직접 라벨링합니다. </li>
</ul>
<h3 data-heading="3-2) 온라인 조회 (요청 경로)">3-2) 온라인 조회 (요청 경로)</h3>
<pre><code class="language-mermaid">flowchart LR
    Q["결정적 엔진 산출물&#x3C;br/>계측 라벨 · 간지 · 오행 분포"] --> K["query_key 생성&#x3C;br/>정렬된 태그 조합 문자열&#x3C;br/>결정적"]
    K --> C{"검색 캐시&#x3C;br/>정확 일치"}
    C -- 적중 --> B
    C -- 미적중 --> F["① 메타데이터 필터&#x3C;br/>태그 정확 일치&#x3C;br/>SQL WHERE"]
    F --> V["② 하이브리드 스코어&#x3C;br/>dense 코사인 + sparse 어휘&#x3C;br/>pgvector HNSW"]
    V --> R["③ 축별 상한 적용&#x3C;br/>부위·주제당 k건&#x3C;br/>토큰 예산 절단"]
    R --> B["근거 블록 조립&#x3C;br/>chunk_id 부착"]
    B --> M["agent&#x3C;br/>face-interpret · saju-narrate&#x3C;br/>compat-report"]
    M --> P["postprocessor&#x3C;br/>인용 검증 · 복창 검사&#x3C;br/>결정적"]
    P --> OUT["summary · detailResult"]

    classDef model fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#4A1B0C
    classDef rule fill:#EAF3EA,stroke:#4A7C4A,color:#1E3A1E
    class M model
    class Q,K,F,V,R,B,P,C rule
</code></pre>
<ul>
<li>① 필터만으로 후보가 k건 이하로 떨어지면 ②를 건너뜁니다. </li>
<li>사주는 일간 10종 × 오행 편중 패턴이라 대부분 이 경로로 끝나 <strong>임베딩 호출이 발생하지 않습니다.</strong></li>
</ul>
<h3 data-heading="3-3) 기존 파이프라인의 삽입 지점">3-3) 기존 파이프라인의 삽입 지점</h3>

파이프라인 | 삽입 위치 | 새 노드 | 진행률 재배치
-- | -- | -- | --
관상 | ⑥ 계측값 검증 뒤, ⑦ 해석 LLM 앞 | retrieve_face_refs | ⑥ 60% → 신규 65% → ⑦ 80%
사주 | ③ 오행 집계 뒤, ④ 프롬프트 조립 앞 | retrieve_saju_refs | ③ 40% → 신규 45% → ⑤ 90%
궁합 | ② 입력 조립 뒤, ③ 문장화 앞 | retrieve_compat_refs | 동기 · 진행률 없음


<ul>
<li>미탐 보다는 오탐에 더 중점을 두고 파악</li>
</ul>


---
## 6. 예상 효과

- **같은 계측값·같은 간지에 같은 전거**가 붙어 해석 골자가 고정됩니다. 지금은 호출마다 해석이 흔들립니다.
- 지식 개정이 프롬프트 수정이 아니라 **카드 수정 + 재색인 배치**로 끝납니다.
- 클레임이 들어왔을 때 **어떤 카드에서 나온 문장인지 `retrieval_log`로 추적**할 수 있습니다. 파인튜닝을 택하지 않은 가장 큰 이유입니다.
- 카드가 330장으로 작기 때문에 **RAG/KAG 차이가 지표상 크지 않다면 리소스가 적은 RAG만 쓸 가능성**도 있습니다. 그래프 구성·유지 비용이 붙기 때문입니다.
- 지연 증가는 검색 자체(캐시 적중 ~1ms, 미적중 시 p95 150ms)보다 **근거 1,500토큰이 붙어 늘어나는 prefill이 더 큽니다.** P7·P8은 Job이라 여유가 있고, 동기 15초인 P12·P13은 p95 증가 500ms를 수용 한계로 둡니다.

---

## 7. 서비스 적용 방식

- 실시간으로 문헌을 검색하는 것이 아니라 **지식 카드를 미리 색인해두고**, 요청 경로에서는 태그 조회 + 캐시로 끝냅니다.
- 검색이 0건이거나 실패하면 **빈 근거로 진행**합니다. 지식 베이스 장애가 관상·사주 기능 전체 중단이 되면 안 됩니다.
- 도입은 **P8 사주 → P7 관상 → P12·P13 궁합** 순입니다. 사주가 검색 축이 3개로 단순하고 Job이라 지연 여유가 커서 골든셋 라벨링과 실패 흡수가 가장 쉽습니다.
- v1은 태그 검색 + 벡터 보조로 **지표 확보에 집중**하고, v2에서 카드에 유파·신뢰도 메타를 붙여 가중치를 조정할 계획입니다.

예시)

```
v1 : {"part": "forehead", "shape": "wide"}
v2 : {"part": "forehead", "shape": "wide", "school": "마의상법", "confidence": "상"}
```
