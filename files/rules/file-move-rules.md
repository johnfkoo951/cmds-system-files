# file-move-rules — 볼트 파일·폴더 이동 규칙

> 정본. 에이전트가 볼트에서 파일이나 폴더를 옮길 때 반드시 따른다.
> 근거 사고: 2026-08-23, 9yohan 정본을 `00. Inbox/…/2026-04-19-9yohan-orchestration/` 에서
> `70. Outputs/74. Projects/9yohan Constellation/` 으로 옮기면서 `CMDS.md`·`📖 900 Divisions.md`의
> 포인터가 **넉 달간 조용히 죽어 있었다.** 케플러(OpenClaw)가 실제로 그 경로를 열려다 실패해 발견.

## 이동·개명 계약 (2026-09-08 · E08)
이 파일은 파일·폴더 이동과 개명의 정본이다. 삭제 요청은 아래 의존성 검사를 함께 적용하되 별도의 삭제 권한을 확인한다. 기존 세션에서 허용된 작업을 다시 승인받을 필요는 없으며, 허용되지 않은 볼트·파일의 변경까지 확대하지 않는다.

**완료 기준: 선언한 범위에서 이동 대상의 활성 포인터가 깨지거나 다른 대상을 가리키는 경우 0건, 보존 대상으로 분류한 역사·원문 바이트 불변, 검사 누락·미확인 0건.** 옛 문자열의 총 검색 건수는 완료 기준이 아니다.

## 상세 절차 (필요할 때 Read)
이동 전 기록(매핑·ledger·검색), 참조 형태별 판정 표, 역사·원문 보존, 적용 순서, 완료 검증·복원, 경로 감사기의 한계는 [[90. Settings/94. Agent Settings/claude/reference/file-move-procedure|file-move-procedure]] 에 있다 (2026-12-17 이관, 자동 로드 안 됨). **파일·폴더를 옮기거나 이름을 바꾸기 전에 반드시 Read 한다.** 핵심만 적으면:
- 옮기기 전에 원래 → 새 경로 매핑과 참조 후보(basename·경로형·URI 인코딩·닷폴더 포함)를 기록하고, 이동되는 문서 자신의 상대경로 참조도 본다.
- 활성 참조만 갱신하고 데일리·위클리·발행·감사 기록과 Raw Source 원문은 보존한다. 여러 매핑은 긴 경로부터, 경계까지 정확히 일치하는 것만 바꾼다.
- 셸로 옮기면 Obsidian 자동 링크 갱신이 없다. `~/.claude/scripts/vault-path-audit.py` 는 보조 신호이고 완료 판정을 대신하지 않는다.

## 관련
- [[90. Settings/94. Agent Settings/claude/rules/wikilink-rules|wikilink-rules]] · [[90. Settings/94. Agent Settings/claude/rules/directory-structure|directory-structure]] · [[90. Settings/94. Agent Settings/claude/rules/file-creation-rules|file-creation-rules]]
- 주간 점검 연결: `~/.claude/scripts/weekly-measure-all.sh` 및 `~/.claude/logs/vault-path-audit.log`.
