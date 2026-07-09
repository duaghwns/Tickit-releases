# Tickit

> 바탕화면 위에 붙이는 스티커 메모형 할 일 앱 — 가볍게 떠 있고, 마감일까지 챙겨줍니다.

Tickit은 화면 위에 항상 떠 있는 반투명 스티커 메모에 할 일을 적어 관리하는 Windows 데스크톱 앱입니다. 포스트잇처럼 자유롭게 배치하고, 마감일·완료 기록·검색까지 갖췄어요.

*이 저장소는 설치 파일과 자동 업데이트 메타데이터만 배포합니다. 소스 코드는 비공개 저장소에 있습니다.*

## 스크린샷

_스크린샷 자리 — 이미지를 이 저장소에 올린 뒤 아래 주석을 풀고 경로를 넣어주세요._

<!-- ![Tickit 스크린샷](screenshots/tickit.png) -->

## 다운로드 / 설치

1. **[최신 릴리즈](https://github.com/duaghwns/Tickit-releases/releases/latest)** 에서 `Tickit-Setup-x.y.z.exe` 를 내려받아 실행하세요.
2. 코드 서명이 없어 설치 시 Windows SmartScreen 경고가 뜰 수 있어요 → **추가 정보 → 실행**.
3. 설치하면 앱이 **시스템 트레이**에 상주합니다. 창의 ✕는 종료가 아니라 **숨기기**예요 (완전 종료는 트레이 아이콘 우클릭 → 종료).

> **자동 업데이트** — 새 버전이 나오면 백그라운드로 받아두고, 다시 시작하면 설치됩니다. (설정 → 업데이트에서 상태 확인)

## 주요 기능

### 스티커 메모
- 테두리 없는 반투명 스티커 창, 항상 위 고정, 메모별 색상(커스텀 색 포함)
- 여러 메모를 자유롭게 배치·크기 조절하고 트레이에 상주

### 할 일 관리
- 노션식 입력(빈 곳 클릭), 중첩 하위 할 일(최대 4단계), 드래그로 순서 변경
- 다중 선택 · 메모 간 잘라내기/복사/붙여넣기 · 드래그로 다른 메모로 이동 · `Ctrl+Z` 되돌리기
- 완료 시 아래로 정렬 / 완료 숨기기, 하위 항목은 상위가 끝나야 완료 처리

### 마감일(기한)
- 항목을 **우클릭 → 캘린더**로 마감일 지정, **D-Day** 표시(설정에서 날짜 표시로 전환 가능)
- 입력 중 자연어로도 지정: `7/11`, `내일`, `다음주 월요일`, `3일 뒤`, `이번달 15일`, `월말` 등
- 기한이 지나면 빨갛게 표시하고, 날짜 빠른 순으로 상단 정렬

### 돌아보기 · 찾기
- 완료 기록 캘린더(잔디 히트맵 + 월간 달력) — 마감일도 함께 표시
- 완료 항목 / 미완료 항목 / 휴지통 관리 (휴지통 30일 자동 삭제)
- 메모 안 검색(`Ctrl+F`), 메모 목록에서 제목·내용 검색

### 그 외
- 메모 하단 바: 진척도 그래프 / 오늘 완료·연속 / 뽀모도로 타이머 / 시계 / 완료 숨김 토글
- 새 메모 전역 단축키, 글꼴 색·크기 설정, Windows 시작 시 자동 실행

## 데이터 · 개인정보
- 모든 데이터는 **내 PC에만 로컬로** 저장됩니다. 서버로 전송하지 않아요.
- 업데이트/재설치 후에도 메모가 유지되도록 설치 경로와 무관한 위치에 보관합니다.

## 플랫폼
- 현재 **Windows** 지원 · macOS 빌드 준비 중

문제 제보나 기능 요청은 [Issues](https://github.com/duaghwns/Tickit-releases/issues)에 남겨주세요.

---

# Tickit (English)

> A sticky-note style to-do app for your desktop — it floats lightly on screen and keeps your deadlines in check.

Tickit is a Windows desktop app that keeps translucent sticky notes floating on your screen for your tasks. Arrange them freely like Post-its, with deadlines, a completion history, and search built in.

*This repository only distributes the installers and auto-update metadata. The source code lives in a private repository.*

## Screenshots

_Screenshot placeholder — upload an image to this repo and uncomment the line below with its path._

<!-- ![Tickit screenshot](screenshots/tickit.png) -->

## Download / Install

1. Download `Tickit-Setup-x.y.z.exe` from the **[latest release](https://github.com/duaghwns/Tickit-releases/releases/latest)** and run it.
2. It isn't code-signed, so Windows SmartScreen may warn you → **More info → Run anyway**.
3. Once installed, the app lives in the **system tray**. The ✕ on a note **hides** it rather than quitting (to quit for good, right-click the tray icon → Quit).

> **Automatic updates** — new versions download in the background and install on the next restart. (Check the status under Settings → Update.)

## Features

### Sticky notes
- Frameless translucent windows, always-on-top, per-note colors (including custom colors)
- Place and resize as many notes as you like; the app stays in the tray

### Task management
- Notion-style entry (click empty space), nested subtasks (up to 4 levels), drag to reorder
- Multi-select, cut/copy/paste tasks between notes, drag tasks across windows, `Ctrl+Z` to undo
- Completed items sink to the bottom / can be hidden; a subtask completes only once its parent does

### Deadlines
- **Right-click a task → calendar** to set a due date, shown as a **D-day** countdown (switchable to a date in settings)
- Or type it inline: numbers like `7/11` or Korean phrases like `내일`, `다음주 월요일`, `월말`
- Overdue tasks turn red and sort to the top by date

### Review & search
- A calendar of completed items (contribution-style heatmap + monthly grid), with deadlines marked too
- Done / not-done / trash management (trash auto-clears after 30 days)
- In-note search (`Ctrl+F`) and search across the note list by title and content

### More
- Footer bar options: progress graph / today's count & streak / pomodoro timer / clock / hide-completed toggle
- Global shortcut for new notes, font color & size, launch on Windows startup

## Data & privacy
- Everything is stored **locally on your machine** — nothing is sent to a server.
- Notes are kept in a location independent of the install path, so they survive updates and reinstalls.

## Platform
- **Windows** for now · macOS build in progress

Report issues or request features on the [Issues](https://github.com/duaghwns/Tickit-releases/issues) page.
