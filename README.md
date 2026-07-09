# Tickit

바탕화면에 붙여두는 스티커 형태의 할 일 앱입니다. Windows용이고, 반투명한 메모 창을 화면에 띄워두고 그때그때 할 일을 적습니다.

이 저장소에는 설치 파일과 자동 업데이트용 메타데이터만 올립니다. 소스 코드는 비공개입니다.

## 설치

[Releases](https://github.com/duaghwns/Tickit-releases/releases/latest)에서 `Tickit-Setup-x.y.z.exe`를 받아 실행하면 됩니다. 코드 서명을 안 해서 SmartScreen 경고가 뜨는데, "추가 정보 → 실행"으로 넘기면 됩니다.

설치하면 트레이에 상주합니다. 창의 ✕는 종료가 아니라 숨기기예요. 완전히 끄려면 트레이 아이콘을 우클릭해서 종료를 누르세요.

업데이트는 자동입니다. 새 버전이 올라오면 백그라운드로 받아뒀다가 다시 켤 때 설치됩니다.

## 기능

- 반투명 스티커 창. 항상 위 고정, 메모별 색상, 자유롭게 배치하고 크기 조절.
- 할 일은 노션처럼 빈 곳을 클릭해서 바로 적습니다. 하위 항목 최대 4단계, 드래그로 순서 변경, 다중 선택.
- 메모끼리 잘라내기/복사/붙여넣기, 드래그로 옮기기, `Ctrl+Z`로 되돌리기.
- 마감일은 항목을 우클릭해서 달력으로 잡거나, 그냥 줄 끝에 `내일`, `다음주 월요일`, `7/11`, `3일 뒤`, `월말` 처럼 적으면 알아서 인식합니다. D-Day로 보여주고, 지나면 빨갛게, 날짜 빠른 순으로 위에 정렬합니다.
- 완료 기록은 캘린더(잔디 + 월간)에서 볼 수 있고 마감일도 같이 표시됩니다.
- 완료 / 미완료 / 휴지통 관리. 휴지통은 30일 뒤 자동으로 비웁니다.
- 메모 안에서 검색(`Ctrl+F`), 메모 목록에서 제목·내용 검색.
- 메모 하단 바에 진척도, 뽀모도로, 시계 같은 걸 골라 표시. 새 메모 전역 단축키, 글꼴 색·크기, 시작 시 자동 실행도 있습니다.

## 데이터

전부 내 PC에만 로컬로 저장합니다. 서버로 보내는 건 없어요. 업데이트하거나 다시 설치해도 메모는 그대로 유지됩니다.

## 플랫폼

지금은 Windows만 됩니다. macOS는 작업 중입니다.

---

# Tickit (English)

A sticky-note style to-do app for Windows. It keeps translucent note windows floating on your desktop so you can jot tasks down as they come up.

This repo only hosts the installers and auto-update metadata. The source code is private.

## Install

Download `Tickit-Setup-x.y.z.exe` from the [latest release](https://github.com/duaghwns/Tickit-releases/releases/latest) and run it. It isn't code-signed, so Windows SmartScreen will complain — click "More info → Run anyway".

The app runs from the system tray. The ✕ on a note hides it instead of quitting; to quit for good, right-click the tray icon and choose Quit.

Updates are automatic: new versions download in the background and install on the next restart.

## Features

- Translucent sticky windows — always on top, per-note colors, placed and resized however you like.
- Notion-style entry: click empty space and start typing. Nested subtasks (up to 4 levels), drag to reorder, multi-select.
- Cut/copy/paste tasks between notes, drag them across windows, `Ctrl+Z` to undo.
- Deadlines: right-click a task to pick a date, or type one at the end of the line — numbers like `7/11` or Korean phrases like `내일`, `다음주 월요일`, `월말`. Shown as a D-day countdown, turns red once overdue, and sorts to the top by date.
- A calendar view (contribution-style heatmap plus a monthly grid) for completed items, with deadlines marked too.
- Done / not-done / trash management. Trash empties itself after 30 days.
- In-note search (`Ctrl+F`) and search across the note list by title and content.
- A footer bar you can set to progress, a pomodoro timer, a clock, and more — plus a global shortcut for new notes, font color/size, and launch on startup.

## Data

Everything stays local on your machine; nothing is sent to a server. Your notes survive updates and reinstalls.

## Platform

Windows for now. macOS is in progress.
