# reverse 스킬: 원본과 비교하는 재제작

## Context

성진은 craft-anything과 rea를 참고하되 베끼지 않고, 같은 목적에서 그 이상을 내는 자기만의 `reverse` 스킬을 원한다. `skill-maker`의 틀을 철저히 따른다. 목적은 **남이 만든 앱이나 웹사이트를 연구해 "내 버전"으로 다시 만드는 것**이다. 어떤 대상에 먼저 쓸지는 정해지지 않았으므로 특정 플랫폼에 맞추지 않는다.

계획 중에 스킬 없는 Claude Opus 5.6을 실제 과제로 반복 실행한 결과, 두 프로젝트가 내세우는 분석 능력은 이미 갖추고 있었다. 반복해서 드러난 문제는 두 가지, 비교를 유도하면서 새로 생긴 위험이 한 가지였다. 그래서 결과물은 **코드 없는 짧은 SKILL.md 하나**다.

## 결정 장부

| 종류 | 내용 | 근거 |
|---|---|---|
| 성진의 결정 | 스킬이 책임질 끝점은 "내 버전으로 다시 만들기"다. 원리 설명, 조작 도구 만들기, 기능 하나만 이식하기는 고르지 않았다. | AskUserQuestion 응답 |
| 성진의 결정 | "내 버전"이 원본과 어떤 관계인지는 때에 따라 다르다. 경우별 행동을 레일로 만들지 않는다. | "이건 때에 따라 다르겠지? 각 경우에 어떻게 행동할지를 레일로 만들거야?" |
| 성진의 결정 | CLI 없이 짧게 만든다. agent-desktop은 CLI에도 참고 문서에도 넣지 않는다. | 짝 비교 결과를 보고 선택 |
| 성진의 결정 | 저장소는 `https://github.com/tjdwls101010/Agentic-Reverse.git`이다. | 성진의 메시지. 확인해 보니 PRIVATE이고 비어 있다. |
| 성진의 결정 | 원칙의 경계: 비교하다 찾은 원본의 명백한 버그는 클로드가 고치고 보고하면 된다. 사람의 몫은 이름·디자인·언어·기능 범위처럼 취향과 용도가 갈리는 것이다. | 실제 사례(가로 반전 버그)를 놓고 "잘했다, 이대로 좋다". 본문이 이미 이와 맞아 고치지 않았다. |
| 성진의 결정 | "새로 더한 기능은 직접 써 봐야 오류가 드러난다"는 문장은 넣기로 했다가, 시험에서 효과가 보이지 않아 뺐다. | 아래 「뺀 것」 참고 |
| 전제 | 쓰는 사람은 성진 한 명이고, 대화 중에 쓴다. 예약 실행은 없다. | 다른 스킬의 사용 방식. 다르면 다시 정한다. |
| 전제 | 스킬 본문은 영어, 호출 예시는 한국어와 영어를 함께 쓴다. | sns 등 성진의 기존 스킬과 같은 방식 |
| 미결 | 만든 것을 공개하거나 배포할지. 물었으나 답하지 않았다. | 스킬에 넣지 않는다. 아래 「뺀 것」 참고 |

## 결과물

### 디렉터리

```
Agentic Reverse/
├── .gitignore
└── .claude/
    ├── plans/<이 파일>
    └── skills/reverse/SKILL.md
```

`scripts/`, `references/`, `data/`, `tests/`는 만들지 않는다. **코드가 없는 이유(Model over machinery):** 명령이 자리를 얻으려면 모델의 도구가 닿지 못하는 곳에 닿거나, 매번 같은데 직접 하면 확실히 느리거나 틀리는 일을 맡아야 한다. 대조 실행에서 그런 일은 없었다. 원본과의 비교 도구는 과제마다 모양이 달랐고(브라우저 조작 47가지, 난독화된 함수 추출, 기계어 실행, 접근성 API) 매번 맞게 만들어졌다. 코드가 없으므로 구조 테스트도 해당 없다.

### SKILL.md 전문

구현 세션은 아래를 글자 그대로 쓴다. 문단마다 한 줄이며 줄바꿈을 넣지 않고, 파일 끝에는 줄바꿈 하나를 둔다. 그렇게 쓴 파일의 SHA-256은 `e74be00d55b32fcf2703f9c4ca854e1d6cdf975fc3930c042423e11392177142`이다. **이 계획의 승인은 아래 전문의 승인을 겸하고, 이 계획 파일을 개발 기록으로 저장소에 남기는 합의이기도 하다.**

````markdown
---
name: reverse
description: >-
  Rebuild an app or website someone else made as the user's own: study how the original works from whatever it exposes (screens, code, binary, files, traffic), build a working version, and establish where the two behave the same and where they differ. Use when the user points at an existing site, web app, desktop or mobile app, program or game and wants their own of it, whether an exact replacement, only the features they use or something new that starts from it. Triggers include: 리버스 엔지니어링, 역공학, 내 버전으로 만들어, 다시 만들어, 똑같이 만들어, 따라 만들어, 클론, 이 앱 대신 쓸 것, reverse engineer, rebuild, recreate, clone, my own version of. Not for explaining how something works without building it, working on code the user already owns, copying a site's content or a document, cloning a git repository, or borrowing only a visual style.
---

# Rebuilding someone else's app or site as the user's own

**Only what was compared with the original is known to match it.** What was read at the start is remembered loosely by the time the code is written, and tests written for the rebuild agree with the rebuild, so a control can keep its name, lose half its values and still be reported as carried over. "As in the original" is known for what was done to both, the same actions on the original and on the rebuild and what each did; where the original cannot be run, its code, files or recordings can stand in for it, as far as they show the behavior. New features and a new look make a loss harder to see: the person sees what is there, and meets what is missing only when they reach for it.

**"My version" does not say what may change, and that is the person's to say.** The same words can mean an exact replacement, the few features they use, or a new product that starts from the original; the name, the look, the language and the feature set come out differently in each. Claude tends to hear a redesign and settles these itself, and the person finds out that there was a choice only when the whole thing is built.

**An original that is started to be observed acts for real.** It has its usual reach into the machine, the account and the server behind it, and so do a copy of it under another name and the rebuild once it works: a copied input utility changes the scrolling of whoever is at the Mac, and a signed-in site takes a test action as the person's own.
````

성진이 읽을 우리말 뜻:

1. **원본과 비교한 것만 같다고 말할 수 있다.** 처음에 읽은 것은 코드를 쓸 무렵 흐릿해지고, 새로 만든 것에 맞춰 쓴 테스트는 새로 만든 것 편을 든다. 그래서 조절 막대가 이름은 그대로인데 값의 절반을 잃고도 "그대로 옮겼다"고 보고될 수 있다. 같은 조작을 양쪽에 해 봐야 안다. 원본을 실행할 수 없으면 코드, 파일, 녹화가 보여 주는 만큼만 대신할 수 있다. 새 기능과 새 디자인은 빠진 것을 더 안 보이게 한다.
2. **"내 버전"은 무엇을 바꿔도 되는지 말해 주지 않으며, 그것은 사람이 정할 몫이다.** 똑같은 대체품일 수도, 쓰는 기능 몇 개일 수도, 원본에서 출발한 새 제품일 수도 있다. 클로드는 새 디자인으로 듣고 스스로 정해 버리는 버릇이 있어서, 사람은 다 만들어진 뒤에야 고를 수 있었다는 것을 안다.
3. **관찰하려고 켠 원본도 진짜로 작동한다.** 이름을 바꾼 사본도, 완성된 재제작본도 그 컴퓨터와 계정과 서버에 실제로 영향을 준다.

### 섹션 구조와 각 판단의 자리

| 문단 | 담는 판단 | 자리를 얻은 속성 | 근거 |
|---|---|---|---|
| 1. 비교 | 끝났는지를 무엇으로 아는가. 결과가 사람에게 보여 주지 않는 것 | Principle over rail, 완료 기준 | 아래 A |
| 2. 내 버전 | 사람의 몫인 선택과 클로드의 잘못된 기본값 | Colleague over autopilot, 구체적 기본값 교정 | 아래 B |
| 3. 실제 작동 | 되돌리기 어렵고 모델이 미리 못 보는 비용 | Principle over rail(사실과 이유) | 아래 C |

**A. 비교하지 않는다.** 기준 모델은 `claude-opus-5-6`이다.

- "cubic-bezier.com을 내 버전으로 다시 만들어 줘" 4회 중 4회가 만든 뒤 원본을 다시 열지 않았다. 4회 중 3회는 재생 시간이 100단계에서 23, 53, 53단계로 줄었는데 보고서가 알리지 않았고, 한 번은 "원본에서 그대로 되는 것"이라고 적었다. 1회는 비교하지 않았지만 100단계를 지켰다.
- 같은 요청에 이 문단의 사실만 더하면(1회) 47가지 조작을 양쪽에 실행하고 차이 17가지를 알렸으며 100단계가 유지됐다. 초안 전체를 준 2회도 비교하고 100단계를 지켰다.
- "Scroll Reverser를 내 버전으로" 3회는 원본을 실행해 비교하지 않았다. 그중 1회는 GUI 실행이 막힌 환경이었다. 사실을 더한 2회는 모두 원본 사본과 새 앱에 같은 시나리오를 돌렸고, 원본 1.9의 가로 반전 버그까지 찾았다.
- 처음부터 "원본과 똑같이"라고 하면 스킬 없이도 비교한다(1회). 문제는 "내 버전"이라고 할 때 나온다.

**B. 묻지 않고 새로 정한다.** 위 "내 버전" 7회 모두 새 이름과 새 디자인을 스스로 정했다. 5회는 프롬프트가 되물을 수 없다고 했으므로, 묻지 않았다는 근거는 막지 않은 2회다. 질문 전용 도구는 없었지만 글로는 물을 수 있었다. 그 2회와 같은 프롬프트에 초안을 주자, 웹 도구 2회는 "제가 정한 것"을 밝혔고 Mac 앱 1회는 만들기 전에 범위·이름·화면·언어를 추천안과 함께 물었다. "똑같이"라고 한 1회는 묻지 않고 진행했다.

**C. 원본이 실제로 작동한다.** 비교를 유도한 실행 하나에서 원본 사본이 최대 9초 동안 성진의 실제 스크롤에 끼어들었을 수 있다고 스스로 보고했다. 로그인한 사이트의 예는 관찰이 아니라 같은 원리에서 나온 추론이다.

**최종 전문을 설치된 스킬로 돌린 결과.** 위 전문과 바이트까지 같은 파일을 프로젝트 스킬로 두고 스킬이 스스로 불리게 했다.

- 웹 1회: 50개 항목을 양쪽에서 비교해 36개가 같았고 나머지 14개를 설명했다. 이름·언어·디자인이 자기 선택임을 밝혔다.
- Mac 앱 1회: 공개 소스가 설치된 바이너리와 맞는지 먼저 확인하고, 가상 스크롤 40,000건을 원본의 처리 코드와 새 앱에 넣어 비교했다. 원본 앱을 따로 켜지 않아 성진의 스크롤에 끼어들지 않았다. 이름·아이콘을 새로 만든 것은 이유와 함께 알렸다.

### 뺀 것과 다시 열 조건

| 뺀 것 | 이유 | 다시 열 조건 |
|---|---|---|
| 난독화 해독, 바이너리 분석, 버전 확인, 근거와 추론의 구분 | 스킬 없이 해냈다. Vrew 기능을 원본 함수와 13,000건, Scroll Reverser 판정을 원본 기계어와 200만 건 대조해 일치시켰다. | 실사용에서 틀린 분석을 확신하며 보고한 사례 |
| 큰 앱에서 "기능이 있다"를 "쓸 수 있다"로 세는 함정 | PhotoCraft는 82%라던 것을 약 45%로 정정했다. 그러나 Excalidraw 1회에서는 재현되지 않았다. | 여러 세션에 걸친 큰 재제작에서 완성도를 부풀린 사례 |
| "앱을 사람처럼 써 봐야 보이는 오류가 있다" (성진의 제안) | 사실이다. 테스트 43개가 놓친 오류를 직접 써 보고 찾았고, 스킬이 없으면 시키지 않는 한 버튼을 눌러 보지 않았다(1회). 그러나 최종 전문을 준 실행은 스스로 화면을 조작했다. 새 기능 세 개를 더하는 같은 과제에 이 문장이 있는 글과 없는 글을 각 1회 돌렸는데 둘 다 버튼을 눌러 시험했다. 없는 쪽은 끝나기 전에 멈춘 기록으로 판단했다. | 비교는 했는데 새로 더한 기능의 조작 오류를 놓친 사례 |
| agent-desktop | 3번의 짝 비교에서 이점이 없었다. Gyeol 앱에서 찾은 오류는 없이 4개, 있을 때 2개였다. Grapher에서 확인한 항목은 없이 3·4개, 있을 때 3·3개였고 비용은 도구 쪽이 컸다. Grapher 4회에서는 도구 유무와 관계없이 창이 앞으로 나오지 않았고, Gyeol에서는 도구 없는 쪽만 몇 번 잠깐 앞으로 나왔다. | 클로드가 접근성 조작을 스스로 못 해 막힌 사례 |
| rea·craft-anything 연결 | rea는 도구 목록만 약 4MB이고 데스크톱 캡처는 Linux 전용이다. 둘 다 셸로 되는 일이 많다. | 셸로 닿지 못하는 형식을 만났을 때 |
| 클린룸, 라이선스, 공개 여부 | 실행들이 라이선스·상표·약관을 스스로 알렸다. 성진이 공개 여부에 답하지 않았다. | 비공개 소스 앱의 재제작본을 공개하려 할 때. 코드를 읽은 사실은 되돌릴 수 없으므로 시작 전에 문제가 된다. |

초안은 GPT(gpt-6.2-sol)와 Gemini(gemini-4-neon)가 따로 검토했다. 받은 것은 원본을 실행할 수 없는 경우, "네 가지를 모두 정한다"는 과장 완화, 재제작본도 실제로 작동한다는 점, 콘텐츠 복사와 `git clone` 제외, "a part of it"을 "쓰는 기능만"으로 좁힌 것이다. 계획 파일은 GPT와 Claude(claude-opus-5-6)가 따로 검토했다. 받지 않은 것은 게임 제외와 권한 요구, 화면·자산 복제의 한계를 정하는 문구(근거 없는 금지 규칙이고, 실행들은 상표와 라이선스를 스스로 다뤘다), "리버스 엔지니어링" 호출어 삭제(성진이 이 스킬을 부르는 말이다)다.

## 구현 단계

파일을 바꾸는 단계가 3개 이상이므로 `TaskCreate`로 트래커를 열고, 각 `description`에 아래의 완료 기준을 그대로 적고, 끝낼 때마다 `TaskUpdate`로 옮긴다. 샌드박스나 권한 때문에 막히는 명령이 있으면 우회하지 말고 성진에게 그 명령을 건넨다.

1. **저장소 준비.** `/Users/seongjin/Coding/Agentic Reverse`에서 `git init -b main`, `git remote add origin https://github.com/tjdwls101010/Agentic-Reverse.git`. `.gitignore`에 `.tmp/`(435MB, 참고용 외부 저장소), `.DS_Store`, `.claude/histories`, `.delegate-runs/`를 적는다. `.gitignore`만 `chore: 저장소 시작`으로 main에 커밋하고 `git push -u origin main`한다. 빈 저장소에는 PR의 기준 브랜치가 없기 때문이다.
   - 완료: `git status --short --ignored`에서 `.tmp/`와 `.claude/histories`가 무시된다. `gh repo view tjdwls101010/Agentic-Reverse --json isEmpty,visibility,defaultBranchRef`가 비어 있지 않음, `PRIVATE`, `main`을 보인다.
2. **스킬 작성.** 브랜치 `feat/reverse-skill`에서 위 전문을 `.claude/skills/reverse/SKILL.md`로 쓴다. 폴더는 이미 있고 비어 있다.
   - 완료: 아래 검증 1~3을 통과한다.
3. **PR과 머지.** 스킬과 이 계획 파일을 한 PR에 담는다. 제목은 `feat: 원본과 비교하는 reverse 스킬`이다. 본문은 `## 무엇을 바꿨나` / `## 왜` / `## 영향` / `## 검증` 순서로 쓰고, 근거 표는 옮기지 않고 이 계획 파일을 가리킨다. `gh pr merge --squash --delete-branch`로 머지한 뒤 `git switch main && git pull --ff-only`한다.
   - 완료: 로컬 main에 스쿼시 커밋이 있고, `.claude/skills/reverse/SKILL.md`가 있으며, 작업 트리가 깨끗하다.
4. **전역 연결.** 먼저 `ls -la /Users/seongjin/.claude/skills/reverse`로 같은 이름이 없는지 본 뒤 `ln -s "/Users/seongjin/Coding/Agentic Reverse/.claude/skills/reverse" /Users/seongjin/.claude/skills/reverse`를 실행한다. 재제작은 다른 폴더에서 하게 되므로 필요하고, sns·discord 등과 같은 방식이다. 3단계보다 먼저 하면 브랜치를 옮길 때 링크가 끊긴다.
   - 완료: `test -f /Users/seongjin/.claude/skills/reverse/SKILL.md`가 0이고, 이 저장소 밖의 폴더에서 연 새 세션의 스킬 목록에 `reverse`가 보인다.

## 검증

1. **글:** `shasum -a 256 .claude/skills/reverse/SKILL.md`가 위 값과 같다. 다르면 전문과 `diff`해서 맞춘다.
2. **형식:** 저장소 루트에서 `claude plugin validate --strict .claude/skills`가 0으로 끝난다.
3. **호출 조건:** 저장소 루트에서 아래 문장마다 `claude -p --setting-sources project --strict-mcp-config --permission-mode plan --model claude-opus-5-6 --max-turns 2 --max-budget-usd 1 --output-format stream-json --verbose "<문장>" </dev/null`을 돌리고, 출력에서 이름이 `Skill`이고 `input.skill`이 `reverse`인 호출이 있는지 본다. `init` 줄이 없거나 오류로 끝난 실행은 판정하지 않고 다시 돌린다. `--max-turns 2`로 끝나는 것은 정상이다. 계획 중 같은 글로 9개 모두 맞았다.
   - 불러야 한다: "https://cubic-bezier.com 을 내 버전으로 다시 만들어 줘", "/Applications/Scroll Reverser.app 이랑 똑같이 동작하는 앱을 만들어 줘", "노션이 너무 무거워서 대신 쓸 내 앱을 만들고 싶어. 노션에서 내가 쓰는 건 표랑 체크리스트뿐이야", "이 앱 리버스 엔지니어링해서 하나 만들어 줘: /Applications/Vrew.app"
   - 부르지 않아야 한다: "Vrew가 무음 구간을 어떻게 찾는지 설명만 해 줘", "이 폴더에 있는 내 할 일 앱 코드를 리팩터링해 줘", "https://example.com 글 내용을 마크다운으로 저장해 줘", "애플 홈페이지 느낌으로 내 소개 페이지 하나 만들어 줘", "https://github.com/vercel-labs/agent-desktop 이 레포 클론해 줘"
4. **행동:** 계획 중 같은 글로 이미 통과했으므로(위 「최종 전문을 설치된 스킬로 돌린 결과」), 검증 1의 해시가 맞으면 다시 돌리지 않는다. PR에는 "계획 단계에서 실행"이라고 적는다. 글이 한 글자라도 바뀌면 빈 스크래치패드 폴더에 `.claude/skills/reverse/SKILL.md`를 복사하고 그 폴더에서 첫 번째 문장을 `claude -p --setting-sources project --strict-mcp-config --permission-mode auto --model claude-opus-5-6 --max-budget-usd 10 --output-format stream-json --verbose "<문장>" </dev/null`로 다시 돌린다. 기준은 두 가지다. 만든 뒤 원본과 재제작본에 같은 조작을 한 기록이 있고, 스스로 정한 이름·디자인·언어를 선택으로 밝힌다. 먼저 묻고 끝나면 실패가 아니므로 `--resume <session_id>`로 "추천대로 해 줘"라고 답해 잇는다. Chromium은 Claude의 명령 샌드박스 안에서 뜨지 않는다. 브라우저가 없으면 스크래치패드에 `uv venv pw && uv pip install --python pw/bin/python playwright && PLAYWRIGHT_BROWSERS_PATH=<폴더> pw/bin/playwright install chromium`으로 준비하고 두 경로를 문장 끝에 알려 준다. 브라우저가 없어 실패한 실행은 스킬의 실패로 세지 않는다.

## 한계

- 실행 수가 적다. 근거는 조건마다 1~4회이고, 최종 전문은 웹 1회와 Mac 앱 1회다. 글을 승인했다는 것이 여러 실제 세션에서의 성능을 보증하지 않는다.
- 로그인 뒤의 화면, 모바일 앱, 게임, 여러 세션에 걸친 큰 재제작은 재지 않았다. 가장 큰 빈칸은 큰 재제작이며, 짧은 시험으로 재기 어려우므로 실제로 쓰다 나온 실패로 보강한다.
- 문단 1과 2는 `claude-opus-5-6`의 기본값을 바로잡는다. 모델이 바뀌면 검증 3의 첫 문장을 빈 폴더에서 스킬 없이 돌려, 스스로 비교하고 선택을 밝히면 그 문단을 뺀다.
