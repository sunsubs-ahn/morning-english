# 아침 전화영어 노트 (웹앱 · PWA)

매일 아침 전화영어에서 배운 **교정 패턴**과 **복습 핵심 문장**을 날짜별로 모아 둔 GitHub Pages용 노트입니다.
개인적인 근황·일정·장소 등은 담지 않고, 순수한 영어 학습 데이터(잘한 표현 · 교정 패턴 · 복습 문장)만 들어 있습니다.

## 구성

| 경로 | 설명 |
| --- | --- |
| `index.html` | 앱 본체(HTML/CSS/JS 한 파일) |
| `data/notes.json` | 날짜별 노트 데이터 — **새 날짜 객체를 맨 위에 추가해서 push**하면 자동 반영 |
| `manifest.webmanifest` | PWA 매니페스트(앱 이름·아이콘·테마 색) |
| `icon-192.png` · `icon-512.png` · `apple-touch-icon.png` | 홈 화면 아이콘 |
| `.nojekyll` | GitHub Pages Jekyll 처리 건너뛰기 |

> 서비스워커(`sw.js`)는 **등록하지 않습니다** — 매일 새 노트가 바로 보이도록 `data/notes.json`을 `cache: 'no-store'`와 `?t=` 타임스탬프로 불러옵니다.

## 기능

- **오늘의 복습 문장** — 가장 최근 날짜의 핵심 문장 2개를 상단 하이라이트 카드에 표시
- **전체 날짜 아코디언** — 최신 날짜가 맨 위, 날짜별 `잘한 표현` · `교정 패턴(wrong → right + 팁)` · `복습 핵심 문장`
- **원어민 발음 듣기(🔊)** — `window.speechSynthesis`(en-US), 속도 **0.8x(느리게) / 1.0x(보통)** 전환
- **암기 모드(🙈 영어 가리기)** — 한국어 뜻만 보고 영어로 말해 본 뒤, 가려진 영어를 탭해서 확인
- **복습 체크** — 날짜별 '이 날 복습 완료' 체크 + 진행률(완료 일수 / 전체 일수), `localStorage`에 저장
- **검색** — `관사`, `in advance`, `전치사` 같은 표현·문법 키워드로 과거 노트를 바로 찾기(일치 부분 강조, 일치 카드 자동 펼침)

## 데이터 형식 (`data/notes.json`)

```json
{
  "title": "아침 전화영어 노트",
  "updatedAt": "2026-12-19",
  "notes": [
    {
      "date": "2026-12-19",
      "good": ["잘한 표현"],
      "patterns": [
        { "wrong": "바꾸기 전 문장", "right": "교정 문장", "tip": "문법 팁" }
      ],
      "reviewSentences": [
        { "en": "English sentence.", "ko": "한국어 뜻." }
      ]
    }
  ]
}
```

### 새 노트 추가 방법

1. `data/notes.json`의 `notes` 배열 **맨 앞(최신 순)**에 새 날짜 객체를 추가합니다.
2. `updatedAt`을 새 날짜로 바꿉니다.
3. 커밋 후 `main` 브랜치에 push하면 사이트에 바로 반영됩니다(서비스워커 캐시 없음).

## 저장값 (`localStorage`)

| 키 | 내용 |
| --- | --- |
| `men_reviewed_v1` | 복습 완료한 날짜 목록(JSON 배열) |
| `men_speed_v1` | 발음 속도(`0.8` / `1`) |
| `men_hide_v1` | 영어 가리기 모드(`1` / `0`) |

## 배포

GitHub Pages (`main` 브랜치 루트) → https://sunsubs-ahn.github.io/morning-english/
