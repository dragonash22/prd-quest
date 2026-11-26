# PRD 퀘스트

묻고 답하는 대화로 **PRD(요구사항 정의서)** 와 **하네스(반복 실행용 작업 지시서)** 를 함께 만드는 Claude 스킬입니다. 답할수록 모눈종이 위 손그림 설계도처럼 진행률과 완성될 화면이 채워집니다.

- 질문 21개를 한 번에 하나씩 묻습니다. "빠르게"라고 하면 12개, "그만"이라고 하면 지금까지의 답으로 문서를 씁니다.
- 결과물: `PRD.md`, `HARNESS.md`
- 모르는 칸은 지어내지 않고 `미정`으로 남깁니다.

## 1. 받기

| 방법 | 이런 분께 | 받는 법 |
|---|---|---|
| 수강생용 게시물 폴더 | GitHub이 처음인 분 | 강사가 공유한 폴더 링크에서 `prd-quest.skill`을 내려받습니다 |
| GitHub | GitHub을 써 본 분 | github.com 검색창에 **`prd-quest dragonash22`** 를 검색해 `dragonash22/prd-quest`를 엽니다. 주소: https://github.com/dragonash22/prd-quest |

GitHub에서 `.skill` 파일만 받으려면 목록에서 `prd-quest.skill`을 누른 뒤 오른쪽 위 **다운로드 버튼(Download raw file)** 을 누릅니다.

## 2. 설치하기

### 방법 A. Claude 앱·웹(claude.ai)에서 쓰기 — 대부분의 수강생

1. `prd-quest.skill` 파일을 내려받습니다.
2. Claude 왼쪽 아래 프로필 → **설정(Settings)** 을 엽니다.
3. **기능(Capabilities)** 에서 **코드 실행 및 파일 생성**이 켜져 있는지 확인합니다. 꺼져 있으면 스킬을 쓸 수 없습니다.
4. 같은 화면의 **스킬(Skills)** 에서 **업로드(Upload skill)** 를 누르고 `prd-quest.skill`을 고릅니다.
   - 업로드 창이 `.skill`을 받지 않으면 파일 이름 끝을 `.zip`으로 바꿔 다시 올립니다.
5. 목록에 `prd-quest`가 보이고 켜져 있으면 끝입니다.

메뉴 이름과 위치는 Claude 업데이트나 요금제에 따라 조금 다를 수 있습니다. 회사·기관 계정은 관리자가 스킬 사용을 막아 두었을 수 있습니다.

### 방법 B. Claude Code에서 쓰기 — 터미널을 쓰는 분

```bash
git clone https://github.com/dragonash22/prd-quest.git
mkdir -p ~/.claude/skills
cp -R prd-quest/prd-quest ~/.claude/skills/
```

- Windows(PowerShell): `Copy-Item -Recurse prd-quest\prd-quest "$env:USERPROFILE\.claude\skills\"`
- 한 프로젝트에서만 쓰려면 그 프로젝트의 `.claude/skills/` 아래에 넣습니다.
- 설치 후 Claude Code를 새로 시작합니다.

## 3. 사용하기

새 대화에서 이렇게 말하면 시작합니다.

> PRD 같이 쓰자. AI 산업동향 대시보드를 만들고 싶어.

옆에 뜨는 설계 보드를 보면서 질문에 답하면 됩니다.

## 주의

- 사내 실명, 고객 개인정보, 계정·토큰은 답에 넣지 마세요.
- `HARNESS.md`는 Agent에게 주는 지시문입니다. 실제로 멈추게 하려면 검사·승인 장치를 따로 만들어야 합니다.
- 설계 보드의 손글씨 글꼴은 인터넷에서 불러옵니다. 막힌 환경에서는 일반 글꼴로 보입니다.

## 라이선스

MIT License · Copyright (c) 2026 Kim Yongjae

자유롭게 쓰고 고치고 다시 배포할 수 있습니다. 다시 배포할 때는 저작권 표시와 [LICENSE](LICENSE) 내용을 함께 남겨 주세요.
