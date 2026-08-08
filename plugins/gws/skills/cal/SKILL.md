---
name: cal
description: 자연어로 구글 캘린더 일정을 등록·수정·삭제·조회한다. 사용자가 "내일 3시에 회의 잡아줘", "금요일 미팅 4시로 옮겨줘", "월요일 일정 취소해줘", "이번 주 일정 뭐 있어?" 처럼 말할 때 사용. 수정과 삭제는 대상을 확인받은 뒤에만 실행.
---

# cal — 자연어 일정 관리

먼저 `../../CONVENTIONS.md` 를 읽는다 — 특히 안전 규칙 표.

캘린더는 할 일과 달리 **시각을 온전히 저장한다.** 시각이 있는 약속은 여기로 온다.

## 캘린더 선택

기본은 `primary` 이고, 이는 **로그인한 계정 본인의 캘린더**로 해석된다. 등록·수정·삭제는 여기에 한다.

사용자가 다른 캘린더를 지목하면 목록에서 찾는다:

```bash
gws calendar calendarList list --params '{"maxResults": 50}' --fields "items(id,summary,accessRole,primary)"
```

**`accessRole`을 반드시 확인한다.** 공유받은 캘린더는 `reader` 인 경우가 많고, 거기에 일정을 만들거나 고치려 하면 403으로 실패한다. `owner` 나 `writer` 가 아니면 시도하기 전에 읽기 전용이라고 알린다.

조회(`+agenda`)는 접근 가능한 모든 캘린더를 훑으므로, 사용자가 보는 일정과 쓰기 대상이 다를 수 있다는 점을 유념한다.

## 의도 판별

문장에서 네 가지 중 하나를 고른다.

| 의도 | 신호 | 위험도 |
|---|---|---|
| 조회 | "뭐 있어", "일정 알려줘", "언제였지" | 낮음 |
| 등록 | "잡아줘", "추가", "약속 있어" | 낮음 |
| 수정 | "옮겨줘", "바꿔줘", "변경" | **확인 필요** |
| 삭제 | "취소", "지워줘", "빼줘" | **확인 필요** |

애매하면 물어본다. "금요일 미팅 4시" 는 등록일 수도 수정일 수도 있다 — 먼저 검색해서 이미 있는지 보고 판단한다.

## 시각 해석

KST 기준이고, RFC3339에 **오프셋을 반드시 포함**한다: `2026-08-09T15:00:00+09:00`.

날짜 계산은 셸에서 한다:

```bash
TZ=Asia/Seoul python3 -c "
import datetime, zoneinfo
n = datetime.datetime.now(zoneinfo.ZoneInfo('Asia/Seoul'))
print((n + datetime.timedelta(days=1)).strftime('%Y-%m-%d'))
"
```

- 종료 시각을 말하지 않으면 **1시간**으로 잡는다. 다만 보고할 때 그렇게 가정했다고 밝힌다.
- "점심" 12:00, "저녁" 18:00 같은 관용 표현은 그렇게 해석하되 보고에서 확인받는다.
- 오전/오후가 없는 "3시"는 맥락으로 판단한다. 업무 시간대면 15:00이 자연스럽다. 애매하면 물어본다.

## 조회

```bash
gws calendar +agenda --today
gws calendar +agenda --week --format table
```

특정 날짜 범위가 필요하면:

```bash
gws calendar events list --params '{
  "calendarId": "primary",
  "timeMin": "2026-08-09T00:00:00+09:00",
  "timeMax": "2026-08-10T00:00:00+09:00",
  "singleEvents": true,
  "orderBy": "startTime"
}' --fields "items(id,summary,start,end,location)"
```

`singleEvents: true` 를 넣어야 반복 일정이 개별 인스턴스로 펼쳐진다. 넣지 않으면 반복 규칙 원본이 나와서 "그날 무슨 일정이 있나"에 답할 수 없다.

`--fields` 로 응답을 줄인다. 캘린더 응답은 크다.

## 등록

```bash
gws calendar +insert \
  --summary '팀 회의' \
  --start '2026-08-09T15:00:00+09:00' \
  --end '2026-08-09T16:00:00+09:00'
```

추가 옵션: `--location`, `--description`, `--attendee <EMAIL>`(여러 번 가능), `--meet`(Google Meet 링크 생성).

**참석자를 추가하면 그 사람들에게 초대 메일이 나간다.** 외부 사람에게 연락이 가는 일이므로, 사용자가 명시적으로 참석자를 말한 경우에만 넣는다. 임의로 추측해서 넣지 않는다.

종일 일정은 `+insert` 대신 `events insert`로 `date` 필드를 쓴다:

```bash
gws calendar events insert --params '{"calendarId": "primary"}' --json '{
  "summary": "휴가",
  "start": {"date": "2026-08-15"},
  "end": {"date": "2026-08-16"}
}'
```

종일 일정의 `end.date`는 **다음 날**이다. 하루짜리 휴가면 시작 15일, 종료 16일.

## 수정

캘린더는 할 일과 달리 **자유 텍스트 검색이 된다.** 이걸 쓴다:

```bash
gws calendar events list --params '{
  "calendarId": "primary",
  "q": "미팅",
  "timeMin": "2026-08-08T00:00:00+09:00",
  "singleEvents": true,
  "orderBy": "startTime",
  "maxResults": 10
}' --fields "items(id,summary,start,end)"
```

`timeMin`을 오늘로 두어 과거 일정이 섞이지 않게 한다.

찾은 뒤 **반드시 대상을 보여주고 확인받는다:**

> `팀 미팅` 8/9(일) 15:00–16:00 → 16:00–17:00 으로 변경할까요?

동의를 받은 뒤에 실행한다. `patch`는 보낸 필드만 바꾼다:

```bash
gws calendar events patch --params '{"calendarId": "primary", "eventId": "<ID>"}' --json '{
  "start": {"dateTime": "2026-08-09T16:00:00+09:00", "timeZone": "Asia/Seoul"},
  "end":   {"dateTime": "2026-08-09T17:00:00+09:00", "timeZone": "Asia/Seoul"}
}'
```

시작만 옮기고 종료를 빠뜨리면 일정 길이가 이상해진다. **시각을 바꿀 때는 start와 end를 함께 보낸다.**

### 반복 일정

검색 결과에 `recurringEventId`가 있으면 반복 일정의 인스턴스다. 이때는 **하나만 바꿀지 전체를 바꿀지** 반드시 물어본다. 인스턴스 id로 patch하면 그 회차만, `recurringEventId`로 patch하면 전체가 바뀐다.

## 삭제

수정과 같은 방식으로 찾고, **더 분명하게 확인받는다.** 삭제는 되돌릴 수 없다.

```bash
gws calendar events delete --params '{"calendarId": "primary", "eventId": "<ID>"}'
```

참석자가 있는 일정을 지우면 그들에게 취소 통지가 간다. 확인을 구할 때 이 점을 알린다.

후보가 여러 개면 절대 임의로 고르지 않는다. 전부 보여주고 사용자가 지목하게 한다.

## 보고

등록·수정·삭제한 일정의 제목과 시각을 확인해준다. 가정한 것(종료 시각 1시간, 오후로 해석 등)이 있으면 밝힌다. 참석자에게 메일이 나갔으면 그것도 알린다.
