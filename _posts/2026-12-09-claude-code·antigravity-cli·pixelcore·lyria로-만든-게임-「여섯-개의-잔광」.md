---
title: "Claude Code·Antigravity CLI·pixelcore·Lyria로 만든 게임 「여섯 개의 잔광」"
date: 2026-12-09 07:00:00 +0900
categories: [AI,  Claude Code & Google Antigravity]
mermaid: [True]
tags: [AI,  claude-code,  antigravity-cli,  game-developer,  PixelCore,  Lyria,  Claude.write]
---


기준 시점: 2026-12-09 (한국 시간)

## 1. 이 글은 무엇을 다루는가

2026년 12월 초, 한 작성자가 [Threads](https://www.threads.com/share/BAglUmlAjE)에 짧은 경험담을 올렸다. 자기 전에 Claude Code에 게임 하나를 맡겼는데 출근해서 보니 완성돼 있었다는 내용이다. 대본은 Claude Code에 연결한 Antigravity CLI를 통해 Gemini가 쓰고, 픽셀아트는 pixelcore 스킬로 그리고, 음악은 Gemini API로 Google Lyria를 불러 열한 곡을 만들었다고 했다. 앱스토어와 플레이스토어 심사 제출, 홍보 영상까지 알아서 해두라고 지시했다고도 적었다. 후속 글에서는 플레이스토어 링크를 공개하고, 앱스토어는 출시 심사 중이라고 밝혔다.

작성자의 소감은 두 가지였다. 사람의 마음을 움직이는 이야기와 음악은 끝까지 사람의 영역일 줄 알았는데 AI가 거기까지 들어오고 있다는 것, 그리고 만드는 속도가 완전히 달라졌으니 앞으로 사람에게 남는 것은 무엇을 만들지 고르는 눈과 무엇에 마음이 움직이는지 아는 감각이 아니겠느냐는 것이다.

이 글은 그 이야기에 나온 도구가 각각 무엇이고 어떻게 맞물리는지, 어디까지가 확인되는 사실이고 어디부터 알 수 없는지, 같은 일을 따라 하려면 무엇을 조심해야 하는지를 설명한다.

### 먼저 확인되는 것

게임은 실제로 [Google Play](https://play.google.com/store/apps/details?id=kr.carev.sixafterglows)에 올라와 있다. 2026-12-09에 확인한 등록 정보는 다음과 같다.

| 항목 | 내용 |
|---|---|
| 제목 | 여섯 개의 잔광 (영문 Six Afterglows) |
| 장르 | 어드벤처 |
| 가격 | 3,300원 (작성자가 공유한 한국 스토어 표시 기준) |
| 등급 | 전체이용가 (영문 페이지는 3세 이상) |
| 다운로드 | 0+ |
| 업데이트 날짜 | 2026-12-08, 변경 사항은 첫 출시 |
| 분량과 언어 | 약 40분, 한국어와 영어, 완전 오프라인 |
| 수익 장치 | 설명상 광고와 인앱 결제 없음 |
| 데이터 | 개발자 신고 기준 수집·제3자 공유 없음 |
| 음악 | 11곡 |

이야기는 몇 달째 암막 커튼을 친 방에서 시작한다. 잠들지 못한 겨울 새벽, 주인공 지안이 빈 유리 랜턴을 들고 문밖으로 나선다. 하룻밤 동안 7세, 12세, 17세, 23세, 28세, 31세의 자신을 차례로 만나고, 만남마다 픽셀 세계에 빛의 색이 하나씩 더해진다. 스토어 설명은 이 작품이 우울, 상실, 후회를 다룬다고 알리고 상담 창구 안내 사이트를 함께 적어 두었다.

작성자가 말한 음악 열한 곡은 스토어의 11곡 표기와 일치한다. 반면 "하룻밤 만에 AI가 만들었다"는 제작 과정 자체는 작성자의 설명이며, 작업 기록이 공개되지 않아 외부에서 검증할 수 없다. 조회한 스토어 설명에서는 AI 사용에 대한 언급을 확인하지 못했다.

## 2. 배경: 코딩 도구가 제작 총괄이 되었다

Claude Code는 Anthropic이 만든 에이전트형 코딩 도구다. 에이전트란 질문에 답만 하는 챗봇과 달리, 파일을 만들고 명령을 실행하고 결과를 확인하며 다음 행동을 스스로 정하는 프로그램을 말한다. 터미널(글자로 명령을 입력하는 창)에서 명령을 실행할 수 있으므로, 터미널에서 부를 수 있는 도구라면 무엇이든 작업 중에 가져다 쓸 수 있다.

이번 사례의 핵심이 여기에 있다. Claude Code가 게임을 통째로 "혼자" 만든 것이 아니라, 잘하는 일이 서로 다른 도구들을 불러 모아 조립하는 총괄 역할을 했다. 영화로 치면 작가, 미술, 음악 담당을 섭외하고 결과물을 받아 편집하는 프로듀서에 가깝다.

밤새 일을 맡길 수 있게 된 데에는 권한 방식의 변화가 있다. 예전의 코딩 에이전트는 명령을 실행할 때마다 사람의 승인을 기다려서, 자고 일어나면 첫 번째 승인 창에서 멈춰 있기 쉬웠다. Claude Code에는 사람 대신 별도의 분류 모델이 각 행동을 검사해 위험해 보이는 것만 막는 auto mode가 있다. Anthropic은 2026년 8월 14일부터 Pro, Max, Team 요금제의 새 세션에서 auto mode를 기본값으로 바꾸겠다고 공지했고, 공식 문서는 v2.1.283 이상의 터미널과 VS Code 대화형 세션이 auto mode로 시작한다고 안내한다.

## 3. 동작 원리와 구조

### 3.1 전체 흐름

아래 그림에서 실선은 작성자가 설명했거나 스토어에서 확인되는 연결이고, 점선은 방법이나 결과가 확인되지 않은 부분이다.

```mermaid
flowchart TD
    HUMAN["작성자의 지시"] --> CC["Claude Code<br/>총괄과 코드 작성"]
    CC --> AGY["Antigravity CLI"]
    AGY --> GEM["Gemini<br/>대본 작성"]
    CC --> PIX["pixelcore 스킬<br/>픽셀아트"]
    CC --> LYR["Gemini API의 Lyria<br/>음악 11곡"]
    GEM --> BUILD["게임 빌드"]
    PIX --> BUILD
    LYR --> BUILD
    BUILD --> PLAY["Google Play 공개"]
    BUILD -.-> APPLE["App Store 심사 중"]
    PIX -.-> PROMO["홍보 영상"]
```

### 3.2 Antigravity CLI: Claude가 Gemini에게 원고를 청탁하는 통로

CLI(Command Line Interface)는 글자 명령으로 쓰는 프로그램이다. Antigravity CLI는 Google의 터미널용 에이전트이며 실행 명령은 `agy`다.

이 도구에는 사람이 화면 앞에 없어도 쓰는 헤드리스(headless) 방식이 있다. 공식 문서에 따르면 `-p` 옵션에 지시문을 넣으면 한 번 실행하고 응답을 돌려준 뒤 종료한다. 결과는 표준 출력으로, 오류와 진행 상황은 별도의 오류 출력으로 나뉘며, 출력 형식은 일반 텍스트나 JSON(기계가 읽기 쉬운 데이터 형식)을 고를 수 있다. 처음 한 번은 사람이 대화형으로 로그인해 두어야 하고, 이후에는 저장된 인증 정보를 쓴다.

따라서 Claude Code 입장에서 Gemini에게 대본을 맡기는 일은 터미널 명령 한 줄이 된다. 형태는 다음과 같다. 공식 문서의 옵션을 조합한 예시이며 직접 실행해 보지는 않았다(문서 확인 기준 2026-12-08).

```bash
agy -p "게임 시나리오 초안을 story.md 파일로 작성해 줘" \
    --output-format json \
    --print-timeout 15m
```

작성자가 실제로 이 방식으로 연결했는지, 플러그인이나 MCP(AI에 외부 도구를 붙이는 표준 규격) 같은 다른 방식을 썼는지는 확인하지 못했다. 대본에 쓰인 Gemini 모델의 버전도 알 수 없다.

약관 문제는 명확한 편이다. Google은 Antigravity FAQ에서 수정하지 않은 Antigravity CLI를 헤드리스로 실행하는 것은 다른 에이전트가 도구나 하위 에이전트로 부르는 경우까지 약관상 허용된다고 답한다. 반대로 Antigravity의 로그인 토큰을 꺼내 제3자 프로그램에 직접 넣는 방식, 실행 환경을 우회하는 방식, 계정 이용권을 여러 사람이 나눠 쓰는 방식은 금지된다. 겉보기에는 비슷해도 `agy`를 통째로 부르는 것과 인증 정보를 빼다 쓰는 것은 다르게 취급된다.

### 3.3 pixelcore: 그림 생성 모델이 아니라 "그리는 법과 엔진"

스킬(Agent Skill)은 에이전트에게 특정 작업의 절차와 도구를 알려 주는 폴더 묶음이다. 중심에는 `SKILL.md`라는 설명 문서가 있고, 필요한 스크립트와 자료가 함께 들어 있다.

pixelcore는 GitHub에 MIT 라이선스(상업적 이용을 포함해 폭넓게 허용하는 공개 라이선스)로 올라온 픽셀아트용 스킬이다. 이름만 들으면 그림을 뽑아 주는 AI 모델 같지만 구조가 다르다. 의존성 없이 WebGL2(브라우저의 그래픽 가속 기술)와 Web Audio로 만든 모듈 146개짜리 자체 엔진이 들어 있고, 에이전트가 코드를 작성하면 엔진이 깊이감 있는 화면 층, 표면 재질, 조명, 움직임을 조합해 빛을 계산한 뒤 정해진 색상표에 맞춘다. 저장소는 스프라이트 시트(캐릭터 동작을 한 장에 모아 그린 원화)에서 가져오는 그림이 없다고 설명한다. 다만 저장소의 전시 예시 중에는 그림 생성 모델로 만든 것도 따로 구분돼 있다.

필요한 환경은 결과를 볼 WebGL2 지원 브라우저, 스크립트 실행용 Node.js 22 이상과 Chrome 또는 Chromium이며, MP4나 GIF로 뽑으려면 ffmpeg가 선택적으로 필요하다. 설치는 `npx skills add xikhar/pixelcore` 한 줄이다.

흥미로운 점은 이 스킬이 갓 나온 도구라는 것이다. 여러 소개 글은 공개일을 2026-12-04로 적고 있고, 12월 8일 조회 시점의 GitHub 별(관심 표시) 수는 약 1,600개였다. 공개일이 맞다면 작성자는 나온 지 며칠 안 된 도구를 곧바로 상용 게임에 투입한 셈이다.

pixelcore에는 화면을 녹화하는 스크립트가 있어 홍보 영상 제작에도 쓸 수 있다. 이번 홍보 영상이 실제로 그렇게 만들어졌는지는 확인하지 못했다.

### 3.4 Lyria: API 호출 한 번에 한 곡

API는 프로그램이 다른 서비스를 호출하는 창구다. Lyria는 Google DeepMind의 음악 생성 모델이며, Gemini API를 통해 호출할 수 있다.

2026-12-09 기준 최신 세대는 Lyria 3.5다. Google은 2026-07-29에 Flow Music에서 먼저 선보였고, 2026-09-04에 Gemini 앱과 Gemini API로 확대했다. API 모델명은 `lyria-3.5`이고 미리보기(preview) 단계다. 글 지시를 받아 44.1kHz 스테레오 음원과 가사를 만들며, 한 곡 길이는 몇 분 수준이다. 생성은 한 번의 요청으로 끝나는 방식이라 만든 곡을 대화하듯 이어서 고칠 수 없고, 마음에 들지 않으면 지시를 바꿔 다시 생성해야 한다. 결과물에는 SynthID(사람 귀에는 들리지 않지만 AI 생성임을 식별하는 워터마크)가 들어간다.

작성자가 어느 Lyria 버전을 썼는지는 밝히지 않았다.

### 3.5 밤새 멈추지 않게 하는 장치

작성자가 어떤 설정으로 밤샘 작업을 돌렸는지는 알 수 없다. 다만 Claude Code가 공식적으로 제공하는 장치를 보면 원리를 이해할 수 있다.

auto mode는 한 차례의 작업 안에서 승인 요청을 없애 준다. 그러나 Claude가 "끝났다"고 판단하면 거기서 멈춘다. `/goal`은 완료 조건을 적어 두면 매 차례가 끝날 때마다 별도의 작은 모델이 조건 충족 여부를 판정하고, 미달이면 다음 작업을 자동으로 시작하게 한다. 일을 한 모델과 채점하는 모델이 다르다는 것이 특징이다. 조건이 충족되거나, 달성이 불가능하다고 판정되거나, 사람이 고쳐야 하는 오류가 나면 목표가 해제된다.

여기에 중요한 한계가 있다. 채점 모델은 명령을 실행하거나 파일을 직접 열어 보지 않고, 대화에 드러난 내용만 읽는다. "게임이 재미있다"나 "심사가 통과됐다"처럼 대화 안에 증거가 남기 어려운 조건은 제대로 판정할 수 없다. "빌드 명령이 오류 없이 끝난다", "음원 파일이 11개 존재한다"처럼 출력으로 보여 줄 수 있는 조건이어야 한다.

```mermaid
flowchart TD
    GOAL["완료 조건 설정"] --> WORK["Claude가 작업 수행"]
    WORK --> CHECK["auto mode 분류기<br/>행동별 위험 검사"]
    CHECK -->|"허용"| RUN["명령 실행"]
    CHECK -->|"차단"| WORK
    RUN --> EVAL["별도 모델이<br/>대화 내용으로 판정"]
    EVAL -->|"미달"| WORK
    EVAL -->|"충족 또는 불가"| END["종료"]
```

비대화형 실행의 예시는 다음과 같다. 공식 문서의 형식을 따랐으며 직접 실행해 보지는 않았다. `/goal`은 권한 방식을 바꾸지 않으므로 auto mode를 따로 지정한다.

```bash
claude -p "/goal 빌드가 성공하고 음원 파일 11개가 있음을 명령 출력으로 보인다. 또는 40턴 후 중단" \
    --permission-mode auto \
    --output-format stream-json --verbose
```

## 4. 사례와 수치

### 4.1 음악 비용

Gemini API 공식 요금표(2026-12-09 확인)는 Lyria를 유료 등급에서만 제공하며 가격은 다음과 같다.

| 모델 | 단위 | 가격 |
|---|---|---|
| Lyria 3.5 | 완곡 1곡 | 0.08달러 |
| Lyria 3 Pro Preview (구세대) | 완곡 1곡 | 0.08달러 |
| Lyria 3 Clip Preview (구세대) | 30초 1곡 | 0.04달러 |

11곡을 Lyria 3.5로 한 번씩만 만들었다고 가정하면 0.88달러다. 이것은 필자의 단순 계산이고, 실제로는 다시 생성한 횟수만큼 늘어난다. 게임 한 편의 제작비 전체도 아니다. Claude Code와 Antigravity 이용료, 개발자 계정 비용이 따로 든다.

### 4.2 심사 제출과 심사 시간

댓글에서 한 이용자는 플레이스토어 심사 통과에 얼마나 걸렸는지 물었다. 확인한 자료에서 작성자의 답은 없고, 정확한 소요 시간은 알 수 없다. 알 수 있는 것은 스토어의 업데이트 날짜가 12월 8일이라는 점과 두 회사가 공개한 일반 기준이다.

| 구분 | 공식 안내 |
|---|---|
| Google Play | 일부 계정은 더 꼼꼼히 심사하며, 예외적인 경우 7일 이상 걸릴 수 있음 |
| Apple App Store | 제출물의 50% 이상을 24시간 안에, 90%를 48시간 안에 심사 |

Apple의 수치에는 현장의 다른 목소리가 있다. The Next Web은 The Information 보도를 인용해 2026년 1분기 신규 앱 제출이 전 분기보다 84% 늘었고, 3월에는 개발자들이 7일에서 30일 이상의 지연을 겪었다고 전했다. AI로 손쉽게 코드를 짜는 이른바 바이브 코딩이 원인으로 지목됐다. 이후 상황이 나아졌다는 분석도 있지만, Apple 개발자 포럼에는 가을까지도 몇 주째 대기 중이라는 글이 올라와 있다(커뮤니티 보고). 작성자의 "앱스토어 심사 중"이라는 말은 이런 배경에서 보면 이상한 일이 아니다.

또 다른 이용자는 심사 담당자들이 힘들겠다며 이제 등록비가 생길 것 같다고 적었다. 등록비는 이미 있다. Google Play 개발자 계정은 일회성 25달러 등록비를 내야 하고, Apple은 연 단위 개발자 프로그램 회비를 받는다(통상 연 99달러로 알려져 있으며 이번 조사에서 금액을 공식 페이지로 재확인하지는 못했다). 다만 앱 한 건을 올릴 때마다 내는 비용은 아니므로, 제출 폭증을 걱정하는 문제의식 자체는 남는다. Apple은 심사 안내 페이지에서 본질적으로 같은 앱을 여러 개 반복 제출하면 심사를 지연시키고 통과하지 못할 위험이 있다고 경고한다(심사 지침 4.3).

### 4.3 "하룻밤"에 포함되지 않았을 수 있는 것

처음 출시하는 사람이라면 같은 속도를 기대하기 어렵다. 2023-11-13 이후에 만든 Google Play 개인 개발자 계정은 정식 출시를 신청하기 전에 비공개 테스트를 해야 하며, 최소 12명의 테스터가 14일 연속 참여 상태를 유지해야 한다. AI가 아무리 빨라도 이 14일은 줄일 수 없다.

이번 게임이 12월 8일 자로 이미 정식 공개된 점, 같은 개발자의 다른 앱이 함께 확인되는 점을 보면 계정과 출시 환경은 이미 갖춰져 있었던 것으로 보인다(필자 해석). 작성자의 계정 유형과 생성 시점은 알 수 없으므로 이 규정이 적용되는 계정인지는 확인하지 못했다.

또한 제3자 안내 자료에 따르면 Google Play의 개발자용 API로는 새 앱의 첫 업로드를 할 수 없고 Play Console 웹 화면에서 해야 한다. 이 제약을 공식 문서로 확인하지는 못했다. 사실이라면 첫 업로드는 사람이 했거나 에이전트가 브라우저를 조작했어야 하는데, 어느 쪽인지는 알 수 없다.

## 5. 한계와 트레이드오프

### 5.1 완성과 성공은 다른 말이다

확인되는 것은 스토어의 실제 등록 상태이고, 하룻밤 사이에 만들어졌다는 것은 작성자의 설명이다. 다운로드는 아직 0+로 표시되고 평점도 없다. 이 글의 필자는 게임을 직접 해보지 않았으므로 이야기와 음악의 수준을 평가하지 않는다. 댓글의 한 이용자는 느낌이 좋다고, 다른 이용자는 품질이 좋아 보인다고 했지만 몇 사람의 첫인상이다.

작성자는 오래 붙잡아야 성공한다는 공식이 깨지고 있는 것 같다고 했다. 지금 단계에서 근거가 있는 말은 "출시까지 걸리는 시간이 크게 줄 수 있다"까지다. 팔리는지, 기억에 남는지는 시간이 지나야 알 수 있다.

### 5.2 사람이 자는 동안의 판단은 누가 하는가

auto mode는 안전장치이지 보증이 아니다. Anthropic은 2026-03-25 기술 블로그에서 분류기가 실제 과잉 행동(시키지 않은 일을 하려는 행동) 사례의 17%를 놓쳤다고 직접 밝혔다. 정상 행동을 잘못 막는 비율은 0.4%였다. 자사가 자사 데이터로 측정한 수치이며 모델과 설정이 바뀌면 달라질 수 있다. Anthropic은 이 기능을 격리 환경(sandbox) 안에서 쓰는 여러 방어막 중 하나로 설명한다.

스토어 제출은 특히 신중해야 하는 행동이다. 본인 명의로 대중에게 공개되고, 가격을 매겨 돈을 받으며, 개인정보 처리 방식과 연령 등급을 개발자가 신고하는 일이기 때문이다. 신고 내용이 틀리면 책임은 에이전트가 아니라 계정 주인에게 있다.

### 5.3 조용히 실패하는 경우

Antigravity CLI의 공식 문서에는 밤샘 자동화에서 꼭 알아야 할 동작이 적혀 있다. 헤드리스 실행 중 승인이 필요한데 받을 방법이 없으면 그 행동만 거부하고 실행은 계속되며, 종료 코드 0(성공 표시)으로 끝난다. 알림은 오류 출력에만 남는다. 종료 코드만 보는 자동화는 파일이 만들어지지 않았는데도 성공으로 착각할 수 있다. 결과 파일이 실제로 생겼는지 따로 확인해야 한다.

Claude Code의 비대화형 실행에서도 분류기가 막은 행동은 거부된 채 나머지 작업이 이어진다. 아침에 "완성"이라는 보고를 받았다면 무엇이 막혔는지도 함께 읽어야 한다.

### 5.4 스스로 한 일을 스스로 칭찬하는 문제

Anthropic은 장시간 앱 개발용 실행 틀을 다룬 기술 글에서, 에이전트에게 자기 결과물을 평가하게 하면 사람 눈에는 평범한 수준이어도 자신 있게 칭찬하는 경향이 있다고 적었다. 작업자와 평가자를 분리하는 것이 대책으로 제시된다. 게임처럼 "재미"와 "감동"이 품질인 결과물은 자동 검사로 대신할 수 없다. 빌드가 되는지는 기계가 확인해도, 대사가 마음에 닿는지는 사람이 끝까지 해 봐야 안다.

특히 이 게임은 우울과 상실을 다룬다. 이런 주제의 문장은 읽는 사람의 상태에 따라 무게가 달라지므로, 어떤 도구가 썼든 출시 전에 사람이 전 분량을 읽는 절차가 필요하다고 본다(필자 해석).

### 5.5 저작권

Gemini API 추가 약관은 Google이 생성물의 소유권을 주장하지 않는다고 정한다. 동시에 Google은 다른 이용자에게 같거나 비슷한 결과물이 생성될 수 있다고 밝히며, 사용에 대한 책임은 이용자에게 있다. "Google이 갖지 않는다"가 "내가 저작권을 갖는다"는 뜻은 아니다. Google의 다른 API 약관 조항과 Lyria 음원의 상업적 배포가 어떻게 맞물리는지 묻는 글이 개발자 포럼에 올라와 있으며, 이에 대한 공식 결론은 확인하지 못했다.

한국에서는 문화체육관광부와 한국저작권위원회의 2025년 6월 안내서가 기준이 된다. 인간의 창작적 기여가 없는 AI 산출물 자체는 저작권 등록이 불가능하다. 사람이 수정·가필했거나, 산출물을 선택하고 배열한 부분 등은 그 기여 범위에서 인정될 수 있다. 지시문 한 번으로 만든 대사와 음악은 누군가 그대로 가져다 써도 막기 어려울 수 있다는 뜻이다. 구체적 판단은 사안마다 다르므로 상업 서비스라면 전문가 확인이 필요하다.

### 5.6 남의 스킬을 설치한다는 것

스킬에는 지시문뿐 아니라 실행되는 스크립트가 들어 있다. 에이전트가 승인 없이 움직이는 환경에서 갓 공개된 스킬을 설치한다면, 설치 전에 내용을 읽어 보고 격리된 작업 폴더에서 돌리는 것이 안전하다. pixelcore에서 보안 문제가 보고됐다는 자료는 확인하지 못했으며, 이는 외부 스킬 전반에 해당하는 권고다.

## 6. 실무 시사점

### 6.1 도구를 섞는 설계

이 사례에서 배울 점은 "어느 모델이 최고인가"보다 "역할을 어떻게 나누는가"다. 총괄 에이전트가 명령줄과 API로 전문 도구를 부르고, 결과를 파일로 주고받으면 각 부품을 따로 바꿔 끼울 수 있다. 업무 시스템에서도 문서 초안, 시각 자료, 검증을 서로 다른 도구에 맡기는 구조로 옮겨 쓸 수 있다.

### 6.2 밤에 맡기기 전의 점검표

작성자의 방식을 참고하려는 사람에게는 다음 항목을 권한다.

- 완료 조건을 파일 개수, 빌드 성공처럼 출력으로 증명할 수 있게 적는다.
- 턴 수나 시간, 비용의 상한을 건다.
- 스토어 최종 제출, 가격 설정, 결제처럼 되돌리기 어려운 단계는 사람이 누르도록 남긴다. 모델의 판단이 아니라 거부 규칙으로 막는 편이 확실하다.
- 하위 도구의 종료 코드만 믿지 말고 산출물이 실제로 있는지 검사한다.
- API 키와 서명 키(앱의 제작자를 증명하는 파일)는 작업 범위를 좁혀 제공한다.
- 아침에는 차단되거나 건너뛴 항목의 기록을 먼저 읽는다.

한 이용자는 심사 제출과 홍보 영상까지 맡긴 점이 인상적이라며 아침에 확인할 것이 많았겠다고 적었다. 정확한 지적이다. 만드는 시간이 줄어든 만큼 확인하는 일의 비중은 커진다.

### 6.3 사람에게 남는 것

작성자는 무엇을 만들지 고르는 눈과 무엇에 마음이 움직이는지 아는 감각을 꼽았다. 필자는 여기에 하나를 더 보태고 싶다. 자기 이름으로 내놓은 것을 책임지는 일이다. 대본을 Gemini가 쓰고 음악을 Lyria가 만들어도, 스토어의 개발자 이름은 사람의 것이고 3,300원을 낸 이용자에게 답해야 하는 것도 사람이다. 고르는 눈은 만들기 전에만 필요한 것이 아니라, 만들어진 것을 내보낼지 말지 정하는 마지막 순간에도 필요하다(필자 해석).

## 7. 검증 요약표

| 내용 | 구분 | 비고 |
|---|---|---|
| 게임이 Google Play에 공개됨, 11곡, 약 40분 | 확인된 사실 | 2026-12-09 스토어 조회 |
| 자는 동안 완성됨 | 작성자 설명 | 작업 기록 비공개 |
| 대본 Gemini, 그림 pixelcore, 음악 Lyria | 작성자 설명 | 모델 버전 미상 |
| App Store 심사 중 | 작성자 설명 | 확인하지 못함 |
| `agy -p` 호출을 타 에이전트에서 사용 가능 | 확인된 사실 | Antigravity 문서와 FAQ |
| pixelcore는 코드와 자체 엔진 방식 | 확인된 사실 | GitHub 저장소 설명 |
| pixelcore 공개일 12월 4일 | 커뮤니티 보고 | 저장소 첫 화면에서는 확인 못함 |
| Lyria 3.5 곡당 0.08달러 | 확인된 사실 | 공식 요금표 |
| 11곡 0.88달러 | 필자 계산 | 재생성 없다는 가정 |
| auto mode 미탐 17% | 벤더 발표 | Anthropic 자체 측정 |
| 심사 지연과 제출 84% 증가 | 매체 보도 | The Information 인용 보도 |
| 첫 업로드는 API 불가 | 제3자 자료 | 공식 확인 못함 |
| 계정이 이미 준비돼 있었음 | 필자 해석 | 계정 정보 미공개 |

## 8. 참고 자료

### 원 자료와 스토어
- Threads 게시물: https://www.threads.com/share/BAglUmlAjE (직접 조회는 사이트 정책상 불가하여 전달받은 본문 기준)
- Google Play 「여섯 개의 잔광」: https://play.google.com/store/apps/details?id=kr.carev.sixafterglows (업데이트 2026-12-08)

### 공식 문서와 저장소
- Claude Code, Keep Claude working toward a goal: https://code.claude.com/docs/en/goal
- Claude Code, Choose a permission mode: https://code.claude.com/docs/en/permission-modes
- Claude Code, Best practices: https://code.claude.com/docs/en/best-practices
- Antigravity CLI, Headless mode: https://antigravity.google/docs/cli/headless/ (조회 2026-12-08)
- Antigravity FAQ: https://antigravity.google/docs/faq/
- pixelcore 저장소: https://github.com/xikhar/pixelcore (조회 2026-12-08)
- Gemini Developer API pricing: https://aistudio.google.com/docs/pricing
- Lyria 3.5 모델 문서: https://ai.google.dev/gemini-api/docs/models/lyria-3.5
- Lyria 3.5 Model Card (2026-07-29): https://deepmind.google/models/model-cards/lyria-3-5/
- Gemini API Additional Terms of Service: https://ai.google.dev/gemini-api/terms
- Google Play, App testing requirements for new personal developer accounts: https://support.google.com/googleplay/android-developer/answer/14151465
- Google Play, Publish your app: https://support.google.com/googleplay/android-developer/answer/9859751
- Google Play, Get started with Play Console: https://support.google.com/googleplay/android-developer/answer/6112435
- Apple, App Review: https://developer.apple.com/distribute/app-review/

### 벤더 블로그
- Anthropic, How we built Claude Code auto mode (2026-03-25): https://www.anthropic.com/engineering/claude-code-auto-mode
- Anthropic, Auto mode is now the default in Claude Code: https://claude.com/resources/articles/auto-mode-default-in-claude-code
- Anthropic, Harness design for long-running application development: https://www.anthropic.com/research/harness-design-long-running-apps
- Anthropic, How we contain Claude across products: https://www.anthropic.com/research/how-we-contain-claude

### 정부 안내서
- 한국저작권위원회, AI-저작권 안내서 4종 모음 (2026-04-30 등록): https://www.copyright.or.kr/notify/notice/view.do?brdctsno=55402
- 생성형 인공지능 활용 저작물의 저작권 등록 안내서 (2025-06, 사본): https://minwho.kr/data/bbsData/17634242751.pdf

### 매체, 제3자 자료, 커뮤니티
- The Next Web, Google brings its Lyria 3.5 music model to every Gemini user (2026-09): https://thenextweb.com/news/google-lyria-3-5-gemini-app-api-music-generation-gema-suno-munich-ruling-deezer-uploads
- The Next Web, Vibe coding drove an 84% jump in App Store submissions (2026-04): https://thenextweb.com/news/vibe-coding-apple-app-store-surge-crackdown
- explainx.ai, pixelcore Agent Skill (2026-12): https://explainx.ai/blog/pixelcore-agent-skill-pixel-art-games-webgl2-engine-github-trending-december-2026
- appify-ai, Google Play First Upload and API Automation Guide: https://appify-ai.com/guides/google-play-first-upload
- Apple Developer Forums, Waiting for Review Megathread: https://developer.apple.com/forums/thread/852670
- Google AI Developers Forum, Lyria 음원 배포 권리 질의: https://discuss.ai.google.dev/t/clarification-required-commercial-saas-application-using-lyria-api-generated-music-distribution-rights/197753

---

작성 일자: 2026-12-09
