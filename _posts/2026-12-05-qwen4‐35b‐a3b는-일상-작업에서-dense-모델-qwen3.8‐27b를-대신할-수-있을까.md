---
title: "Qwen4-35B-A3B는 일상 작업에서 Dense 모델 Qwen3.8-27B를 대신할 수 있을까"
date: 2026-12-05 20:00:00 +0900
categories: [AI,  Model]
mermaid: [True]
tags: [AI,  Qwen,  MoE,  Dense,  Claude.write]
---


**페이스북 게시글의 MoE·Dense 비교 소감, Dense와 MoE의 구조 차이, Qwen4-35B-A3B의 공개 경위·사양·n-gram 임베딩, 알리바바 자체 벤치마크와 Artificial Analysis 평가에서 드러난 장황함, Qwen3.8-27B와의 메모리·속도 차이, 이전 세대의 독립 평가와 커뮤니티 사례, Qwen4-27B Dense 모델의 준비 상황을 2026년 12월 5일 기준 자료로 확인**

---

## 1. 어떤 글인가

![image_01](https://raw.githubusercontent.com/k82022603/k82022603.github.io/8152f08ce1c541a80a98e751d9e9b32473ad51dc/assets/img/qwen_moe_dense.png)


이 문서가 다루는 글은 페이스북 사용자가 올린 짧은 게시글이다. 원문은 전달받은 본문을 기준으로 삼았다. 전달받은 정보로는 게시 후 약 14시간이 지난 시점의 글이며, 내용상 2026년 12월 4일 전후로 공개된 알리바바의 새 오픈 가중치 모델을 직접 써 본 뒤 쓴 소감이다.

함께 전달받은 프로필 소개에서 게시자는 자신을 "코드 중독자, AI·머신러닝 신봉자, 스타트업 사람"으로 소개하고, 유니콘 기업을 만든 적이 있으며 또 하나의 큰 회사를 만들고 있다고 적었다. 근무처로는 Playmore, Inc.가 표시되어 있다. 이 이력은 본인의 소개이며, 이번 조사에서 게시자의 경력과 회사 정보를 연결해 주는 공개 자료는 확인하지 못했다. 따라서 아래에서 다루는 게시자의 테스트 결과도 **한 실무자의 개인적 평가**로 읽어야 한다.

글은 세 문장 남짓이지만 2026년 오픈 가중치 모델 생태계의 오래된 논쟁 하나를 정확히 건드린다. 바로 **MoE(전문가 혼합) 모델과 Dense(밀집) 모델 중 무엇이 실제로 더 쓸 만한가**라는 질문이다. 이 문서는 게시글의 내용을 풀어 설명하고, 두 모델의 공개 자료와 독립 평가, 커뮤니티의 사용 경험을 대조해 게시자의 소감이 어떤 맥락에서 나왔는지, 어디까지 확인되고 어디부터는 확인할 수 없는지를 나누어 본다.

---

## 2. 게시글이 말하는 내용

게시자는 먼저 **Qwen 4 35B-A3B 모델이 새로 나왔다**고 알린다. 그리고 이 모델의 **에이전트 성능은 크게 올랐다**고 인정한다. 여기서 에이전트 성능이란 모델이 도구를 호출하고, 코드를 고치고, 여러 단계를 스스로 이어 가며 과제를 끝내는 능력을 말한다.

그러나 곧바로 단서를 붙인다. **역시 Dense 모델의 단단함은 따라가지 못한다**는 것이다. '역시'라는 표현에는 이전 세대에서도 비슷한 경험을 했다는 뉘앙스가 담겨 있다. 게시자는 비교 대상으로 **Qwen 3.8 27B**를 들었고, 두 모델을 **자체 벤치마크**로 비교해 보았다고 한다. 그 결과 **일상용으로는 Dense 모델이 확실히 좋다**는 결론을 내렸다.

글은 알리바바를 향한 가벼운 부탁으로 끝난다. **Qwen 4 세대의 Dense 모델도 내 달라**는 것이다. 이 부탁은 지금 시점에서 꽤 구체적인 의미가 있다. 9장에서 보듯이 Qwen4 세대의 27B Dense 모델은 이름만 알려진 채 아직 가중치가 공개되지 않았기 때문이다.

게시글이 밝히지 않은 것도 분명히 해 둘 필요가 있다. 자체 벤치마크가 어떤 과제로 이루어졌는지, 몇 번 반복했는지, 어떤 양자화(모델을 압축하는 방식)와 추론 설정을 썼는지, 어느 장비에서 돌렸는지, '단단함'을 무엇으로 측정했는지는 적혀 있지 않다. 그래서 게시자의 결론을 그대로 검증할 수는 없다. 다만 그 결론이 공개 자료와 얼마나 맞물리는지는 살펴볼 수 있다.

---

## 3. 먼저 알아 둘 개념: Dense와 MoE

### 3.1 Dense 모델

**Dense(밀집) 모델**은 토큰 하나를 만들 때마다 모델의 모든 파라미터가 계산에 참여하는 구조다. Qwen3.8-27B라면 단어 조각 하나를 내놓을 때마다 약 270억 개의 파라미터를 전부 거친다. 계산량은 크지만 구조가 단순하고, 어떤 입력이 들어와도 같은 경로로 처리된다.

### 3.2 MoE 모델

**MoE(Mixture of Experts, 전문가 혼합) 모델**은 모델 안에 '전문가'라고 부르는 작은 신경망을 여러 개 두고, 토큰마다 그중 일부만 골라 쓰는 구조다. 어떤 전문가를 쓸지는 **라우터**라는 장치가 정한다. 그래서 MoE 모델은 두 개의 숫자로 설명된다. 모델 전체에 저장된 **총 파라미터**와, 토큰 하나를 만들 때 실제로 쓰이는 **활성 파라미터**다.

Qwen의 이름 규칙에서 "35B-A3B"는 총 약 350억 개의 파라미터 가운데 토큰당 약 30억 개(Active 3B)가 활성화된다는 뜻이다. 한 번에 계산하는 양은 3B급 모델과 비슷하므로 빠르지만, 모든 전문가를 언제든 꺼내 쓸 수 있어야 하므로 **전체 가중치는 메모리나 저장장치에 올려 두어야** 한다.

```mermaid
flowchart TB
    subgraph DENSE["Dense 모델 (예: Qwen3.8-27B)"]
        D1["입력 토큰"] --> D2["모든 층의 모든 파라미터<br/>약 270억 개가 계산에 참여"]
        D2 --> D3["다음 토큰"]
    end
    subgraph MOE["MoE 모델 (예: Qwen4-35B-A3B)"]
        M1["입력 토큰"] --> M2{"라우터<br/>전문가 선택"}
        M2 --> E1["전문가 A"]
        M2 --> E2["전문가 B"]
        M2 -.->|"선택되지 않음"| E3["나머지 전문가 다수"]
        E1 --> M3["결합"]
        E2 --> M3
        M3 --> M4["다음 토큰"]
    end
```

### 3.3 무엇을 맞바꾸는가

두 구조의 차이를 한 문장으로 줄이면 이렇다. MoE는 **같은 계산량으로 더 큰 지식 용량**을 확보하는 대신 **전체 가중치를 보관할 공간**이 필요하고, Dense는 **저장 공간이 작은 대신 토큰마다 더 많이 계산**한다.

위키독스의 Qwen3.8-27B 해설 글(2026년 8월 15일)은 이 맞바꿈을 하드웨어 관점에서 설명한다. 밀집 모델은 토큰 하나를 뽑을 때마다 270억 개 파라미터를 모두 읽어야 하므로 활성 3B짜리 MoE보다 훨씬 느리지만, 저장해야 할 가중치가 작아 4비트로 압축하면 16GiB 남짓으로 그래픽카드 한 장에 올라간다는 것이다.

여기에 실무자들이 자주 이야기하는 차이가 하나 더 있다. **같은 품질을 기대할 수 있는가, 곧 일관성**이다. 게시자가 말한 '단단함'은 이 지점과 관련이 있어 보인다. 다만 단단함이라는 말 자체는 게시자가 정의하지 않았으므로, 8장에서 이 말이 가리킬 수 있는 현상들을 자료로 하나씩 살펴본다.

---

## 4. Qwen4-35B-A3B는 어떤 모델인가

### 4.1 공개 경위

Qwen4 세대는 몇 달에 걸쳐 단계적으로 모습을 드러냈다.

```mermaid
flowchart TD
    A["2026-08-14<br/>Qwen3.8-27B 공개<br/>Dense, Apache 2.0"] --> B["2026-08-26<br/>Qwen3.8-Flash-Next 공개<br/>Qwen4 아키텍처의 사전 공개판"]
    B --> C["2026-09-22<br/>Apsara 행사에서 Qwen4 제품군 소개<br/>Max, Plus, Flash, 27B"]
    C --> D["2026-11-16<br/>Qwen4-Max 정식 출시<br/>API 전용, 가중치 비공개"]
    D --> E["2026-11-30<br/>AMD 쪽 추론 최적화 작업에서<br/>Qwen4-35B-A3B 이름 포착"]
    E --> F["2026-12-03~04<br/>Qwen4-35B-A3B 가중치 공개<br/>첫 Qwen4 오픈 가중치 모델"]
    F --> G["2026-12-04 기준<br/>Qwen4-27B는 코드 지원만 준비<br/>가중치·날짜 미정"]
```

Qwen4-Max는 2026년 11월 16일 API로만 출시되었다. The New Stack(11월 16일)에 따르면 알리바바는 당시 블로그와 X에서 **더 작은 Qwen4 모델의 가중치는 공개될 것**이라고 밝혔지만, 어떤 모델을 언제 내놓을지는 정하지 않았다.

11월 30일에는 공개 전 단서가 먼저 나왔다. CometAPI와 OrcaRouter의 정리에 따르면 AMD 계열 SGLang 저장소에 qwen4_35b_a3b라는 이름의 추론 최적화 작업이 올라왔다가 곧 철회되었고, 그 안에서 Qwen4-35B-A3B-1118이라는 체크포인트 이름이 확인되었다.

그리고 며칠 뒤 실제 공개가 이루어졌다. Pandaily는 알리바바 Qwen 팀이 12월 4일 오전(중국 시간) Qwen4-35B-A3B를 Hugging Face와 ModelScope에 Apache 2.0 라이선스로 공개했으며, 이것이 **Qwen4 세대의 첫 중형 오픈 가중치 모델**이라고 보도했다. Hugging Face 블로그도 같은 날 공동 출시 소식을 알렸다. 가중치가 저장소에 처음 나타난 정확한 시각은 자료마다 12월 3일과 4일로 조금씩 다르게 기록되어 있다. 게시글의 "새로 나왔다"는 말은 이 사실과 맞는다.

### 4.2 기본 사양

| 항목 | 내용 | 출처 |
|---|---|---|
| 라이선스 | Apache 2.0, 상업적 이용 가능 | Pandaily, 모델 카드 인용 보도 |
| 입력과 출력 | 텍스트·이미지·영상 입력, 텍스트 출력 | Pandaily, OrcaRouter |
| 컨텍스트 | 1,048,576 토큰(기본 지원) | OrcaRouter, enjoy.dev |
| 언어 모델 본체 | 약 35B | 모델 카드 인용 |
| 토큰당 활성 | 모델 카드는 3B, Hugging Face 블로그는 약 3.8B | enjoy.dev, OrcaRouter |
| 추가 구성 | n-gram 임베딩 약 20B, 다중 토큰 예측(MTP) 약 2B | enjoy.dev |
| 저장된 전체 파라미터 | 56,823,261,843개(BF16 기준 113.7GB) | OrcaRouter |
| 전문가 수 | 라우팅 전문가 256개 중 토큰당 8개 + 공유 전문가 1개 | OrcaRouter |
| 층 구성 | 40층, 은닉 크기 2,048 | OrcaRouter |
| 추론 단계 | xhigh, high(기본), low, off | enjoy.dev, OrcaRouter |

이름에 붙은 'A3B'와 Hugging Face 블로그의 '약 3.8B' 사이에는 차이가 있다. enjoy.dev와 OrcaRouter 모두 이 불일치를 지적했고, 모델 이름은 그대로 유지되었다.

### 4.3 구조에서 눈여겨볼 점

OrcaRouter(12월 4일)가 모델 카드를 바탕으로 정리한 구조를 쉽게 풀면 다음과 같다.

첫째, **긴 문맥을 감당하는 혼합 어텐션**이다. 40개 층은 'Gated DeltaNet 3개 다음에 Qwen Sparse Attention 1개'라는 묶음을 10번 반복한다. Gated DeltaNet은 문맥이 길어져도 계산량이 크게 늘지 않는 선형 어텐션 계열이고, Sparse Attention은 모든 토큰을 보는 대신 토큰을 네 개씩 묶어 중요한 묶음을 골라 그 안만 자세히 본다. 100만 토큰 문맥에서도 어텐션 비용에 상한을 두려는 설계다.

둘째, **n-gram 임베딩**이다. 두 번째 층에 약 1천만 개의 2~3단어 조합 표를 넣어 두고, 토큰마다 그중 16개 행만 읽는다. 계산으로 만들어 내는 대신 자주 나오는 짧은 문맥을 표에 저장해 두는 방식이다. enjoy.dev에 따르면 llama.cpp와 Unsloth는 이 표를 SSD에 두고 필요한 행만 읽어 오므로, 다운로드 용량보다 실제 메모리 사용량이 훨씬 작다.

셋째, **게이트가 있는 잔차 연결**이다. 네 개의 잔차 흐름을 두고 학습된 게이트로 섞는다. 이 구조는 8월에 나온 Qwen3.8-Flash-Next에서 먼저 공개되었다. The New Stack(8월 28일)은 알리바바가 Flash-Next를 Qwen4 아키텍처의 초기 미리보기라고 밝혔다고 전했다.

### 4.4 내 컴퓨터에서 얼마나 드는가

enjoy.dev가 각 배포처의 수치를 모은 표에 따르면, 4비트 빌드는 다운로드가 32~36GB이지만 n-gram 표를 SSD에 두면 메모리에는 약 20.5~22.4GB가 올라간다. Unsloth는 RAM과 그래픽 메모리를 합쳐 4비트 기준 21~25GB를 권했다. 코딩 에이전트처럼 긴 문맥을 쓰면 그 위에 캐시 공간이 더 필요하다.

속도는 빠르다. Unsloth가 4비트 빌드로 코드를 작성시킨 측정에서 RTX 5090은 초당 174.9토큰, MTP를 켜면 224.0토큰을 냈다. Mac M5 Max(128GB)에서는 91.2토큰, MTP를 켜면 118.5토큰이었다. 반면 그래픽카드 없이 CPU 4코어로 2비트 사본을 돌린 Sulat의 시험에서는 초당 약 7.7토큰에 그쳤다.

---

## 5. 비교 대상 Qwen3.8-27B는 어떤 모델인가

Qwen3.8-27B는 2026년 8월 14일 Apache 2.0으로 공개된 27B Dense 모델이다. 알리바바 클라우드 블로그는 이 모델이 소비자용 하드웨어에서 돌아가고 양자화하면 노트북에서도 실행할 수 있으며, 코딩·전문 업무·연구·장기 에이전트 작업에서 **10배 큰 MoE 모델인 Qwen3.7-Plus와 비슷한 성능**을 낸다고 소개했다. 같은 글은 공개 이틀 만에 Hugging Face에서 좋아요가 가장 많은 모델 상위 5위 안에 들었다고 밝혔다.

모델 카드에 따르면 64개 층, 은닉 차원 5,120으로 이루어져 있고, 'Gated DeltaNet 3개 다음에 Gated Attention 1개'라는 묶음을 16번 반복한다. 기본 컨텍스트는 262,144토큰이며 최대 100만 토큰까지 늘릴 수 있다. 이미지와 영상을 이해하는 시각-언어 모델이기도 하다.

모델 카드의 표에서 Qwen3.8-27B는 SWE-bench Pro 61.7점으로 Opus 4.6 Max(53.4점)를 앞섰고, Terminal Bench 2.1에서는 73.0 대 78.2로 뒤졌다. 직전 세대 Qwen3.6-27B보다 DeepSWE 1.1 점수가 13.3에서 42.2로 오르는 등 세대 간 상승폭이 컸다. 다만 상하이 뉴욕대 RITS의 해설은 크게 오른 항목 가운데 일부가 Qwen 자체 벤치마크이므로, 자체 평가는 그 회사의 학습 분포에 유리할 수 있다는 점을 짚었다.

이 모델은 커뮤니티에서 '그래픽카드 한 장짜리 개발자'를 위한 모델로 자리 잡았다. 그래서 게시자가 새 MoE 모델을 이 모델과 비교한 것은 자연스러운 선택이다. 두 모델은 같은 회사의, 같은 가격대 장비를 노리는, 직전 세대와 현재 세대의 대표 오픈 모델이기 때문이다.

---

## 6. 두 모델을 나란히 놓으면

| 항목 | Qwen3.8-27B | Qwen4-35B-A3B |
|---|---|---|
| 공개일 | 2026년 8월 14일 | 2026년 12월 3~4일 |
| 구조 | Dense | MoE(256개 전문가) |
| 토큰당 계산에 쓰이는 파라미터 | 약 27B 전부 | 3B(블로그 기준 약 3.8B) |
| 저장된 파라미터 | 약 27B | 약 56.8B(n-gram 표, MTP 포함) |
| 기본 컨텍스트 | 262,144토큰(최대 100만까지 확장) | 1,048,576토큰 |
| 4비트 메모리 | 약 16GiB(위키독스 해설) | 약 21~25GB(Unsloth 권장, n-gram 표는 SSD) |
| 라이선스 | Apache 2.0 | Apache 2.0 |
| 입력 | 텍스트, 이미지, 영상 | 텍스트, 이미지, 영상 |

이 표에서 흥미로운 점이 하나 있다. 흔히 MoE는 '가볍고' Dense는 '무겁다'고 생각하지만, 메모리만 보면 이번 경우는 반대에 가깝다. **Dense 27B가 더 적은 메모리에 들어가고, MoE 35B-A3B는 더 많은 메모리를 쓰는 대신 훨씬 빠르다.** 게시자가 말한 '일상용'이 어떤 장비를 전제로 했는지에 따라 이 차이의 의미가 달라진다.

속도 차이는 커뮤니티 측정에서도 꾸준히 확인된다. 아래 수치는 모두 개인이 공개한 측정이며, Qwen4가 아니라 직전 세대 MoE인 Qwen3.6-35B-A3B를 쓴 것이다.

| 측정 | MoE 35B-A3B | Dense 27B | 출처 |
|---|---|---|---|
| Apple M5 Max, llama.cpp | Qwen3.6-35B-A3B 약 105토큰/초 | Qwen3.6-27B 약 32토큰/초 | GitHub stared/benching-local-llms-on-apple-silicon |
| Apple Silicon, 128토큰 생성 | Qwen3.6-35B-A3B(Q4_K_M) 58.56토큰/초 | Qwen3.8-27B(IQ3_S) 10.82토큰/초 | Hugging Face RaynarDM 데이터셋 |

같은 GitHub 측정자는 MTP(여러 토큰을 미리 추측해 속도를 올리는 기법)가 Dense 27B에서는 75%, MoE 35B-A3B에서는 12%의 향상을 냈다고 기록했다. 속도 격차가 설정에 따라 줄어들 수 있다는 뜻이다.

---

## 7. 에이전트 성능은 정말 크게 올랐는가

### 7.1 알리바바가 공개한 비교표

게시자의 첫 번째 평가, 곧 "에이전트 성능은 크게 올랐다"는 말은 알리바바가 공개한 자료와 잘 맞는다. Qwen 팀은 12개 항목의 비교 도표를 냈고, enjoy.dev와 OrcaRouter가 이를 표로 옮겼다. 비교 대상은 직전 세대의 더 큰 MoE인 Qwen3.8-Flash-Next, Dense인 Qwen3.8-27B, 그리고 Thinking Machines의 Inkling 2 Mini다.

| 벤치마크 | 성격 | Qwen4-35B-A3B | Qwen3.8-Flash-Next | Qwen3.8-27B | Inkling 2 Mini |
|---|---|---|---|---|---|
| DeepSWE v1.1 | 소프트웨어 엔지니어링 | **61.8** | 58.7 | 42.2 | 48.2 |
| NL2Repo | 저장소 단위 코드 생성 | **51.7** | 48.1 | 42.3 | 41.8 |
| Terminal Bench 4.1 | 터미널 에이전트 | 21.2 | **24.2** | 5.6 | 5.6 |
| FrontierCode-AA 2.0 | 고난도 코딩 | 16.1 | **27.1** | 14.9 | 15.1 |
| APEX Agents v1.1 | 전문 업무 에이전트 | 59.0 | **61.0** | 47.5 | 50.9 |
| AutomationBench-AA | 업무 자동화 | **57.9** | 55.9 | 48.2 | 41.8 |
| HealthBench Professional | 의료 전문 텍스트 | **47.4** | 34.8 | 29.8 | 45.7 |
| VideoIndex | 영상 이해 | **52.9** | 51.4 | 51.9 | 44.0 |
| ChartoGraphy | 차트 이해 | 27.8 | 공개 자료 미기재 | 27.8 | 공개 자료 미기재 |
| GPQA | 과학 추론 | 86.9 | **91.7** | 89.2 | 86.9 |

agentspulse의 정리에 따르면 이 12개 항목에서 Qwen4-35B-A3B는 Qwen3.8-27B를 **10개 항목에서 앞서고, 1개(ChartoGraphy)는 같으며, 1개(GPQA)에서만 뒤진다.** 특히 DeepSWE v1.1에서 19.6점, Terminal Bench 4.1에서 15.6점 앞선다. 에이전트형 코딩과 도구 사용에서 큰 폭의 향상이 있었다는 게시자의 평가는 이 표와 일치한다.

### 7.2 표를 읽을 때 주의할 점

그러나 이 표는 **회사가 고른 항목으로 회사가 낸 비교표**다. OrcaRouter는 Terminal Bench 4.1, FrontierCode-AA 2.0, AA-Briefcase, AutomationBench는 Artificial Analysis의 점수를, APEX Agents는 Mercor의 순위표를 인용한 것이고, 나머지는 Work360처럼 Qwen 자체 평가 환경이라고 설명했다. 독립 점수를 빌려 쓴 회사 도표이지, 독립 평가 그 자체는 아니라는 지적이다.

또 하나 눈에 띄는 것은 Qwen4-35B-A3B가 자기 세대의 미리보기판인 Flash-Next에 12개 중 6개 항목에서 뒤진다는 점이다. FrontierCode-AA 2.0에서는 16.1 대 27.1로 격차가 크다. OrcaRouter는 이를 긴 문맥과 멀티모달 작업에 특화한 의도적 선택일 가능성이 크다고 해석했지만, 알리바바가 이에 대해 설명한 자료는 확인되지 않았다.

Dense 27B가 이기는 유일한 항목이 GPQA, 곧 과학 지식을 묻는 추론 문제라는 점도 의미가 있다. 위키독스 해설은 Qwen3.8-27B를 다루면서 세상의 지식을 담아 두는 일에서는 파라미터 수가 곧 실력이라고 설명했다. 토큰마다 27B를 모두 쓰는 Dense 모델이 지식형 문제에서 버티는 모습과 맞닿아 있다.

### 7.3 독립 평가: 똑똑하지만 말이 많다

독립 평가 기관 Artificial Analysis(AA)는 Qwen4-35B-A3B를 가장 높은 추론 단계(xhigh)로 시험해 **Intelligence Index 25점**을 주었다. AA는 저장된 파라미터가 약 56B라는 점을 반영해 이 모델을 **40B~150B 오픈 가중치 등급**으로 분류했고, 이 등급의 중앙값은 9점이다. 여러 보도는 이 등급에서 1위라고 전했다. The New Stack은 이를 두고 "같은 체급에서 가장 똑똑하지만, 토큰을 훨씬 많이 쓴다"는 제목을 달았다.

그 '토큰'이 핵심이다. The New Stack과 AA 관련 보도에 따르면 이 모델은 AA의 전체 평가에서 **출력 토큰 1억 7,500만 개**를 만들어, 같은 등급 중앙값 9,590만 개보다 약 82% 많았다. 과제 하나에 평균 20만 5천 개의 출력 토큰을 썼고, 그중 16만 개가 추론 토큰이었다. 알리바바 API 가격(입력 100만 토큰당 0.06달러, 출력 0.36달러)으로 계산한 과제당 평균 비용은 0.55달러였다.

과제당 소요 시간은 보도마다 다르게 전해졌다. The New Stack은 초당 218토큰의 속도로 과제당 약 15.7분이 걸려 비슷한 모델의 중앙값 수준이라고 했고, Trending Topics와 agentspulse는 과제당 14.3분으로 중앙값 5.3분보다 길다고 전했다. 이 수치는 AA 원 페이지에서 직접 확인하는 것이 좋다. 출력 토큰이 많다는 점은 모든 보도가 일치한다.

비교 대상인 Qwen3.8-27B와 같은 지수 버전, 같은 시점에서 나란히 비교한 AA 자료는 이번 조사에서 확인하지 못했다. AA의 비교 페이지들은 지수 버전에 따라 점수 척도가 달라, 서로 다른 페이지의 숫자를 나란히 놓으면 잘못된 결론을 낼 수 있다. 그래서 이 문서는 두 모델의 AA 점수를 직접 비교하지 않는다.

```mermaid
flowchart LR
    A["Qwen4-35B-A3B"] --> B["강점<br/>에이전트 코딩, 긴 문맥,<br/>영상·의료 텍스트,<br/>토큰당 빠른 생성"]
    A --> C["약점 또는 주의점<br/>출력 토큰이 많음,<br/>지식형 추론에서 27B에 근소 열세,<br/>고난도 코딩에서 Flash-Next에 열세"]
    B --> D["회사 비교표: 27B 대비 10승 1무 1패"]
    C --> E["독립 평가: 등급 1위이나<br/>출력 토큰은 중앙값의 약 1.8배"]
```

---

## 8. '단단함'은 무엇으로 설명될 수 있는가

게시자가 말한 Dense 모델의 '단단함'은 정의되지 않은 표현이다. 아래에서는 이 말이 가리킬 수 있는 현상을 공개 자료로 확인되는 것에 한해 정리한다. 각 항목은 게시자가 실제로 겪은 일이 무엇인지 단정하려는 것이 아니라, **같은 방향을 가리키는 공개 근거가 있는지**를 살펴보는 것이다.

### 8.1 응답의 길이와 반복

AA가 측정한 대로 Qwen4-35B-A3B는 같은 등급의 다른 모델보다 훨씬 많은 토큰을 출력한다. 일상 대화나 짧은 질문에서 이런 성향은 답이 장황하거나 결론에 이르기까지 오래 걸리는 경험으로 이어질 수 있다.

Unsloth는 이 모델의 가장 작은 양자화 빌드가 **가끔 반복에 빠진다**고 밝히고, 이를 막기 위해 min-p 0.01과 presence penalty 1.5 설정을 권했다(enjoy.dev 인용). 로컬에서 크게 압축한 빌드를 쓴다면 이런 현상을 만날 가능성이 있다.

### 8.2 추론 단계를 낮출 때의 실패

빨리 답을 받으려고 추론 단계를 낮추면 어떨까. 모델 카드는 추론 단계를 낮추면 턴마다 응답은 빨라질 수 있지만 **실패와 재시도가 늘어 전체 지연과 토큰 소비가 오히려 커질 수 있다**고 경고한다(enjoy.dev 인용). 다시 말해 이 모델은 충분히 생각하게 두면 강하지만, 생각을 줄이면 흔들릴 수 있다는 점을 제작사 스스로 인정한 셈이다. 일상용 질문에 빠르게 답하도록 설정했을 때 Dense 모델이 더 믿음직하게 느껴졌다면, 이 경고와 같은 방향의 경험일 수 있다.

### 8.3 이전 세대에서도 보였던 경향

게시자가 '역시'라고 쓴 데에는 이유가 있다. 같은 크기대의 Dense 모델과 MoE 모델을 독립 평가에서 나란히 놓은 자료는 이전 세대에서 Dense가 앞서는 경향을 보여 준다.

| 세대 | Dense 27B | MoE 35B-A3B | 출처 |
|---|---|---|---|
| Qwen3.5 | 42점(Reasoning) | 37점(Reasoning) | Artificial Analysis 기사(2026년 4월 13일) |
| Qwen3.6 | 37점 | 33점 | GitHub stared 저장소의 AA 인용 |
| Qwen3.8-27B 대 Qwen3.6-35B-A3B | 52점 | 32점(Reasoning) | AA 비교 페이지 |

마지막 줄은 서로 다른 세대를 비교한 것이며, 각 줄은 서로 다른 시점과 지수 버전에 속하므로 줄끼리 점수를 비교해서는 안 된다. 각 줄 안의 비교만 의미가 있다.

커뮤니티 시험에서도 비슷한 결과가 있었다. Hugging Face의 Unsloth Qwen3.6-35B-A3B GGUF 토론에 한 사용자가 올린 100개 과제 시험에서, Qwen3.5-35B-A3B는 양자화 수준과 관계없이 59개를 해결했고 Qwen3.5-27B(4비트)는 71개를 해결했다. 한 사용자의 단일 시험이며 Qwen4 세대의 결과는 아니다.

### 8.4 반대 방향의 경험도 있다

그러나 MoE가 언제나 덜 믿음직하다고 볼 수도 없다. Hugging Face 포럼(2026년 4월)의 한 작성자는 이전 시험에서 "에이전트 도구 호출에서는 파라미터 수와 관계없이 Dense가 MoE를 이긴다"고 결론 내렸지만, Qwen3.6-35B-A3B가 13개 모델이 실패한 에이전트 작업 흐름을 별도 장치 없이 완수하자 그 결론을 고쳐 썼다. 알리바바도 Qwen3.6-35B-A3B 출시 때 이 모델이 Qwen3.5-27B 같은 더 큰 Dense 모델과 겨룬다고 밝혔다.

또 Qwen3.8-27B의 Hugging Face 토론에는 오히려 **MoE 버전을 내 달라**는 요청이 여럿 올라왔다. 동시 요청을 빠르게 처리하려면 MoE가 낫고, 그래픽 메모리가 적은 사용자에게는 MoE가 필수라는 의견이었다. 한 사용자는 Dense 27B가 자신의 RTX 5090에서 그래픽 드라이버 시간 초과를 일으킨다며 MoE가 필요하다고 적었다. 같은 커뮤니티가 Qwen3.8 때는 MoE를, Qwen4 때는 Dense를 원하고 있는 것이다. **각 구조가 채워 주는 자리가 다르다**는 뜻으로 읽을 수 있다.

### 8.5 확인되는 것과 확인되지 않는 것

| 게시자가 말한 '단단함'과 관련될 수 있는 현상 | 공개 근거 |
|---|---|
| 응답이 장황하고 시간이 걸린다 | AA 측정의 출력 토큰 과다로 확인 |
| 크게 압축한 빌드에서 반복한다 | Unsloth가 최소 빌드에서 언급 |
| 추론을 줄이면 실패와 재시도가 늘 수 있다 | 모델 카드의 경고로 확인 |
| 지식형 질문에서 Dense가 유리하다 | GPQA 한 항목에서 27B가 근소 우위. 일반화는 어려움 |
| 같은 크기대에서 Dense가 종합 점수에 앞선다 | 이전 세대 독립 평가에서 경향 확인. Qwen4 세대 동일 조건 비교는 미확인 |
| 게시자의 자체 벤치마크 결과 | 비공개로 검증 불가 |

---

## 9. 알리바바는 Dense 모델을 내놓을까

게시자의 마지막 부탁에 대한 답은 아직 '준비 중이지만 날짜는 없다'다.

```mermaid
flowchart TD
    A["2026-09-22 Apsara<br/>Qwen4 제품군에 27B 포함<br/>사양·날짜 없음"] --> B["2026-10-24<br/>추론 최적화 코드에<br/>'Qwen4-27B dense' 표기"]
    B --> C["2026-11-16 Qwen4-Max 출시<br/>'작은 Qwen4 모델은 가중치 공개 예정'"]
    C --> D["2026-12-03<br/>Transformers에 Qwen4 지원 병합<br/>Qwen4-27B 언급"]
    D --> E["2026-12-04<br/>Qwen4-35B-A3B 먼저 공개<br/>모델 카드: 오픈 모델 시리즈가 오는 중"]
    E --> F{"Qwen4-27B 가중치"}
    F -->|"2026-12-05 현재"| G["미공개, 출시일 미발표"]
```

Yotta Labs의 정리에 따르면 알리바바는 9월 22일 Apsara 행사에서 Qwen4를 Max, Plus, Flash, 27B의 네 가지로 소개했고, 27B를 **로컬 배포용 오픈 가중치 모델**로 자리매김했다. 다만 사양, 라이선스, 벤치마크, 출시일은 밝히지 않았다. 이탈리아의 Pasquale Pillitteri 블로그는 10월 24일 추론 최적화 코드에 "Qwen4-27B dense"라는 표현이 처음 나타났다고 전했다.

12월 3일에는 Hugging Face Transformers 라이브러리에 Qwen4 지원이 병합되며 Qwen4-27B가 언급되었다. CryptoBriefing은 이를 두고 공개 의도를 보여 주는 신호지만 출시 발표는 아니며, 12월 3일 기준으로 가중치와 모델 카드는 없었다고 정리했다. The New Stack도 Reddit에서 이 언급이 화제가 되었지만 **알리바바가 그런 모델을 공식 발표하지는 않았다**고 썼다. 실제로 Hugging Face에는 Qwen4-27B의 양자화 빌드를 올리려고 미리 이름만 만들어 둔 빈 저장소들이 여럿 생겨 있다.

Qwen4-35B-A3B의 모델 카드는 Qwen4 오픈 모델 시리즈가 이제 오고 있다고만 적고, 다음 모델을 밝히지 않았다(enjoy.dev 인용). Yotta Labs는 Qwen3.8 세대에서 27B 가중치가 대표 모델 출시 약 열흘 뒤에 나왔다고 짚었지만, 같은 일정이 반복된다는 보장은 없다. **현재 확인되는 것은 이름과 역할, 그리고 코드 준비까지다.**

---

## 10. 주장별 확인 결과

| 게시글의 내용 | 판정 | 요지 |
|---|---|---|
| Qwen4-35B-A3B가 새로 나왔다 | 사실 | 2026년 12월 3~4일 Apache 2.0으로 공개, Qwen4 첫 오픈 가중치 모델 |
| 에이전트 성능이 크게 올랐다 | 회사 자료와 일치 | 27B 대비 DeepSWE +19.6, Terminal Bench 4.1 +15.6. 다만 회사가 고른 비교표 |
| Dense 모델의 단단함을 따라가지 못한다 | 부분적 근거 있음 | 출력 토큰 과다, 추론 축소 시 실패 경고, 이전 세대 Dense 우위 경향. Qwen4 세대 동일 조건 독립 비교는 미확인 |
| Qwen3.8-27B와 자체 벤치로 비교했다 | 검증 불가 | 과제, 설정, 장비, 반복 횟수 미공개 |
| 일상용으로는 Dense가 확실히 좋다 | 개인 평가 | '일상용'과 '좋다'의 기준이 정의되지 않음. 메모리는 Dense가 적고, 속도는 MoE가 빠름 |
| 알리바바에 Dense 모델을 요청 | 맥락상 타당 | Qwen4-27B는 이름과 코드 지원까지 확인, 가중치와 날짜는 미정 |

---

## 11. 직접 고르거나 비교하려면

### 11.1 쓰임새에 따라 나누어 보기

아래는 지금까지 확인한 특성을 바탕으로 한 선택 기준이다. 절대적인 규칙이 아니라 출발점이다.

```mermaid
flowchart TD
    S["어떤 일에 쓸 것인가"] --> Q1{"여러 단계의 에이전트 코딩이나<br/>100만 토큰급 긴 문맥이 핵심인가"}
    Q1 -->|"예"| A1["Qwen4-35B-A3B 우선 검토<br/>추론 단계 high 이상, 넉넉한 컨텍스트"]
    Q1 -->|"아니오"| Q2{"그래픽 메모리가 16~20GB대로<br/>빠듯한가"}
    Q2 -->|"예"| A2["Qwen3.8-27B 4비트 검토<br/>속도는 느릴 수 있음"]
    Q2 -->|"아니오"| Q3{"짧은 질문에 간결하고<br/>일관된 답이 중요한가"}
    Q3 -->|"예"| A3["두 모델을 같은 질문 묶음으로<br/>직접 비교 후 결정"]
    Q3 -->|"아니오"| A4["처리량이 중요하면 MoE,<br/>지식형 질문 비중이 크면 Dense"]
```

### 11.2 '단단함'을 재는 자체 벤치마크 만들기

게시자처럼 자체 벤치마크를 돌려 보려면, 단단함을 측정 가능한 항목으로 바꾸는 것이 출발점이다. 예를 들어 같은 질문을 여러 번 던졌을 때 답이 얼마나 일관된지, 도구 호출 형식이 몇 번 깨지는지, 반복에 빠지는 비율은 얼마인지, 정답까지 쓴 출력 토큰과 시간은 얼마인지를 기록할 수 있다.

조건을 맞추는 것도 중요하다. 두 모델의 양자화 수준, 추론 단계, 샘플링 설정, 컨텍스트 길이를 같게 두어야 한다. Qwen은 Qwen4-35B-A3B에 대해 추론 모드에서 temperature 1.0, top-p 0.95, top-k 20을 권했다(enjoy.dev 인용). Ollama는 코딩 에이전트에 64k 이상의 컨텍스트를 권하지만, 그래픽 메모리가 24GiB 미만이면 기본값이 4k라서 설정을 바꾸지 않으면 에이전트가 쉽게 실패할 수 있다. 이런 설정 차이는 모델의 실력 차이처럼 보일 수 있으므로 기록해 두어야 한다.

다음은 형식을 보여 주기 위한 **예시 기록표**다. 실제 측정값이 아니다.

```text
[과제 묶음] 일상 질문 30개, 도구 호출 과제 20개, 코드 수정 과제 10개
[공통 설정] 4비트 양자화, 추론 단계 high, 컨텍스트 64k, 같은 샘플링 값
[반복] 과제마다 3회
[기록 항목]
  - 정답 여부와 3회 중 일치 횟수
  - 도구 호출 형식 오류 횟수
  - 반복·중단 발생 여부
  - 출력 토큰 수, 첫 토큰까지 시간, 전체 소요 시간
  - 최대 메모리 사용량
```

### 11.3 두 모델을 함께 쓰는 방법

반드시 하나를 고를 필요는 없다. 앞의 커뮤니티 토론에서 한 사용자가 27B Dense와 35B MoE를 한 쌍으로 갖추는 것이 이상적이라고 말한 것처럼, 짧은 질문과 지식형 질문은 Dense에, 긴 문맥을 다루거나 여러 단계를 이어 가는 에이전트 작업은 MoE에 맡기는 식으로 나누어 쓸 수 있다. 메모리가 충분하다면 이런 조합이 각 구조의 장점을 살리는 현실적인 방법이다.

---

## 12. 정리하며

게시글은 짧지만 정확한 관찰을 담고 있다. Qwen4-35B-A3B는 실제로 2026년 12월 3~4일 공개된 Qwen4 세대의 첫 오픈 가중치 모델이며, 알리바바가 공개한 비교표에서 Dense 모델 Qwen3.8-27B를 12개 항목 중 10개에서 앞섰다. 특히 에이전트형 코딩 항목에서 차이가 크다. "에이전트 성능이 크게 올랐다"는 평가는 이 자료와 맞는다.

"Dense의 단단함을 따라가지 못한다"는 평가는 게시자의 비공개 테스트에 근거하므로 그대로 검증할 수는 없다. 다만 같은 방향을 가리키는 공개 근거는 있다. 독립 평가에서 이 모델은 같은 등급 중앙값의 약 1.8배에 이르는 출력 토큰을 썼고, 모델 카드는 추론 단계를 낮추면 실패와 재시도가 늘 수 있다고 경고하며, 이전 세대의 독립 평가에서는 같은 크기대에서 Dense 27B가 MoE 35B-A3B보다 종합 점수가 높은 경향이 있었다. 반면 MoE가 에이전트 작업에서 Dense를 앞선 사례와, 메모리·속도 때문에 MoE를 더 원하는 사용자도 분명히 존재한다.

결국 두 구조는 우열보다 **역할의 차이**로 보는 편이 정확하다. 그리고 게시자가 기다리는 Qwen4 세대의 Dense 모델 Qwen4-27B는 이름과 역할, 코드 지원까지는 확인되지만, 가중치와 출시일은 2026년 12월 5일 현재 공개되지 않았다. 그 모델이 나오면 같은 세대 안에서 Dense와 MoE를 같은 조건으로 비교할 수 있게 되고, 게시자가 말한 '단단함'이 구조의 차이인지, 세대나 설정의 차이인지도 더 분명하게 가려 볼 수 있을 것이다.

---

## 참고 자료

조사 기준일은 2026년 12월 5일이다. 모델 공개 상황, 가격, 평가 점수는 이후 달라질 수 있다.

**Qwen4-35B-A3B 공개와 사양**
- Pandaily, Alibaba Releases Qwen4-35B-A3B, the First Mid-Size Qwen4 Open Weights (2026-12-03 게시): https://pandaily.com/qwen4-35b-a3b-open-weights
- enjoy.dev, Qwen4-35B-A3B is the first open Qwen4. How to run it locally, and how good it is (2026-12-04): https://enjoy.dev/blog/qwen4-35b-a3b/
- OrcaRouter, Qwen4-35B-A3B: 256 Experts, 1M Context, Apache 2.0 (2026-12-04): https://www.orcarouter.ai/blog/qwen4-35b-a3b-release
- CellCog, Qwen4-35B-A3B: The First Open-Weight Qwen4 Model (2026-12-04): https://cellcog.ai/blog/qwen4-35b-a3b/
- Emergent, Alibaba Releases Open-Weight Qwen4-35B-A3B, 1M Context (2026-12-04): https://emergent.sh/news/alibaba-releases-open-weight-qwen4-35b-a3b-1m
- DEV Community, Qwen 4 Is Downloadable, MiniMax M4 Is a Promise (2026-12-04): https://dev.to/ibrahim_moustafa_0b93eaa8/qwen-4-is-downloadable-minimax-m4-is-a-promise-hc0
- CometAPI, Qwen4-35B-A3B 유출 정리 (2026-11-30 기준): https://www.cometapi.com/ko/qwen4-35b-a3b-rumors/
- agentspulse, Qwen 4 35B A3B Benchmarks, Architecture, and Local GGUF Limits: https://agentspulse.github.io/tutorials/qwen-4-35b-a3b-benchmarks/

**독립 평가**
- The New Stack, Alibaba's open-weight Qwen4 model is the smartest in its size class, but burns way more tokens (2026-12-04): https://thenewstack.io/alibaba-qwen4-open-weights/
- Trending Topics, Qwen4-35B: Alibaba's Small Open Model Leads Its Class: https://www.trendingtopics.eu/qwen4-35b-alibaba-open-weight-artificial-analysis-en/
- wpnews, Qwen4 35B A3B – Artificial Analysis: https://wpnews.pro/news/qwen4-35b-a3b-artificial-analysis
- Artificial Analysis, Sub-32B open weights (2026-04-13): https://artificialanalysis.ai/de/articles/sub-32b-open-weights
- Artificial Analysis, Qwen3.8 27B vs Qwen3.6 35B A3B 비교: https://artificialanalysis.ai/models/comparisons/qwen3-8-27b-vs-qwen3-6-35b-a3b

**Qwen3.8-27B와 이전 세대**
- Hugging Face, Qwen/Qwen3.8-27B 모델 카드: https://huggingface.co/Qwen/Qwen3.8-27B
- Alibaba Cloud, Alibaba Unveils Qwen3.8-27B: https://www.alibabacloud.com/blog/603463
- GitHub, QwenLM/Qwen3.8: https://github.com/QwenLM/Qwen3.8
- 상하이 뉴욕대 RITS, Qwen3.8-27B: Frontier Agentic Scores on a Single Consumer GPU: https://rits.shanghai.nyu.edu/ai/qwen3-8-27b-one-gpu/
- 위키독스, Qwen 3.8 27B 해설 (2026-08-15): https://wikidocs.net/blog/@jaehong/28556/
- Alibaba Cloud, Qwen3.6-35B-A3B 출시 블로그: https://www.alibabacloud.com/blog/qwen3-6-35b-a3b-thinking-open-weights-uncompromised-agentic-coding_603043
- The New Stack, Qwen3.8-Flash 출시 (2026-08-28): https://thenewstack.io/qwen38-flash-previews-qwen4/
- The New Stack, With Qwen4-Max, Alibaba puts the open source jacket back on the hanger (2026-11-16): https://thenewstack.io/qwen4-max-alibaba-open-weights/?p=22843746

**커뮤니티 측정과 사용 경험**
- GitHub, stared/benching-local-llms-on-apple-silicon: https://github.com/stared/benching-local-llms-on-apple-silicon
- Hugging Face, RaynarDM/apple-silicon-llm-benchmarks: https://huggingface.co/datasets/RaynarDM/apple-silicon-llm-benchmarks
- Hugging Face, unsloth/Qwen3.6-35B-A3B-GGUF 토론 #10: https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF/discussions/10
- Hugging Face 포럼, Qwen 3.6 35B A3B did the agentic spec workflow 13 models couldn't: https://discuss.huggingface.co/t/qwen-3-6-35b-a3b-did-the-agentic-spec-workflow-13-models-couldnt-174-reqs-on-the-openai-sdk-no-scaffolding/175573
- Hugging Face, Qwen/Qwen3.8-27B 토론 #43: https://huggingface.co/Qwen/Qwen3.8-27B/discussions/43

**Qwen4-27B 준비 상황**
- CryptoBriefing, Alibaba prepares to release Qwen4-27B model via Hugging Face: https://cryptobriefing.com/alibaba-qwen4-27b-hugging-face-release/
- Yotta Labs, Qwen 4 27B: Release Date, What's Confirmed: https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026
- Pasquale Pillitteri, Alibaba unveils Qwen 4 and a 10 trillion parameter roadmap: https://pasqualepillitteri.it/en/news/17552/qwen-4-alibaba-apsara-en
- Particle, Hugging Face Adds Qwen4 Support as Alibaba Prepares Qwen4-27B Release: https://particle.news/story/hugging-face-adds-qwen4-support-as-alibaba-prepares-qwen4-27b-release

---

*작성일: 2026년 12월 5일*
