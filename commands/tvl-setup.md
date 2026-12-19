---
description: 이 프로젝트를 tavlet 보드에 잇는 최초 셋업 (PAT 자동 발급 · .tavlet.json · MCP 등록 · 매달 교체)
argument-hint: <보드 URL 또는 boardId> | 재발급 | 상태
---

`tavlet-setup` 스킬을 실행해 현재 프로젝트를 tavlet 보드에 연결하라.

요청: $ARGUMENTS

- 인자가 보드 URL 이면 `/o/{org}/{ws}/{proj}/{boardId}` 의 마지막 부분이 boardId 다(post URL 이면 `/post/` 앞 부분).
- 인자가 「상태」면 `status` 만 돌려 보여 주고 끝낸다. 「재발급」이면 `.tavlet.json` 의 boardId 로 `rotate` 를 승인받아 실행한다.
- 스킬 절차대로 **상태 확인 → 입력 모으기(추측 금지) → 비밀번호는 사람이 키체인에 → 명령 전문 미리보기와 승인 → 실행·종료 코드 판정 → 세션 재시작 후 board_list_boards 확인** 을 지킨다.
- 운영 tavlet 계정에 토큰을 만들고 지우는 명령은 **승인 전에 실행하지 않는다.**
