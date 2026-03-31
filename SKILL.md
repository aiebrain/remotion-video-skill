---
name: remotion-video
description: 주제를 입력하면 Remotion으로 유튜브 영상을 자동 제작합니다. 영상 기획, 나레이션, 음성(TTS), 자막, 미리보기까지 원스톱 파이프라인.
argument-hint: <영상-주제>
allowed-tools: Read, Bash, Write, Glob, Grep, Agent, AskUserQuestion
---

# Remotion 영상 자동 제작 스킬

사용자가 `$ARGUMENTS`로 전달한 주제를 바탕으로 Remotion 영상을 자동 제작합니다.

## 프로젝트 경로

```
C:/Users/LEEMANSEONG/Desktop/vibecoding/20260331_리모션 영상 제작/my-video/
```

---

## Phase 1: 주제 분석 & 씬 기획

`$ARGUMENTS`에서 영상 주제를 추출하고, 7개 씬 구성안을 자동 생성합니다.

### 씬 구성 규칙

| 순서 | 타입 | 역할 |
|------|------|------|
| Scene 1 | `hero` | 인트로/타이틀 |
| Scene 2~6 | 본문 | 주제에 따라 `list`, `flow`, `code`, `chat`, `stat`, `grid` 중 선택 |
| Scene 7 | `grid` | CTA/마무리 (구독, 좋아요, 알림 유도) |

- 본문 5개 씬은 **다양한 타입을 혼합**하여 시각적 변화를 줍니다.
- 같은 타입을 연속으로 배치하지 않습니다.
- 주제의 성격에 맞는 타입을 선택합니다:
  - 문제점/장점 나열 → `list`
  - 프로세스/단계 설명 → `flow`
  - 코드/기술 데모 → `code`
  - 대화/문답 시연 → `chat`
  - 수치/성과 강조 → `stat`
  - 기능/항목 요약 → `grid`

### 나레이션 작성 가이드

- **톤**: 자연스러운 한국어 유튜브 대본 (친근하고 설명적인 톤)
- **분량**: 씬당 2~4문장 (15~25초 분량)
- **전체**: 7개 씬 = 약 2~3분 영상
- **스타일**:
  - 첫 씬: "안녕하세요, 이브레인입니다." 로 시작
  - 마지막 씬: "구독과 좋아요, 알림 설정 부탁드립니다. 감사합니다." 로 마무리
  - 중간 씬: 자연스러운 연결어 사용 ("자, 그러면", "다음으로", "실제로", "결과를 보시면" 등)

---

## Phase 2: video-config.json 생성

### 파일 경로
```
my-video/src/data/video-config.json
```

### JSON 구조
```json
{
  "title": "영상 제목",
  "fps": 30,
  "width": 1920,
  "height": 1080,
  "scenes": [
    {
      "type": "씬타입",
      "durationInSeconds": 60,
      "props": {
        "title": "씬 제목",
        "narration": "나레이션 텍스트",
        ...타입별 추가 props
      }
    }
  ]
}
```

> **중요**: `durationInSeconds`는 모든 씬에서 `60`으로 설정합니다. 실제 재생 시간은 오디오 길이에 맞춰 자동 조정됩니다.

### 씬 타입별 Props 스키마

#### `hero` — 인트로/타이틀
```json
{
  "title": "메인 타이틀\n줄바꿈 가능",
  "subtitle": "이브레인 | 부제목",
  "narration": "나레이션 텍스트"
}
```

#### `list` — 목록 나열
```json
{
  "title": "섹션 제목",
  "items": ["항목 1", "항목 2", "항목 3", "항목 4"],
  "narration": "나레이션 텍스트"
}
```
- `items`: 3~5개 권장

#### `flow` — 흐름도/프로세스
```json
{
  "title": "섹션 제목",
  "steps": [
    { "icon": "📦", "label": "단계 1\n설명" },
    { "icon": "🤖", "label": "단계 2\n설명" },
    { "icon": "🏪", "label": "단계 3\n설명" },
    { "icon": "📊", "label": "단계 4\n설명" }
  ],
  "narration": "나레이션 텍스트"
}
```
- `steps`: 3~5개 권장, `label`에 `\n`으로 줄바꿈 가능

#### `code` — 코드 표시
```json
{
  "title": "섹션 제목",
  "code": "실제 코드 문자열",
  "language": "python",
  "narration": "나레이션 텍스트"
}
```
- `language`: 선택사항 (python, javascript, typescript, etc.)
- `code`: 15줄 이내 권장

#### `chat` — 대화 시연
```json
{
  "title": "섹션 제목",
  "messages": [
    { "role": "user", "text": "사용자 메시지" },
    { "role": "ai", "text": "AI 응답 메시지" },
    { "role": "user", "text": "사용자 후속 질문" },
    { "role": "ai", "text": "AI 후속 응답" }
  ],
  "narration": "나레이션 텍스트"
}
```
- `messages`: 2~4개 교대로 (user → ai → user → ai)

#### `stat` — 통계/수치 강조
```json
{
  "title": "섹션 제목",
  "stats": [
    { "label": "레이블", "value": "3.2x" },
    { "label": "레이블", "value": "85%" },
    { "label": "레이블", "value": "94%" }
  ],
  "narration": "나레이션 텍스트"
}
```
- `stats`: 3개 권장
- `value` 형식: 퍼센트(`85%`), 배수(`3.2x`), 숫자(`1,000`)
- `suffix`: 선택사항 (단위 표시)

#### `grid` — 그리드 카드
```json
{
  "title": "섹션 제목",
  "items": [
    { "icon": "🎯", "label": "카드 제목", "description": "카드 설명" },
    { "icon": "📚", "label": "카드 제목", "description": "카드 설명" },
    { "icon": "🔧", "label": "카드 제목", "description": "카드 설명" },
    { "icon": "💬", "label": "카드 제목", "description": "카드 설명" }
  ],
  "narration": "나레이션 텍스트"
}
```
- `items`: 4~6개 권장
- `description`: 선택사항

---

## Phase 3: 음성 + 자막 생성

video-config.json 작성이 완료되면 다음 명령을 실행합니다:

```bash
cd "C:/Users/LEEMANSEONG/Desktop/vibecoding/20260331_리모션 영상 제작/my-video" && python scripts/generate-audio.py
```

### 생성 결과물
- `public/audio/scene_0.mp3` ~ `scene_6.mp3` — 각 씬 음성 파일
- `public/subtitles/scene_0.srt` ~ `scene_6.srt` — 자막 파일
- `src/data/subtitle-data.json` — 워드 타이밍 데이터

### 에러 처리
- `edge-tts` 미설치 시: `pip install edge-tts` 실행
- Python 경로 문제 시: `python3` 또는 `py` 시도

---

## Phase 4: 미리보기 실행

음성 생성이 완료되면 Remotion Studio를 실행합니다:

```bash
cd "C:/Users/LEEMANSEONG/Desktop/vibecoding/20260331_리모션 영상 제작/my-video" && npx remotion studio src/index.ts
```

사용자에게 안내:
- **미리보기**: http://localhost:3000 에서 영상 확인 가능
- **최종 렌더링**: `npm run build`로 `out/video.mp4` 출력

---

## 실행 흐름 요약

```
1. 주제 분석 → 7개 씬 기획안 작성
2. 사용자에게 기획안 보여주고 확인 받기
3. video-config.json 작성 → src/data/video-config.json
4. python scripts/generate-audio.py 실행 (음성 + 자막)
5. npx remotion studio 실행 → localhost:3000 안내
```

> **중요**: Phase 2에서 video-config.json을 작성한 후, Phase 3 진행 전에 사용자에게 기획안을 보여주고 확인을 받습니다. 수정 요청이 있으면 반영 후 진행합니다.

---

## 예시: video-config.json

```json
{
  "title": "AI 이커머스 자동화로 매출 3배 올린 비결",
  "fps": 30,
  "width": 1920,
  "height": 1080,
  "scenes": [
    {
      "type": "hero",
      "durationInSeconds": 60,
      "props": {
        "title": "AI 이커머스 자동화로\n매출 3배 올린 비결",
        "subtitle": "이브레인 | AI 비즈니스 자동화 전문",
        "narration": "안녕하세요, 이브레인입니다. 오늘은 AI를 활용해서 이커머스 매출을 3배 이상 올린 실제 사례를 공유해 드리겠습니다."
      }
    },
    {
      "type": "list",
      "durationInSeconds": 60,
      "props": {
        "title": "이커머스의 3대 고질병",
        "items": [
          "상품 등록에 하루 8시간 소모",
          "고객 문의 응답 평균 4시간 지연",
          "재고 관리 실수로 월 매출 15% 손실",
          "마케팅 콘텐츠 제작 비용 월 500만원"
        ],
        "narration": "먼저 이커머스 셀러들이 공통적으로 겪는 문제를 살펴볼까요."
      }
    },
    {
      "type": "flow",
      "durationInSeconds": 60,
      "props": {
        "title": "AI 자동화 파이프라인",
        "steps": [
          { "icon": "📦", "label": "상품 데이터\n수집" },
          { "icon": "🤖", "label": "AI 상품설명\n자동 생성" },
          { "icon": "🏪", "label": "마켓플레이스\n자동 등록" },
          { "icon": "📊", "label": "성과 분석\n최적화" }
        ],
        "narration": "해결책은 AI 자동화 파이프라인입니다."
      }
    },
    {
      "type": "code",
      "durationInSeconds": 60,
      "props": {
        "title": "상품 설명 자동 생성 코드",
        "code": "from anthropic import Anthropic\n\nclient = Anthropic()\nresponse = client.messages.create(\n    model=\"claude-sonnet-4-20250514\",\n    messages=[{\"role\": \"user\", \"content\": prompt}]\n)",
        "language": "python",
        "narration": "핵심 코드를 보여드리겠습니다. Claude API를 활용하면 됩니다."
      }
    },
    {
      "type": "chat",
      "durationInSeconds": 60,
      "props": {
        "title": "AI 고객 응대 자동화",
        "messages": [
          { "role": "user", "text": "이 제품 언제 배송되나요?" },
          { "role": "ai", "text": "주문하신 상품은 오늘 출고 예정이며, 내일 오후 도착 예정입니다!" }
        ],
        "narration": "AI 고객 응대 시스템은 고객 문의에 즉시 응답합니다."
      }
    },
    {
      "type": "stat",
      "durationInSeconds": 60,
      "props": {
        "title": "AI 도입 3개월 후 성과",
        "stats": [
          { "label": "매출 증가", "value": "3.2x" },
          { "label": "업무 시간 절감", "value": "85%" },
          { "label": "고객 만족도", "value": "94%" }
        ],
        "narration": "AI 자동화를 도입한 지 3개월 만에 놀라운 성과를 달성했습니다."
      }
    },
    {
      "type": "grid",
      "durationInSeconds": 60,
      "props": {
        "title": "지금 바로 시작하세요",
        "items": [
          { "icon": "🎯", "label": "무료 컨설팅", "description": "AI 도입 전략 상담" },
          { "icon": "📚", "label": "실전 가이드", "description": "단계별 구축 매뉴얼" },
          { "icon": "🔧", "label": "템플릿 제공", "description": "바로 쓸 수 있는 코드" },
          { "icon": "💬", "label": "커뮤니티", "description": "1:1 질의응답 지원" }
        ],
        "narration": "지금 바로 시작해 보세요. 구독과 좋아요, 알림 설정 부탁드립니다. 감사합니다."
      }
    }
  ]
}
```
