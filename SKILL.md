---
name: tavlet-setup
description: 새 프로젝트(또는 새 장비)에서 tavlet 보드 기능(/tvl, tavlet-tracker)을 쓰기 위한 최초 셋업을 한 번에 한다 — 보드 확정, PAT 자동 발급(키체인), .tavlet.json 생성, MCP headersHelper 등록, 매달 토큰 교체 일정, 연결 확인. 토큰 만료·폐기로 401·INVALID_API_TOKEN 이 날 때의 재발급, 1.5.0 이전(org 단위) 등록의 이전도 맡는다. macOS 전용. 트리거 — "tavlet 셋업", "tvl 셋업", "tvl-setup", "보드 연결 설정", "tavlet 연결", "tavlet 토큰 재발급", "새 프로젝트 tavlet", "set up tavlet board".
version: 1.0.1
---

# tavlet-setup

프로젝트 하나를 tavlet 보드 하나에 잇는다. 끝나면 그 프로젝트 폴더의 Claude Code 세션에 `board_*` 도구가 붙고, `/tvl`(tavlet-tracker)로 작업을 등록할 수 있다.

실제 일은 **tavlet-tracker 스킬의 `scripts/tavlet_pat.py`**(1.5.0 이상)가 한다 — 이 스킬은 그것을 부르는 절차만 가진 독립 스킬이고(원본은 axt vault `skills/tavlet-setup`), 스크립트를 따로 두지 않는다. 이 스킬은 **입력을 모으고, 무엇이 바뀌는지 보여 주고, 승인을 받은 뒤 실행하고, 결과를 확인**하는 절차다.

```
SCRIPT = ~/.claude/skills/tavlet-tracker/scripts/tavlet_pat.py
```

`SCRIPT` 가 없거나 `python3 SCRIPT --help` 에 `setup` 이 없으면 tavlet-tracker 가 설치되지 않았거나 1.5.0 보다 낮은 것이다 — 「tavlet-tracker 를 `git pull` 하고 `~/.claude/skills/tavlet-tracker` 심링크를 확인하라」고 안내하고 멈춘다.

## 무엇이 어디에 생기나

| 대상 | 내용 | 되돌리기 |
|---|---|---|
| tavlet **계정** (운영 tavlet.io) | PAT `claude-mcp-<boardId>-<ComputerName>` 발급(보드 하나에 READ·WRITE, 90일). 같은 이름의 옛 토큰은 새 토큰 시험이 통과한 뒤 폐기 | 콘솔 → API 토큰에서 폐기 |
| macOS 키체인 | `tavlet-pat` / `<boardId>` = PAT. `tavlet-login` / `<이메일>` = 로그인 비밀번호(**사람이 넣는다**) | `security delete-generic-password -s … -a …` |
| 프로젝트 폴더 | `.tavlet.json`(보드 좌표·공개 범위, 토큰 없음). 무시 대상이 아니면 `.git/info/exclude` 에 한 줄 — **`.gitignore` 와 커밋은 건드리지 않는다** | 파일 삭제 |
| Claude Code 설정 | 이 폴더의 local 스코프 MCP `tavlet` — 정적 헤더 대신 `headersHelper` 가 키체인을 읽는다. 토큰을 바꿔도 재등록이 필요 없다 | `claude mcp remove tavlet -s local` |
| launchd | `io.tavlet.pat-rotate.<boardId>` — 매달 1일 10시 `rotate`. 로그 `~/Library/Logs/io.tavlet.pat-rotate.<boardId>.log` | `SCRIPT schedule --board <id> --remove` |
| 설정 | `~/.config/tavlet-tracker/config.json` 의 로그인 이메일(비밀 아님) | 파일 삭제 |

**보드에는 아무것도 쓰지 않는다.** 연결 시험으로 `board_list_boards`(읽기)만 부른다.

## 절차

### 1. 현재 위치와 상태

1. 장비를 확인한다: `scutil --get ComputerName`. 토큰과 키체인은 장비마다 따로다.
2. 프로젝트 루트로 간다: `git rev-parse --show-toplevel`. **워크트리가 아니라 본 저장소 루트**에서 한다 — MCP local 스코프는 폴더 경로에 매이므로, 워크트리에서 등록하면 워크트리를 지울 때 함께 사라진다.
3. `python3 SCRIPT status` 를 돌려 출력을 그대로 보여 준다. 전부 ✓ 이면 셋업이 이미 끝난 것이다 → 7단계(세션 확인)만 한다.
   - MCP 줄에 `headers --org <값>` 이 보이면 **1.5.0 이전 구조**(org 단위 토큰)다 → 6단계 이전까지 함께 한다.

### 2. 입력 모으기 — 추측하지 않는다

| 입력 | 어디서 | 없으면 |
|---|---|---|
| **boardId** | 사용자가 준 보드 URL `/o/{org}/{ws}/{proj}/{boardId}` 의 **마지막 부분**(post URL 이면 `/post/` 앞 부분). 기존 `.tavlet.json` 의 `boardId` | 사용자에게 묻는다. 보드 목록을 짐작해 고르지 않는다. 공지사항(`NOTICE`)·릴리즈노트(`CHANGELOG`) 보드는 글을 등록할 수 없으므로 대상으로 쓰지 않는다 |
| **공개 범위** | 기존 `.tavlet.json` 의 `boardVisibility` | 사용자에게 묻는다 — 외부 공개(`PUBLIC`, 비로그인 방문자 포함)·멤버 전용(`PRIVATE`, 기여자 포함)·스태프 전용(`INTERNAL`, 개발자 이상). 워크스페이스·프로젝트·보드 설정 중 가장 제한적인 값이 실제 공개 범위다. **어떤 `board_*` 도구도 이 값을 돌려주지 않는다.** 모르면 PUBLIC(안전 측 — tavlet-tracker 가 공개면 경고를 띄운다) |
| **로그인 이메일** | `~/.config/tavlet-tracker/config.json` | 사용자에게 묻는다 |

선택지를 물을 때는 번호를 붙이고 추천안을 첫 번째에 둔다.

### 3. 로그인 비밀번호 — 사람이 넣는다

`security find-generic-password -s tavlet-login -a <이메일>`(값을 꺼내지 않는 형태)로 있는지만 본다. 없으면 사용자에게 **별도 터미널**에서 아래를 실행해 달라고 하고 기다린다. 비밀번호를 대화로 받지 않는다. 대신 입력하지도 않는다.

```bash
security add-generic-password -U -s tavlet-login -a <이메일> -w
```

- 장비마다 한 번이면 된다. 비밀번호를 바꾸면 같은 명령으로 덮어쓴다.
- OAuth(구글 등)로만 가입해 비밀번호가 없는 계정은 자동 발급을 쓸 수 없다 → `references/mcp-setup.md` §2 0안의 수동 경로(콘솔에서 발급한 PAT 를 `security add-generic-password -U -s tavlet-pat -a <boardId> -w` 로 넣고 `register`·`check` 만)로 안내한다.

### 4. 승인 — 실행 전 필수

운영 tavlet 계정에 토큰을 만들고 지우는 일이므로, 실행할 명령 전문과 위 「무엇이 어디에 생기나」 표 중 이번에 해당하는 줄을 보여 주고 **명시 승인**을 받는다.

```bash
cd <프로젝트 루트>
python3 SCRIPT setup --board <boardId> --visibility <V> --email <이메일> [--add-ignore] [--force]
```

- `--add-ignore` — `status` 가 `.tavlet.json gitignore` ✗ 이거나 파일이 아직 없고 무시 규칙도 없을 때만 붙인다(`.git/info/exclude` 에 더한다고 미리 말한다).
- `--force` — 기존 `.tavlet.json` 이 **다른 보드**를 가리킬 때만. 스크립트는 그 경우 종료 코드 3 으로 멈춘다. 붙이기 전에 어느 보드에서 어느 보드로 바뀌는지 보여 준다.
- 일정이 필요 없다고 하면 `--no-schedule`.

### 5. 실행과 판정

승인받은 명령을 그대로 실행하고 출력을 그대로 보여 준다. 종료 코드로 판정한다.

| 코드 | 뜻 | 할 일 |
|---|---|---|
| 0 | 완료 | 6·7단계 |
| 3 | 사람이 할 일이 남음(비밀번호·무시 설정·공개 범위·다른 보드) | 출력의 안내를 사용자에게 전하고 멈춘다 |
| 1 | 실패(로그인 실패·발급 거부·연결 시험 실패 등) | 원문을 보여 주고 멈춘다. **로그인 실패를 반복 시도하지 않는다** — tavlet 은 연속 실패를 잠근다 |
| 2 | macOS 가 아님 | 지원하지 않는다고 알린다 |

`setup` 은 시험이 실패하면 키체인을 옛 값으로 되돌리고 새 토큰을 폐기한다. 그래도 `python3 SCRIPT status` 를 한 번 더 돌려 상태를 보고에 싣는다.

### 6. 1.5.0 이전 등록 이전 (해당할 때만)

1단계에서 `headers --org <값>` 을 봤다면, `setup` 이 성공한 **뒤에** 옛 항목을 지운다. 승인 범위에 함께 넣어 미리 보여 준다.

```bash
python3 SCRIPT legacy-cleanup --org <값> --email <이메일>
```

- 하는 일: 옛 일정 `io.tavlet.pat-rotate.<값>` 제거, 키체인 `tavlet-pat/<값>` 삭제, 옛 토큰 `claude-mcp-<값>-<ComputerName>` 폐기.
- **같은 org 를 쓰는 다른 프로젝트가 이 장비에 아직 옛 구조로 남아 있으면 그 프로젝트가 끊긴다.** 실행 전에 사용자에게 묻고, 그런 프로젝트가 있으면 그쪽을 먼저 `setup` 한다.

### 7. 세션 확인

현재 세션은 시작할 때 읽은 MCP 설정을 쥐고 있어 새 등록이 바로 보이지 않는다.

1. 사용자에게 이 폴더의 Claude Code 세션을 다시 시작해 달라고 한다.
2. 다시 시작한 세션에서 `board_list_boards` 를 불러 대상 boardId 가 목록에 있는지 본다(tavlet-tracker G1·G3).
3. 있으면 「이제 `/tvl` 로 등록할 수 있다」고 알린다.

## 이럴 때

| 상황 | 할 일 |
|---|---|
| `/tvl` 이 401·`INVALID_API_TOKEN`·`AUTH_HEADER_REJECTED` 로 멈춤 | `python3 SCRIPT rotate --board <boardId>` (승인 후) → 세션 재시작. 등록은 다시 하지 않아도 된다 |
| 매달 교체가 실패했는지 보고 싶다 | `~/Library/Logs/io.tavlet.pat-rotate.<boardId>.log` 와 `python3 SCRIPT status` |
| 다른 장비에서도 쓰고 싶다 | 그 장비에서 tavlet-tracker 를 `git pull` 한 뒤 이 스킬을 처음부터. 토큰은 장비마다 따로 발급된다 |
| 프로젝트를 다른 보드로 옮긴다 | 4단계 명령에 새 boardId 와 `--force`. 옛 보드 일정은 `schedule --board <옛 id> --remove` |
| 셋업을 걷어낸다 | `schedule --board <id> --remove` → `claude mcp remove tavlet -s local` → 키체인 `tavlet-pat/<id>` 삭제 → 콘솔에서 토큰 폐기 → `.tavlet.json` 삭제 |

## 하지 않는 것

- 보드에 글·task·댓글을 쓰지 않는다 — 그것은 tavlet-tracker 의 승인 게이트 몫이다.
- 비밀번호·토큰 값을 대화·파일·명령줄 인자에 남기지 않는다. 토큰 접두사도 보고에 옮기지 않는다.
- `.gitignore` 를 고치거나 프로젝트에 커밋하지 않는다.
- user 스코프로 등록하지 않는다 — 토큰 권한이 보드 하나라 다른 프로젝트에서 틀린 보드로 쓰게 된다.
