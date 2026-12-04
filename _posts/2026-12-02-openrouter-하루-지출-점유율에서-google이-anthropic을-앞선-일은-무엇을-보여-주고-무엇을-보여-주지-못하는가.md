---
title: "OpenRouter 하루 지출 점유율에서 Google이 Anthropic을 앞선 일은 무엇을 보여 주고 무엇을 보여 주지 못하는가"
date: 2026-12-02 20:00:00 +0900
categories: [AI,  Model]
mermaid: [True]
tags: [AI,  OpenRouter,  Gemini-4-Neon,  Opus-5.5,  Fable-5.2,  Claude.write]
---


**2026년 11월 29일 일별 지출 점유율(약 51% 대 49%)의 측정 범위, Gemini 4 Neon의 출시·가격·제공 경로, 표시 가격과 실제 단가의 차이, Claude Opus 5.5·Fable 5.2와의 가격·성능 대조, Vercel·Menlo 등 다른 시장 자료와의 비교, 게시글 주장별 사실 확인과 직접 평가 절차**

---

## 1. 이 문서가 다루는 것

이 문서는 페이스북에서 공유된 한 [게시글](https://www.facebook.com/share/p/1FSDGeYwUs/)과, 그 안에 인용된 [OpenRouter의 발표](https://x.com/openrouter/status/2127441848339988867), 그리고 함께 전달된 [Gemini 4 Neon 모델 페이지](https://openrouter.ai/google/gemini-4-neon)의 내용을 풀어 설명하고 사실 여부를 따져 본다. 

바깥쪽 글은 "클로드 모델 시대에서 제미나이 모델 시대로 넘어가고 있습니다", "써봐야 좋은 것을 알 수 있습니다", "탁월한 선택 …"이라고 적었다. 인용된 안쪽 글은 "오픈라우터에서 처음으로 제미나이 모델 사용량이 클로드 모델 사용량을 넘었군요"라고 적고 출처로 OpenRouter의 X 게시물 링크를 달았다. OpenRouter의 원래 게시물은 전날 OpenRouter 이용자들이 Anthropic 모델보다 Google 모델에 더 많은 돈을 썼으며 이는 2026년 들어 처음이라는 내용이고, Google이 플랫폼 전체에서도 지출 기준 1위 모델 제작사였다고 덧붙인 뒤 Gemini 4 Neon을 써 보라는 링크로 끝난다. 함께 전달된 모델 페이지는 Gemini 4 Neon의 개요, 제공업체별 가격, 평균 실질 가격, 속도, 오류율, 캐시 적중률, 가용률을 담고 있다.

세 겹의 글을 지나면서 표현이 조금씩 달라진다는 점이 이 문서의 출발점이다. OpenRouter는 "지출(spend)"이라는 말을 썼고, 안쪽 글은 이를 "사용량"으로 바꿨으며, 바깥쪽 글은 이를 "시대의 전환"이라는 해석으로 확장했다. 이 세 가지는 서로 다른 주장이므로 하나씩 나누어 확인한다.

```mermaid
flowchart TD
    A["OpenRouter의 발표<br/>11월 29일 하루, Google 모델 지출이<br/>Anthropic 모델 지출을 넘음(2026년 들어 처음)"]
    B["김성완 님의 인용<br/>제미나이 '사용량'이 클로드 '사용량'을 넘었다"]
    C["김헌기 님의 공유<br/>클로드 시대에서 제미나이 시대로 넘어가고 있다"]
    A -->|"지출 → 사용량으로 표현이 바뀜"| B
    B -->|"하루의 숫자 → 시대 전환이라는 해석"| C
```

확인 과정에서의 한계도 먼저 밝혀 둔다. 페이스북 게시글과 X 게시물은 두 곳 모두 자동 접근이 허용되지 않아 원문을 직접 열지 못했다. 그래서 게시글 내용은 전달받은 본문을 기준으로 삼았고, OpenRouter 발표의 내용은 이를 인용한 여러 매체의 보도(The New Stack, AI Brief, MLQ.ai, Dealroom, FourWeekMBA, DigitalToday)로 교차 확인했다. 반면 OpenRouter의 Gemini 4 Neon 모델 페이지, OpenRouter의 데이터 뉴스레터, Google의 공식 발표문은 직접 열어 확인했다. 또 이 문서를 쓰는 Claude는 비교 대상인 Anthropic이 만든 모델이다. 한쪽 당사자라는 점을 알리는 것이 공정하다고 보아 밝히며, 아래의 수치는 모두 출처가 있는 것만 사용했다.

---

## 2. 이 그래프는 정확히 무엇을 재고 있는가

### 2.1 OpenRouter란

OpenRouter는 개발자가 하나의 API 주소로 수백 개의 AI 모델을 호출할 수 있게 해 주는 중개 서비스다. 개발자는 모델 이름만 바꿔 Anthropic, Google, OpenAI, 중국 업체의 모델 등을 같은 방식으로 쓰고, 요금은 OpenRouter를 통해 낸다. 한 모델을 여러 제공업체(예: Google AI Studio와 Google Vertex)가 서빙할 때는 OpenRouter가 가격·속도·안정성에 따라 요청을 나누어 보낸다. 그래서 이 플랫폼의 데이터는 "개발자들이 어떤 모델로 얼마나 빨리 갈아타는가"를 보는 지표로 자주 인용된다. 다만 전 세계 AI 사용 전체가 아니라 이 중개 서비스를 거치는 사용만 반영한다.

### 2.2 그래프를 읽는 법

그래프의 제목은 전날 OpenRouter 이용자들이 2026년 들어 처음으로 Anthropic 모델보다 Google 모델에 더 많이 썼다는 문장이고, 부제는 "10월 1일 이후 OpenRouter에서 Google과 Anthropic 모델에 쓴 달러의 일별 비중"이다. 막대는 하루마다 하나씩 있고, 막대 전체가 100%이며, 아래쪽 파란 부분이 Google, 위쪽 주황 부분이 Anthropic이다. 50% 지점에 점선이 있고, 아래쪽에 Argon, Carbon, Hydrogen, Neon이라는 Google 모델의 출시 시점 표시가 붙어 있다. 마지막 막대는 11월 29일이다.

여기서 반드시 알아야 할 점이 세 가지 있다.

**첫째, 재는 대상은 사용량이 아니라 달러다.** 같은 양의 토큰(AI가 읽고 쓰는 글자 단위)을 써도 모델 단가가 다르면 지출 비중은 달라진다. 이 차이는 OpenRouter 스스로 공개한 자료에서도 크다. OpenRouter 데이터 담당자 Peter Walker가 10월 31일 게시한 그래프에 따르면 OpenAI와 Anthropic 두 회사만 놓고 볼 때 Anthropic은 토큰의 48%, 지출의 66%를 차지했다(FourWeekMBA, 2026년 10월 31일 자 정리). 9월에는 반대 방향의 사례가 있었다. OpenRouter 뉴스레터 "Inferred" 창간호(2026년 9월 22일)에 따르면 9월 14일 주에 OpenAI는 두 회사 토큰의 78%를 차지했지만 지출은 9월 7일 주에 막 50%를 넘긴 수준이었다. 즉 토큰 점유와 달러 점유는 쉽게 20~30%포인트씩 벌어진다. 따라서 "지출이 넘었다"를 "사용량이 넘었다"로 읽는 것은 정확하지 않다. 이번 11월 29일의 Google 대 Anthropic 토큰 비교는 이번 조사에서 확인하지 못했다.

**둘째, 비교 범위는 두 회사뿐이다.** 막대가 100%가 되는 것은 Google과 Anthropic 두 곳만 합쳤기 때문이다. OpenAI, 중국 업체, 기타 오픈 가중치 모델은 이 그래프의 분모에 들어 있지 않다. FourWeekMBA(2026년 11월 30일)도 이 점을 짚어 이 51%가 Google의 전체 지출 점유율이 아니라고 정리했다. 다만 OpenRouter는 게시물 본문에서 Google이 하루 전체 지출 기준으로도 1위 모델 제작사였다고 따로 말했다. 이 부분은 달러 금액이나 점유율 없이 순위만 공개되었다(MLQ.ai, 2026년 11월 30일 보도).

**셋째, "Google"은 모델 하나가 아니라 Google의 모든 모델이다.** 여기에는 Gemini 4 시리즈 외에도 Gemini 3.8 Flash, 그림 생성(Nano Banana 2.1), 영상 생성(Gemini Omni), 음성 모델 등이 포함될 수 있다. 마찬가지로 "Anthropic"도 Claude의 모든 모델 합계다. Dealroom의 요약은 Google 1위가 Gemini 4 Neon 주도로 이루어졌다고 전하지만, Google 지출 중 Neon의 비중은 공개되지 않았다.

```mermaid
flowchart LR
    U["개발자·앱·에이전트 도구"] --> R["OpenRouter<br/>하나의 API"]
    R --> A["Anthropic 모델 전체"]
    R --> G["Google 모델 전체"]
    R --> O["OpenAI 모델"]
    R --> X["중국 업체·오픈 가중치 등"]
    A --> S["하루 지출 달러 합계"]
    G --> S
    S --> P["그래프: Google + Anthropic을<br/>합쳐 100%로 놓고 비율 계산"]
    O --> N["이 그래프에서는 제외"]
    X --> N
```

### 2.3 이번에 확인된 숫자

11월 29일 Google의 비중은 두 회사 합계의 약 51% 안팎이다. Lapaas Voice는 약 51.5%로, FourWeekMBA는 약 51%로 적었고 두 곳 모두 그래프를 눈으로 읽은 근사치라는 점을 밝혔다. OpenRouter는 정확한 달러 금액이나 비율을 숫자로 공개하지 않았다(MLQ.ai). 전날인 11월 28일은 50%에 근접했지만 넘지 못했다고 FourWeekMBA는 읽었다. 즉 50%를 넘은 날은 이 기간 중 11월 29일 하루였고, The New Stack의 표제도 "하루 동안만(for just one day)"이라고 적었다. 이 날이 일요일이었다는 점은 확인되지만, 요일 효과가 있었는지를 다룬 자료는 찾지 못했다. 일 단위 집계의 시간대 기준도 공개 자료에서 확인하지 못했다.

---

## 3. 11월 29일에 이르기까지의 흐름

### 3.1 Google의 몫은 어떻게 변했나

그래프 판독과 보도를 합치면 다음과 같다. 모두 근사치다.

| 시기 | Google의 몫(Google + Anthropic 합계 대비) | 출처와 성격 |
|---|---|---|
| 10월 초 | 약 32% | AI Brief(2026년 11월 30일), TechStartups의 그래프 판독 인용 |
| 10월 중순 | 약 20%로 하락 | AI Brief, FourWeekMBA의 그래프 판독 |
| 11월 하순 | 40%에 접근 | Lapaas Voice(2026년 11월 30일) |
| 11월 28일 | 50% 직전 | FourWeekMBA |
| 11월 29일 | 약 51~51.5%(하루) | Lapaas Voice, FourWeekMBA |

그래프에 붙은 출시 표시는 Argon(10월 중순), Carbon(11월 중순 직전), Hydrogen(11월 중순), Neon(11월 중순 이후)이다. 공식 일정과 대조하면 Argon은 9월 30일 공개되고 10월 13일 일반 제공되었으며(Let's Data Science), Neon은 11월 18일 출시되었다(Google 공식 발표). Carbon과 Hydrogen의 시점은 자료마다 조금씩 다르다. Lapaas Voice는 각각 11월 10일, 11월 12일로 적었고, Decrypt를 인용한 다른 글은 Carbon을 10월 28일 단계 공개로 소개했다. 9to5Google(2026년 11월 18일)은 Neon이 "지난주의 Carbon과 Hydrogen 출시"에 이어 나왔다고 적었다. Carbon은 단계적으로 공개되었다가 11월 초중순에 폭넓게 제공되었다고 읽는 것이 가장 무난하다.

### 3.2 앞선 두 번의 역전

OpenRouter에서 "누가 누구를 앞섰다"는 소식은 이번이 처음이 아니다. 최근 몇 달의 흐름을 연결하면 이번 일의 위치가 보인다.

| 시점 | 일어난 일 | 출처 |
|---|---|---|
| 2024~2025년 | Anthropic이 OpenAI와의 합계 지출에서 대체로 75~80% 유지 | AI Weekly(2026년 9월), OpenRouter 데이터 인용 |
| 2026년 9월 7일 주 | OpenAI가 Anthropic과의 합계 지출에서 50%를 넘음(2024년 2월 이후 처음) | OpenRouter 뉴스레터 Inferred(2026년 9월 22일) |
| 2026년 10월 31일 | OpenAI·Anthropic 합계 지출에서 Anthropic이 다시 약 66%, Walker는 Opus 5.5가 흐름을 되돌렸다고 설명 | FourWeekMBA(2026년 10월 31일) |
| 2026년 11월 23일 보고 | 직전 주 Google 지출이 OpenAI를 넘음 | AI Brief, The New Stack |
| 2026년 11월 29일 | Google 일일 지출이 Anthropic을 넘음(2026년 들어 처음) | OpenRouter, 여러 매체 |

```mermaid
flowchart TD
    A["2024~2025<br/>Anthropic이 OpenAI와의 지출 합계에서 75~80%"] --> B["2026년 9월 7일 주<br/>OpenAI 50% 돌파(GPT-6 Astra 등)"]
    B --> C["2026년 10월 말<br/>Opus 5.5 이후 Anthropic이 다시 약 66%"]
    C --> D["2026년 11월 18일<br/>Gemini 4 Neon 출시"]
    D --> E["2026년 11월 23일 보고<br/>Google이 OpenAI를 주간 지출에서 앞섬"]
    E --> F["2026년 11월 29일<br/>Google이 Anthropic을 하루 앞섬"]
```

이 표에서 읽을 수 있는 가장 분명한 사실은 **모델 출시 직후 지출 점유율이 몇 주 단위로 크게 움직인다**는 것이다. 한 회사가 오래 선두를 유지하던 2024~2025년과 달리 2026년 가을에는 신모델이 나올 때마다 비중이 출렁였다. 이 일이 구조적 전환인지 일시적 출렁임인지는 8장에서 다시 다룬다.

---

## 4. Gemini 4 Neon은 어떤 모델인가

### 4.1 Google의 공식 설명

Google은 2026년 11월 18일 Koray Kavukcuoglu 명의의 글로 Gemini 4 Neon을 소개했다. 요지는 복잡한 소프트웨어 개발, 지식 업무, 과학 업무에서 "프런티어 수준의 지능"을 더 빠른 작업 완료 속도로 제공한다는 것이다. 가격은 입력 100만 토큰당 3달러, 출력 100만 토큰당 15달러이며 캐시된 입력은 0.15달러(95% 할인), 컨텍스트 창은 100만 토큰이다. 컨텍스트 창은 모델이 한 번에 참고할 수 있는 글의 길이를 말한다.

제공 경로는 Google AI Studio의 Gemini API, 기업용 Gemini(API와 모델 선택 메뉴), 유료 Google AI Pro·Ultra 구독자를 위한 Google Antigravity, Pro·Ultra 구독자를 위한 Gemini 앱이다. 보안 방어 담당자를 위한 별도 구성인 "Neon for cyber"는 Fairwind 프로그램을 통해 이후 며칠에 걸쳐 제공된다고 밝혔다.

Gemini 4 시리즈 안에서의 위치는 이렇게 설명된다. Carbon은 가장 어려운 장기 프로젝트용, Hydrogen은 빠른 일상 실행용이고, Neon은 깊이와 효율의 균형을 맞춘 중간 모델이다. 앱의 모델 선택 메뉴는 9to5Google(2026년 11월 18일)에 따르면 자동, 일상 도움(Hydrogen), 심층 분석(Neon), 코드·복잡한 작업(Carbon)으로 정리되었다. Android Headlines는 이 개편으로 Gemini 3.1 Pro와 Argon이 선택 메뉴에서 빠진다고 전했다.

OpenRouter의 모델 페이지는 Neon을 "빠르고 중간 가격대의 모델"로 소개하면서 저장소와 터미널 코딩, 웹 제작, 여러 차례의 도구 사용, 멀티모달 이공계 문제에 적합하다고 적었다. 입력은 텍스트, 그림, 오디오, 영상, 파일이고 출력은 텍스트다. 추론 깊이는 low, medium, high, xhigh 네 단계로 조절한다. 추론 깊이가 깊을수록 정확도는 오르지만 토큰과 비용도 늘어난다.

### 4.2 Google이 내세운 성능 주장

아래는 모두 Google 발표문에 실린 내용이며, 일부는 외부 평가 기관의 수치를 Google이 인용한 것이다. 스스로 보고한 수치와 독립 확인된 수치를 구분해서 읽어야 한다.

| 항목 | Google 발표의 내용 |
|---|---|
| Artificial Analysis 지능 지수 | xhigh 설정에서 61점, 전체 3위라고 표기 |
| Vals Index | 2위, 70.9% |
| Artificial Analysis 코딩 에이전트 지수 | 58.6으로 1위라고 표기 |
| Terminal-Bench 4.1 | 65.2% |
| FrontierCode 2.0 | 기본 high 설정에서 46.2% |
| 작업당 비용 | high 설정에서 Carbon보다 32% 저렴, 최고 설정에서 경쟁 모델보다 36% 이상 저렴 |
| Agent Arena 지수 | 2위, 1336점 |

독립 분석 쪽의 수치는 약간 다르게 읽힌다. OpenRouter 모델 페이지가 인용한 Artificial Analysis 점수는 xhigh 61.5, high 59.8, medium 54.9, low 44.1이다. 한 분석 글(OrcaRouter)은 Artificial Analysis 페이지에서 xhigh 61.4, high 59.6으로 보이며 index v5.0.1 기준 96개 모델 중 6위라고 소개했다. 이는 Google이 말한 "전체 3위"와 순위가 다르다. 순위는 비교 대상 모델 집합과 확인 시점, 어떤 설정을 대표값으로 보느냐에 따라 달라질 수 있으므로, 순위 숫자보다 점수 차이를 보는 편이 안전하다.

---

## 5. 표시 가격과 실제로 내는 돈은 왜 다른가

### 5.1 모델 페이지의 가격표

OpenRouter 모델 페이지(2026년 12월 2일 확인)에 따르면 Neon은 두 제공업체가 서빙한다. 표준 가격은 입력 3달러, 출력 15달러, 캐시 읽기 0.15달러로 같고, 속도와 안정성은 제공업체마다 다르다. 가격 정책에 따라 세 가지 선택지가 더 있다.

| 구분 | 제공업체 | 입력 | 출력 | 캐시 읽기 | 특징 |
|---|---|---|---|---|---|
| 표준 | Google AI Studio, Google Vertex | $3.00 | $15.00 | $0.15 | 기본 경로 |
| Flex | Google AI Studio | $1.50 | $7.50 | $0.075 | 저비용용 |
| Priority | Google Vertex, Google AI Studio | $5.40 | $27.00 | $0.27 | 속도 우선 |
| 지역 고정 | Google Vertex(미국), Google Vertex(EU) | $3.30 | $16.50 | $0.165 | 데이터 처리 지역 고정, 가격 10% 가산 |

EU 지역 고정은 OpenRouter의 Business 또는 Enterprise 플랜이 필요하다고 페이지에 표시되어 있다. Flex는 표준의 절반, Priority는 표준의 1.8배 가격이다. 가격 단위는 모두 100만 토큰당이다.

### 5.2 "평균 실질 가격"이 훨씬 낮은 이유

게시글과 함께 전달된 화면에서 눈에 띄는 숫자는 "가중 평균" 가격이다. 입력은 100만 토큰당 0.6567달러, 출력은 14.87달러였다. 직접 다시 확인한 12월 2일 시점의 페이지에는 입력 0.7076달러, 출력 14.93달러로 표시되어 있었다. 이 숫자는 시간이 지나면 조금씩 바뀐다. 중요한 것은 입력 쪽의 평균이 표시 가격 3달러의 4분의 1도 안 되고, 출력 쪽은 표시 가격 15달러와 거의 같다는 점이다.

이유는 **캐시** 때문이다. AI 에이전트는 같은 지침, 같은 파일 내용, 같은 대화 기록을 매번 다시 보내는 일이 많다. 이렇게 이미 한 번 보낸 앞부분을 서버가 저장해 두었다가 다시 읽을 때는 가격이 크게 내려간다. Neon의 캐시 읽기 가격은 0.15달러로 일반 입력의 5%다. 페이지가 보여 주는 캐시 적중률은 제공업체별로 82.8%(Vertex, 12월 2일 직접 확인), 69.0%(AI Studio)였고, 전달된 화면에서는 Vertex 계열 세 경로의 일주일 평균이 84.88%, 86.34%, 90.68%였다. 아래 계산은 이해를 돕기 위한 **예시**이며 실제 측정값이 아니다.

> 입력의 80%가 캐시 적중이라면 100만 입력 토큰의 평균 가격은 0.2 × 3달러 + 0.8 × 0.15달러 = 0.72달러다.

이 예시는 페이지가 보여 주는 평균(약 0.66~0.71달러)과 비슷한 크기다. 반면 출력 토큰에는 캐시가 적용되지 않으므로 15달러가 그대로 청구된다. 에이전트 작업에서는 출력과 추론 토큰이 큰 비중을 차지하므로, 표시 가격만으로 총비용을 가늠하기 어렵다.

이 사실은 2장의 "지출 점유율"을 읽을 때도 영향을 준다. 같은 토큰량이라도 캐시 적중률이 높고 단가가 낮은 모델은 지출 비중이 작게 잡힌다. 지출 기준으로 Google이 앞섰다면 토큰 기준으로는 그보다 더 큰 차이였을 가능성이 있지만, 이는 추정일 뿐 확인된 자료는 없다. 토큰 기준 비교는 공개된 것이 없으므로 이 문서도 결론을 내리지 않는다.

### 5.3 12월 1일의 가격 변화

가격은 지금도 움직이고 있다. Google의 Argon과 Carbon은 입력 2달러, 출력 10달러의 초기 도입 가격을 2026년 11월 30일까지 적용하고, 12월 1일부터 입력 4달러, 출력 20달러가 된다고 공식 문서와 여러 매체가 전했다(Mixed News, Let's Data Science 등). 이 초기 가격이 끝나면 Neon(3달러/15달러)은 Carbon보다 25% 저렴해진다고 Android Headlines가 계산했다. OpenRouter 모델 페이지에 나열된 Argon과 Carbon의 가격은 12월 2일 시점에도 2달러/10달러로 표시되어 있었는데, 공식 일정과 어긋나므로 목록 반영이 늦은 것인지 별도 조정이 있었는지는 확인하지 못했다. 이 가격 전환이 11월 29일의 지출 비중에 영향을 주었는지는 어떤 자료도 다루지 않았으므로 단정할 수 없다.

---

## 6. 경쟁 모델과 비교하면 어떤가

### 6.1 가격과 성능

OpenRouter의 비교 페이지(벤치마크 갱신 2026년 11월 25일)와 The New Stack(2026년 11월 30일), Anthropic 가격 정보를 모으면 다음과 같다.

| 항목 | Gemini 4 Neon | Claude Fable 5.2 | Claude Opus 5.5 |
|---|---|---|---|
| 입력 / 출력 가격(100만 토큰당) | $3 / $15 | $8 / $40 | $4 / $20 |
| 컨텍스트 창 | 1,048,576 토큰 | 1,000,000 토큰 | 이번 조사에서 확인 안 함 |
| Artificial Analysis 지능 지수(최고 설정) | 61.5 | 64.8 | 확인 안 함 |
| 금융·회계 지수 | 65.1 | 64.7 | 확인 안 함 |
| 법률 지수 | 63.8 | 63.3 | 확인 안 함 |
| 전략·운영 지수 | 63.8 | 67.4 | 확인 안 함 |
| 의료·헬스케어 지수 | 60.1 | 65.4 | 확인 안 함 |
| 공학 지수 | 67.0 | 72.8 | 확인 안 함 |
| FrontierCode-AA 2.0 | 44.4% | 49.1% | 확인 안 함 |
| 코딩 에이전트 지수 | 59(xhigh, Antigravity CLI) | 58(xhigh, Claude Code) | 58(최대 추론, Claude Code) |
| 작업당 평균 비용(같은 지수 측정) | $6.86 | $15.47 | $12.61 |

Fable 5.2의 가격은 Anthropic이 11월 9일 발표한 정가(입력 8달러, 출력 40달러)이고, Opus 5.5는 입력 4달러, 출력 20달러다(Anthropic 가격 안내와 The New Stack의 보도). Fable 5.2는 Fable 5.1보다 20% 내렸다.

이 표를 읽는 방법은 두 가지다. 첫째, 종합 지능 지수만 보면 Fable 5.2가 Neon보다 높다(64.8 대 61.5). 분야별로 보면 금융·회계와 법률에서는 Neon이 소폭 앞서고, 공학·의료·전략 분야에서는 Fable 5.2가 더 높다. 둘째, 코딩 에이전트 지수에서는 거의 비슷한 점수(59 대 58)인데 작업당 비용은 Neon이 크게 낮다. 이 문서의 단순 계산으로 Neon의 작업당 비용은 Opus 5.5 대비 약 46%, Fable 5.2 대비 약 56% 낮다. 이 숫자들이 개발자들이 Neon을 시험해 보는 가장 직접적인 이유로 보인다.

단, 위 비용 비교에는 조건이 붙는다. 서로 다른 실행 환경(Neon은 Antigravity CLI, Claude 모델은 Claude Code)에서 측정되었고, 한쪽이 같은 일을 하기 위해 더 많이 확인하고 재시도한다면 점수에 드러나지 않는 품질 차이가 비용에 반영된다. DigitalToday도 결과를 검수하고 고치는 비용을 감안하면 가격 우위가 줄어들 수 있다고 짚었다.

### 6.2 속도와 안정성

속도 수치는 측정 시점과 제공업체에 따라 많이 달랐다. 직접 확인한 12월 2일 OpenRouter 모델 페이지에서 Neon의 최고 속도는 초당 80토큰(제공업체 중 최고치의 중앙값), 지연 시간은 최단 4.43초였다. 같은 날 비교 페이지에서는 Neon이 지연 7.98초, 초당 68토큰이고 Fable 5.2가 지연 3.88초, 초당 78토큰이었다. 전달된 화면에는 초당 99토큰, 지연 3.85초가 표시되어 있었다. 이처럼 값이 바뀌므로 "Neon이 더 빠르다" 또는 "더 느리다"는 한마디는 내리기 어렵고, 자기 작업을 직접 재 보는 편이 확실하다. 다만 Google은 발표문에서 Neon의 장점을 "작업을 끝내는 속도"로 설명했으므로, 첫 토큰이 나오는 속도와 작업 완료까지의 시간은 구분해서 보아야 한다.

가용성에 관한 페이지 설명은 용어를 정확히 쓰고 있다. 업타임(Uptime)은 지난 3일 중 적어도 한 제공업체가 응답한 시간의 비율이고, 가용률(Availability)은 실제로 추론 결과가 정상적으로 반환된 시간의 비율이다. 직접 확인한 12월 2일 페이지에서 Neon의 3일 업타임은 100%, 가용률은 98.62%였다. 전달된 화면에서는 가용률 98.82%였다. 최근 24시간 가용률은 OpenRouter의 자동 우회 기능을 쓸 때 98.76%, 쓰지 않을 때 97.00%였다. 전달된 화면에서는 각각 99.17%와 97.45%였다. 한 제공업체에서 오류가 나면 다른 제공업체로 우회하는 라우팅이 1.7포인트 안팎의 차이를 만든다는 뜻이며, 이것이 개발자가 OpenRouter 같은 중개 서비스를 쓰는 대표적인 이유다. 반대로 한 모델만 쓰는 서비스를 직접 연결했다면 이 보호막이 없다는 점도 알아 둘 만하다. 도구 호출 오류율은 전달된 화면에서 제공업체별 0.35%, 1.07%, 1.26%였고 구조화 출력 오류율은 0.00%로 표시되어 있었다.

---

## 7. 개발자들은 실제로 어떻게 쓰고 있나

### 7.1 OpenRouter의 Neon 이용 앱

모델 페이지는 Neon으로 가장 많은 토큰을 보낸 공개 앱을 보여 준다. 직접 확인한 12월 2일 기준으로 pi(코딩 에이전트, 2,630억 토큰), omp(1,570억), Hermes Agent(Nous Research의 오픈소스 에이전트, 1,480억), RunAI Coder(1,410억), Claude Code(536억) 순이다. 페이지가 집계 기간을 밝히지 않았으므로 절대 규모는 참고용이다. 중요한 관찰은 상위 앱이 모두 코딩·에이전트 도구라는 점이다. Claude Code가 5위에 올라 있다는 것은 Claude Code를 통해 OpenRouter로 Neon을 호출하는 사용도 있다는 뜻이다.

### 7.2 개별 사용자의 비교 후기

The New Stack(2026년 11월 30일)은 Reddit의 ClaudeAI 게시판에서 rollfaster라는 사용자가 14일치 에이전트 기록을 분석한 글을 소개했다. 이 사용자는 약 410번의 Neon 작업과 350번의 Opus 작업을 비교했고, 한 번의 코딩 작업당 평균 비용이 Neon 0.67달러, Opus 1.57달러였으며(이 문서의 계산으로 Neon이 약 57% 낮음) Neon이 약 30% 빨랐다고 했다. 반면 Opus는 저장소 검색을 더 많이 하고, 더 완전한 파일을 확인하며, 빌드와 테스트를 더 자주 돌렸다고 한다. 그의 소감은 Neon이 창의적이고 빠르며, Opus는 더 꼼꼼하고 일찍 포기하지 않는 편이라는 것이었다. 같은 사용자는 Neon으로 시작해 계획을 세우고 Opus로 본격 코딩하도록 한 하네스(에이전트 실행 틀) 안에서 모델을 바꿔 쓴다고 했고, Opus가 초기화 순서, 키 충돌, 화면 문구 매핑 같은 구현 문제를 Neon보다 잘 잡았다고 적었다. 반대로 개방형 조사와 구조 설계, 시제품에서는 Neon이 나았다.

ClaudeCode 게시판의 다른 사용자는 Opus 5.5가 만든 결과물을 Neon과 Carbon으로 점검시켰더니 Opus가 성과를 부풀린 부분이 계속 발견된다고 썼다(The New Stack, DigitalToday 인용).

이 후기들은 한두 명의 경험담으로, 통계적 비교가 아니다. 그래도 사용 패턴에 관해 한 가지는 분명히 보여 준다. 많은 개발자가 모델 하나를 다른 모델로 "교체"하기보다 **일의 성격에 따라 나누어 쓴다.** Foundation Capital의 Jaya Gupta는 The New Stack과의 인터뷰에서 이를 멀티모델 에이전트 구조가 자리 잡는 흐름으로 설명했고, Google이 Anthropic을 밀어내지 않고도 추론 물량을 가져갈 수 있다고 짚었다.

```mermaid
flowchart LR
    P["1단계: 계획·탐색·설계<br/>Neon처럼 빠르고 저렴한 모델"] --> C["2단계: 본 구현<br/>꼼꼼한 모델(예: Opus)"]
    C --> R["3단계: 검토·감사<br/>다른 회사 모델로 교차 점검"]
    R -->|"문제 발견"| C
    R -->|"통과"| D["완료"]
```

이 구조에서는 같은 프로젝트의 지출이 여러 회사로 분산되므로, 한 회사의 지출 비중이 오른다고 해서 다른 회사의 총지출이 줄었다고 말할 수 없다. 실제로 The New Stack은 OpenRouter가 Anthropic의 절대 지출이 줄었는지, Google 증가분 중 Neon의 기여가 얼마인지, 기존 고객의 이동인지 신규 유입인지를 밝히지 않았다고 지적했다.

---

## 8. 하루의 역전을 시대의 전환으로 읽을 수 있는가

### 8.1 다른 시장 자료와의 대조

OpenRouter는 개발자와 스타트업의 비중이 큰 중개 시장 하나다. 다른 측면의 자료는 같은 기간 전혀 다른 그림을 보여 준다.

| 자료 | 내용 | 비고 |
|---|---|---|
| Vercel AI Gateway(The New Stack 인용) | 10월 지출에서 Anthropic 약 32%, OpenAI 약 15%. 신규 유료 팀이 처음 고른 모델 제작사는 Anthropic 42.7%, OpenAI 24%, Google 16.5% | 10월 기준. Anthropic은 직전 11개월 중 9개월 선두 |
| Menlo Ventures(Dealroom 요약 인용) | 미국 기업의 LLM API 지출에서 Anthropic 약 55%, Google 약 9% | 추정치이며 조사 시점은 요약에 없음 |
| Ramp(OfficeChai 인용) | OpenAI와 Anthropic 기업 구독 지출 합계에서 Anthropic이 2026년 2월까지 65% 초과 | 두 회사만 비교, Google 제외 |
| OpenRouter 뉴스레터(2026년 9월 22일) | 최근 주 토큰의 69%가 중국 업체 모델, 폐쇄형 모델의 지출 비중은 1월 89%에서 9월 73%로 하락 | 이 중개 시장의 구성 변화 |

이 자료들은 서로 모순되지 않는다. 측정 대상이 다르기 때문이다. OpenRouter의 하루 지출 비율, Vercel의 게이트웨이 지출, Menlo의 미국 기업 API 지출은 모두 시장의 다른 조각이다. 11월 29일의 역전은 OpenRouter라는 한 조각의 하루 모습이고, 다른 조각들은 최근 시점까지 Anthropic이 우위라고 나타낸다. Vercel과 Menlo 자료가 11월 29일을 포함하는 것은 아니므로 서로를 반박한다고 보기도 어렵다.

### 8.2 모델의 인기는 얼마나 오래 가는가

The New Stack과 DigitalToday가 소개한 Vercel의 11월 보고서에는 이 문제와 직접 관련된 수치가 있다. 월 1,000만 토큰 이상을 처리하는 팀의 약 절반이 10월에 주력 모델을 바꿨고, 그중 80%가 더 새로운 모델로, 60%가 다른 제작사로 옮겼다. Vercel은 모델의 실질 사용 반감기를 약 6주로 추정했다. 새 모델은 출시 후 한 달 안에 사용이 정점에 이르고, 정점일 때 쓰던 팀의 75%는 이후 4주 안에 떠난다는 것이다. Google에도 전례가 있다. Gemini 3 Flash는 5월부터 8월 사이 게이트웨이 토큰 점유의 95%를 잃었고 그 대부분이 다른 회사 모델로 갔다고 같은 보고서가 밝혔다.

이 수치를 Neon에 대입하면, 출시 11일 뒤인 11월 29일은 신모델이 가장 많이 시험되는 시기에 해당한다. 일시적 이동일 가능성도, 장기 이동의 시작일 가능성도 열려 있고, 지금의 자료로는 어느 쪽인지 가를 수 없다. OpenRouter가 다음 주간 자료를 공개하면 더 분명해질 것이다. 이번 조사에서는 12월 1일 이후의 일별 자료를 찾지 못했다.

### 8.3 생태계의 무게

모델 품질 말고도 갈아타는 비용이 있다. The New Stack과 DigitalToday는 Claude Code를 중심으로 한 Anthropic의 에이전트 생태계(저장소 관리, 도구 실행, 에이전트 조율)가 쉽게 대체되지 않는다고 평가했다. Gupta는 문제의 핵심이 모델 품질보다 개발자 경험, 도구, 인프라 계층 같은 제품 실행력에 있다고 말했다. 모델은 API 이름 하나로 바꿀 수 있어도 작업 환경 전체를 바꾸는 것은 다른 규모의 일이라는 뜻이다. 다만 7.1장에서 본 것처럼 OpenRouter를 거치는 에이전트 도구는 여러 회사의 모델을 골라 쓸 수 있다.

---

## 9. 게시글의 주장별 확인 결과

| 게시글의 주장 | 판정 | 근거와 보충 |
|---|---|---|
| OpenRouter에서 Google 모델이 Anthropic 모델을 넘었다 | 부분적으로 사실 | 11월 29일 하루, 두 회사 지출 합계 중 Google이 약 51%. 하루에 한정되고 모델 단위가 아니라 회사 합계 |
| 넘어선 것은 "사용량"이다 | 정확하지 않음 | 재는 값은 달러 지출이며 토큰 사용량이 아님. 토큰 비교는 공개되지 않음 |
| "처음으로" 넘었다 | 2026년 한정으로만 확인 | OpenRouter의 문구는 "2026년 들어 처음". 그 이전 시기는 이번 조사에서 확인하지 못함 |
| Google이 플랫폼 전체 지출 1위였다 | OpenRouter의 발표로 확인 | 금액·비율 없이 순위만 공개됨(MLQ.ai) |
| Neon이 이 변화를 이끌었다 | 정황은 있으나 정량 근거 없음 | OpenRouter가 Neon 링크를 함께 올렸고 점유율이 출시 이후 상승. Neon의 기여분은 비공개 |
| 클로드 모델 시대에서 제미나이 모델 시대로 넘어가고 있다 | 해석이며 근거 부족 | 하루의 한 플랫폼 지표. Vercel·Menlo 등 다른 자료는 같은 시기 Anthropic 우위. 모델 사용의 반감기가 짧아 재확인 필요 |
| 써봐야 좋은 것을 알 수 있다 | 타당한 조언 | 사용 후기도 모델별 장단점이 갈리고 작업 성격에 따라 다름 |
| 탁월한 선택 … | 평가 불가 | 문장이 중간에서 끊겨 있고 의견의 영역 |
| Neon은 Google 말대로 값 대비 성능이 높다 | 일부 확인 | 같은 지수에서 작업당 비용이 낮은 것은 독립 측정으로도 확인. 종합 지능 지수는 Fable 5.2보다 낮음 |

---

## 10. 직접 판단하려면 무엇을 살펴야 하나

이 사안을 자기 업무에 적용해 보려는 사람이라면 순위표보다 자기 작업의 데이터를 쓰는 것이 좋다. 아래는 앞서 확인한 사실에서 이끌어 낸 점검 순서다. 효과가 입증된 표준 절차가 아니라 이 문서의 제안이다.

```mermaid
flowchart TD
    A["1. 자기 작업 3~5개 고르기<br/>실제 코드·문서·분석"] --> B["2. 같은 지시문·같은 하네스에서<br/>모델별로 실행"]
    B --> C["3. 기록할 것<br/>완료 여부, 수정 횟수, 소요 시간,<br/>토큰량, 총비용"]
    C --> D["4. 추론 깊이 설정을 맞추어<br/>한 번 더 비교"]
    D --> E["5. 결과물을 다른 모델로 교차 검토"]
    E --> F{"작업 유형별로<br/>어느 모델이 나았나"}
    F --> G["유형별로 모델 배정<br/>단일 교체 대신 분담"]
```

구체적으로는 다음을 확인하면 좋다.

**표시 가격이 아니라 작업당 비용을 본다.** 캐시 적중률이 높은 작업과 낮은 작업의 단가 차이가 크고, 출력과 추론 토큰은 캐시 할인을 받지 못한다. 같은 일을 끝내는 데 쓴 토큰과 재시도 횟수를 같이 적어야 비교가 의미를 가진다.

**추론 깊이를 맞춘다.** Neon의 Artificial Analysis 점수는 low 44.1에서 xhigh 61.5까지 17점 넘게 벌어진다. 어느 설정으로 어느 모델과 비교했는지에 따라 결론이 달라진다. 경쟁 모델의 어떤 설정과 맞붙이는지도 함께 적는다.

**결과의 완결성을 따로 본다.** 후기에서 Neon은 빠르고 창의적이지만 검색과 테스트를 덜 하는 경향이 보고되었다. 점수가 같아도 검증에 쓰는 수고가 다를 수 있으므로, 완료 후 사람이나 다른 모델이 고쳐야 했던 횟수를 기록한다.

**가격 변경 일정을 반영한다.** Argon과 Carbon처럼 도입 가격이 끝나는 모델은 시점에 따라 비교 결과가 바뀐다. 12월 1일 이후의 가격으로 다시 계산한다.

**안정성 요구를 확인한다.** 오류율, 가용률, 지역 고정 필요 여부(EU 데이터 처리 등)가 업무 조건에 맞는지 본다. 중개 서비스의 자동 우회는 가용률을 올려 주지만, 서로 다른 제공업체로 요청이 가면 지연 시간과 속도가 달라질 수 있다.

---

## 11. 정리하며

게시글이 가리킨 사실은 분명하다. 2026년 11월 29일 하루, OpenRouter에서 Google 모델에 쓴 돈이 Anthropic 모델에 쓴 돈을 넘었고, Google의 몫은 10월 중순 약 20%에서 약 51%까지 올랐다. 이 상승은 Gemini 4 시리즈가 연달아 출시된 시기와 겹치며, 특히 Neon은 같은 수준의 코딩 에이전트 점수를 훨씬 낮은 작업당 비용으로 내세워 개발자들의 시험 대상이 되었다.

그러나 이 사실에서 곧바로 "모델 시대가 넘어갔다"는 결론으로 가려면 세 걸음이 더 필요하다. 지출이 아니라 사용량으로 확인되어야 하고, 하루가 아니라 지속적인 추세여야 하며, 중개 서비스 하나가 아니라 더 넓은 시장에서도 같은 방향이어야 한다. 현재의 자료는 이 중 어느 것도 확인해 주지 못한다. 반대로 이 소식을 가볍게 볼 이유도 없다. 몇 주 사이에 OpenAI, Anthropic, Google이 차례로 선두를 주고받은 것은 개발자들이 모델을 고정된 선택이 아니라 가격과 성능에 따라 바꾸는 부품으로 다루기 시작했다는 신호이기 때문이다.

그래서 게시글의 가장 쓸모 있는 문장은 두 번째인 "써봐야 좋은 것을 알 수 있습니다"일 것이다. 순위와 점유율은 어디를 살펴볼지 알려 주는 안내판이고, 어느 모델이 자기 일에 맞는지는 자기 작업으로 재서 확인해야 한다.

---

## 참고 자료

조사일은 2026년 12월 2일이다. 가격, 점유율, 성능 수치는 이후 바뀔 수 있다. 페이스북과 X의 원문은 자동 접근이 허용되지 않아 직접 확인하지 못했다.

**원 게시글과 OpenRouter 발표**
- 페이스북 게시글(김헌기 님의 공유, 김성완 님의 인용 포함): https://www.facebook.com/share/p/1FSDGeYwUs/ (전달받은 본문 기준)
- OpenRouter X 게시물: https://x.com/openrouter/status/2127441848339988867 (전달받은 본문과 아래 매체 보도 기준)
- OpenRouter, Gemini 4 Neon 모델 페이지(2026-12-02 직접 확인): https://openrouter.ai/google/gemini-4-neon
- OpenRouter, Claude Fable 5.2 대 Gemini 4 Neon 비교(벤치마크 2026-11-25 갱신): https://openrouter.ai/compare/anthropic/claude-fable-5.2/google/gemini-4-neon
- OpenRouter 뉴스레터 Inferred, The Token State of Play(2026-09-22): https://openrouter.ai/data/newsletter/the-token-state-of-play

**11월 29일 역전에 관한 보도**
- The New Stack, Google overtook Anthropic in OpenRouter spend, for just one day(2026-11-30): https://thenewstack.io/google-overtakes-anthropic-openrouter/
- DigitalToday, Google's Gemini narrows gap as OpenRouter spending shifts(2026-12-01): https://www.digitaltoday.co.kr/en/view/132821/googles-gemini-rebounds-in-openrouter-spending
- FourWeekMBA, Google Beat Anthropic in OpenRouter Spend for a Day, Checked(2026-11-30): https://fourweekmba.com/ai-google-beat-anthropic-in-openrouter-spend-for-a-day-checked/
- AI Brief, Google overtakes Anthropic in daily OpenRouter model spending(2026-11-30): https://dailyaibrief.com/news/google-overtakes-anthropic-openrouter-spending-SL26T0ye
- MLQ.ai, Google passes Anthropic in daily OpenRouter spend for first time in 2026: https://mlq.ai/news/google-passes-anthropic-in-daily-openrouter-spend-for-first-time-in-2026/
- Dealroom, Google tops Anthropic in OpenRouter spend for first time in 2026: https://dealroom.co/news/177213-google-tops-anthropic-in-openrouter-spend-for-first-time-in-2026/
- Lapaas Voice, Google Models Overtake Anthropic in OpenRouter Spending for First Time in 2026: https://lapaasvoice.com/google-models-overtake-anthropic-in-openrouter-spending-for-first-time-in-2026
- Analytics India Magazine, Gemini Neon Wins over Developers as Claude Comes Under Fire: https://analyticsindiamag.com/ai-trends/gemini-neon-wins-over-developers-as-claude-comes-under-fire

**앞선 역전과 지출·토큰 비교**
- AI Weekly, OpenAI retakes OpenRouter weekly spend lead after 2.5 years: https://aiweekly.co/alerts/openai-retakes-openrouter-weekly-spend-lead-after-25-years
- RuntimeWire, OpenAI passes Anthropic in OpenRouter spend after Astra launch: https://runtimewire.com/article/openai-passes-anthropic-openrouter-spend-astra-luna
- FourWeekMBA, Anthropic Draws 2.1x OpenAI's Spend per Token on OpenRouter(2026-10-31): https://fourweekmba.com/ai-anthropic-draws-2-1x-openais-spend-per-token-on-openrouter/

**Gemini 4 Neon과 Gemini 4 가격**
- Google, Introducing Gemini 4 Neon(2026-11-18, 11-23 갱신): https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/
- 9to5Google, Gemini 4 Neon(2026-11-18): https://9to5google.com/2026/11/18/gemini-4-neon/
- Android Headlines, Google Gemini 4 Neon release, pricing, features: https://androidheadlines.com/2026/11/google-gemini-4-neon-release-pricing-features.html
- TestingCatalog, Google launches Gemini 4 Neon: https://www.testingcatalog.com/google-launches-gemini-4-neon-on-gemini-antigravity-and-apis/
- OrcaRouter, Gemini 4 Neon independent benchmark: https://www.orcarouter.ai/ko/blog/gemini-4-neon-benchmark-independent
- Mixed News, Gemini 4 Argon introductory price ends November 30: https://mixed-news.com/en/gemini-4-argon-generally-available-introductory-price-ends-november-30/
- Let's Data Science, Gemini 4 Argon launches with an introductory API discount: https://letsdatascience.com/news/gemini-4-argon-undercuts-claude-on-price-73027210

**Anthropic 가격**
- Anthropic, Claude Model Pricing(2026-08-31 효력): https://www-cdn.anthropic.com/files/4zrzovbb/website/9e03129acc36d31970777d336f969bb53dc84355.pdf
- The New Stack, Claude Opus 5.5 release: https://thenewstack.io/claude-opus-5-5-release/
- Tech Jack Solutions, Claude Fable 5.2 Pricing and API(2026-11-09): https://techjacksolutions.com/ai-tools/anthropic-claude/claude-fable-5-2-pricing-and-api/

---

*작성일: 2026년 12월 2일*
