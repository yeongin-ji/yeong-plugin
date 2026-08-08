# yeong-plugin

개인용 Claude Code 플러그인 마켓플레이스.

## 담긴 플러그인

### `gws` — Google Workspace 자동화

`gws` CLI 위에 얹은 워크플로 스킬. 두 개의 층으로 되어 있다.

- **워크플로 층** (직접 작성): `daily`, `todo`, `done`, `cal`
- **API 레퍼런스 층** (googleworkspace/cli에서 복사): `gws-shared`, `gws-tasks`, `gws-calendar`

레퍼런스 층은 `disable-model-invocation: true` 라서 자동으로 호출되지 않는다. 워크플로 스킬이 페이로드를 만들 때 파일로 읽어서 참조한다.

| 스킬 | 하는 일 |
|---|---|
| `/gws:daily` | 오늘 날짜(`yymmdd(요일)`) 할 일 목록을 만들고, 지난 목록의 미완료 항목을 이월 |
| `/gws:todo` | 자연어로 말한 할 일을 오늘 목록에 추가. 마감일 기본값은 오늘 |
| `/gws:done` | 자연어와 관련된 할 일을 찾아 완료 처리. 모호하면 확인 |
| `/gws:cal` | 자연어로 일정 등록·수정·삭제·조회. 수정/삭제는 확인 필수 |

### `dev` — 개발 워크플로

| 스킬 | 하는 일 |
|---|---|
| `/dev:ship` | 올라갈 내용 확인 → 비밀 값 검사 → 레포 컨벤션에 맞춰 커밋 → 푸시 |

## 설치

```bash
/plugin marketplace add <owner>/yeong-plugin
```

```bash
/plugin install gws@yeong
```

로컬에서 바로 테스트하려면:

```bash
claude --plugin-dir ./plugins/gws --plugin-dir ./plugins/dev
```

## 사전 준비 (gws 플러그인만)

`gws` CLI 설치와 인증이 필요하다.

```bash
brew install googleworkspace-cli
```

```bash
gws auth setup
```

```bash
gws auth login -s tasks,calendar
```

스코프를 `tasks,calendar`로 좁히는 이유: 검증되지 않은(testing 모드) OAuth 앱은 약 25개 스코프 제한이 있어 `recommended` 프리셋(85개 이상)으로는 로그인이 실패한다.

## 알려진 제약

- **Google Tasks의 `due`는 날짜만 저장한다.** 시각은 버려진다. "3시까지"의 3시는 `notes`에 기록되고, 시각이 본질적인 일은 캘린더로 안내한다.
- **Tasks API에는 검색 기능이 없다.** `done` 스킬은 목록을 받아 의미로 매칭하므로 오탐 가능성이 있고, 그래서 모호하면 반드시 확인을 거친다.
- **반복 작업은 리스트 간 이동이 불가능하다.** `daily`의 이월에서 건너뛰고 보고한다.
- **날짜별 리스트는 연 365개씩 쌓인다.** Google Tasks의 리스트 상한은 2000개라 약 5.5년치다.

## 출처 및 라이선스

`plugins/gws/skills/` 의 `gws-shared`, `gws-tasks`, `gws-calendar` 세 스킬은
[googleworkspace/cli](https://github.com/googleworkspace/cli) (Apache License 2.0)
에서 가져온 것이다. `gws generate-skills` 가 Discovery 문서로부터 자동 생성한 API 레퍼런스이며,
이 저장소에서는 프론트매터의 `description` 과 `disable-model-invocation` 만 수정했다.

    Copyright 2026 Google LLC
    Licensed under the Apache License, Version 2.0
    http://www.apache.org/licenses/LICENSE-2.0

googleworkspace/cli 는 Google이 공식 지원하는 제품이 아니다.

나머지 스킬(`daily`, `todo`, `done`, `cal`, `ship`)과 `CONVENTIONS.md` 는 직접 작성했다.

## 버전

`plugin.json`에 `version`을 두지 않았다. 그래서 버전이 git 커밋 SHA로 결정되고, 푸시할 때마다 자동으로 새 버전이 된다. 명시적으로 버전을 고정하고 싶어지면 그때 `version` 필드를 추가한다.
