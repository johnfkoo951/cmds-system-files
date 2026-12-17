---
type: documentation
aliases:
  - Claude Code Guide
  - CC System File
description: "Claude Code specific technical implementation guide. Defines file creation/editing rules, YAML/Markdown indentation rules, vault commands, and code output paths. Reference when Claude Code is writing or modifying code in the CMDS vault."
author:
  - "[[구요한]]"
date created: 2025-09-27T17:53
date modified: 2026-12-17
tags:
  - CMDS
  - system
audience: Claude Code
scope: technical-implementation
precedence: 1
memory-type: feedback
required-for:
  - code-generation
  - file-creation
  - file-editing
optional-for:
  - search
  - analysis
  - reading
token-estimate: 13000
CMDS: "[[📚 501 Obsidian]]"
index: "[[🏛 CMDS Head Quarter]]"
version: "4.19"
status: completed
changelog:
  - "4.19 (2026-12-17): 지시 파일 다이어트 3차 (macro v4.19.0) — 세션 시작 컨텍스트 실측 192K 중 지시 파일이 106.8K 였다. (a) `@CMDS.md` 자동 로드를 끊고 § Project Overview 에 CMDS 핵심 요약을 둠(CMDS.md 는 On-Demand 표로). (b) § Companion Vaults·§ CMDS Process Command Suite·§ Claude Settings Sync 본문을 `90. Settings/94. Agent Settings/claude/reference/`(vault-ecosystem·cmds-process-commands·agent-settings-links)로 원문 그대로 옮기고 같은 제목의 요약·포인터를 남김. (c) § System Documentation Structure 표는 맨 위 인용 블록과 중복이라 제거하고 On-Demand 표에 새 행 7개. (d) `.claude/rules/` 는 import 와 무관하게 전부 자동 로드된다는 사실을 적고, 규칙 3개(file-move-rules 상세 절차·directory-structure symlink 절·file-creation-rules Artifact Closeout)도 reference/ 로 옮김. (e) Obsidian CLI 포인터를 전역 CLAUDE.md 대신 `obsidian-cli` 스킬로."
  - "4.18 (2026-12-16): 프론트매터 위키링크는 따옴표 안 전체가 링크 하나 (macro v4.18.1) — Pre-Flight Checklist 와 Essential #2 에 규칙 추가: `]]` 뒤에 글자가 붙은 값(`[[구요한]] (역할)`)은 Obsidian 이 링크로 읽지 않으므로 설명은 별칭 `[[구요한|구요한(역할)]]` 에 넣고, 링크가 여럿이면 배열 항목을 나눈다. 정본은 `.claude/rules/frontmatter-standard.md` Rule 1, `wikilink-rules.md` §1 에도 반영. 계기: 회의록 attendees 7개 10줄의 링크가 걸리지 않은 것을 사용자가 지적(같은 날 모두 고침)."
  - "4.17 (2026-12-12): Codex·agents 층 정본화 (macro v4.18.0) — § Claude Settings Sync 에 2026-12-12 결정 추가: `.codex/{commands,hooks,agents}`·`.codex/README.md`·`.agents/skills` 를 `94. Agent Settings/{codex,agents}/` 로 옮기고 링크로 이음, 머신 로컬 파일(`.codex/config.toml`·`.codex/hooks.json`·`.gemini/settings.json`) 원본은 `local-files/`, 새 Mac 은 `setup-agent-links.sh` 한 번. Codex 훅은 Claude 훅과 같은 재색인 큐를 쓴다. On-Demand 표의 세 진입점 행과 Key Integration Points 를 같은 사실로 맞춤. 누락 방지 룰 #1 의 ⑧ 을 3-place 에서 버전 일치 점검으로 고침(2026-12-11 변경)."
  - "4.16 (2026-12-11): 새 작품은 제작 볼트에서 시작 (macro 미배포) — 사용자 결정으로 새 영상·이미지 작품은 CMDS_Production 에서 Work 로 시작하고 모선에는 추적 노트·인덱스 행만 둔다는 줄을 § Companion Vaults 세 볼트 역할 분담에 추가. 절차는 `.claude/rules/video-project-workflow.md` § 제작 볼트 연동(같은 날 신설: 작업 전 제작 볼트 확인, 인계 전 작품의 스냅샷 갱신 `sync-snapshot.py`, NAS 원격). 제작 볼트 git 원격이 NAS 로 바뀌어 Registered Satellites 의 '비공개 git' 을 'NAS git' 으로 정정."
  - "4.15 (2026-12-10): 제작 위성 등록 (macro 미배포) — § Companion Vaults 6 → 7 에 `CMDS_Production`(영상·이미지 제작 기록, 구요한 + LLM, 비공개 git) 행 추가, Registered Satellites 에 진입점(🎬 CMDS Production Home) 과 세 볼트 역할 분담(왜 / 무엇이 알려져 있는가 / 무엇을 어떻게 만들었는가)·설계 정본(Creative Harness 07)·링크 방향(productionVaultRelated 미정)·위키 인계 규칙 명시, 결정 트리·source-vault 예시·멤버 매핑(8 vault) 갱신. 위키 Multi-Vault Architecture 가이드와 위키·제작 볼트 스키마도 같은 날 맞춤."
  - "4.14 (2026-10-30): 전수 감사 4회차 픽스 세트 (macro v4.16.0) — (a) § System Files Deployment 본문(2-Layer·배포 스택·배포 명령 bash 블록·위성 ⑥~⑧·새 Mac)을 [[CMDS 시스템 파일 배포 절차]] 로 이관하고 요약·누락 방지 룰 3개·스크립트 포인터만 남김(컨텍스트 다이어트 2차). 실행 정본은 `scripts/sync-system-files.sh`(세 곳에 갈라져 있던 ①~⑤ 블록 통합 — 백업 CHANGELOG 사본, 확장 SANITIZE 15+룰, 누출·웹 버전 게이트, 태그·Release, ⑤ 는 같은 시퀀스). (b) § Obsidian CLI 를 포인터로 축소(Quick Reference 는 전역 CLAUDE.md·사용 가이드) + core Templates 폴더 미설정 주석. (c) 커맨드 13종 = 10 CMDS Process + /daily·/weekly + /insight — /insight 를 Command Map·결정 트리·Periodic 표에 추가, 8종→10종, /lint 범위 files·storage, 정본은 [[CMDS 에이전트 시스템 원장]] § 마더십 슬래시 커맨드 13. (d) § Key Obsidian Plugins 실측화(설치 156 / 런타임 활성 약 70 / 즉시 시작 19, Lazy Plugin Loader; Copilot·Smart Connections·Chronology·Excalibrain 비활성). (e) Note Types 11종 2026-10-30 실측(moc 85+→37), symlink 폴더 4→5(hooks), 레인 03-1~03-9(Grok Bot), Note-taking (Live) 는 데일리 노트 인라인 base, 본문 stray @import 백틱화, 템플릿 목록 wikilink. On-Demand 표에 배포 절차·Obsidian CLI·정례 점검 행 추가."
  - "4.13 (2026-10-29): Obsidian-Specific Guidelines 에 Academic Citations (CMDS Zotero) 소절 추가 — 원고 인용은 `[@citekey]`(쪽수 가능), `[[@citekey]]`는 문헌 노트 링크(쪽수 불가), 참고문헌은 플러그인 관리 블록, Word 는 Word kit, 정본 허브 [[Zotero 연동 사용법]]. file-creation-rules 의 내보내기 산출물 볼트 밖 원칙과 한 세트. 동기화 문단의 rules 개수 8 → 9 (file-move-rules 포함, 지시 계층 감사 3회차) (macro v4.15.0)."
  - "4.12 (2026-10-06): 컨텍스트 다이어트 수정안 B — Related System Files 인용블록에서 AGENTS·ANTIGRAVITY·BRAIN·BRAIN_PROMPT·DESIGN 의 `@` import 를 제거하고 CMDS.md 만 자동 로드로 남김 (인용블록 안의 `@` 도 실제 import 된다는 09-27 실측 근거). 그 결과 BRAIN·BRAIN_PROMPT 가 코딩 에이전트 컨텍스트에 들어가던 실제 동작이 문서 서술(들어가지 않음)과 일치하게 됨. AGENTS.md 에만 있던 Claude 필요 규칙 3개(CMDS 커맨드 3곳 동시 수정·git 검사, 시스템 파일 날짜 검사기, 시각 산출물 전 DESIGN.md Read)를 신설 § On-Demand System Files 로 이전. 같은 날 `ENABLE_TOOL_SEARCH=true` 적용(수정안 A)과 함께 볼트 세션 시작 컨텍스트 감축."
  - "4.11 (2026-09-21): project-scope(`<vault>/.claude/`)와 user-scope(`~/.claude/`)를 별개 계층으로 명시하고, 볼트 밖에서도 쓰는 자산은 볼트를 정본으로 두고 user-scope 를 symlink 하는 절차를 추가. 배경: 9Yohan 에이전트 9개가 user-scope 일반 폴더에 있어 Obsidian Sync·git 어디에도 들어가지 않은 채 MBP 로컬에만 존재했다. 절차 정본은 directory-structure.md. token-estimate 12500→14500 재실측. 부수 정정: rules 카운트 8 → 9 (file-move-rules.md 누락, 3곳)."
  - "4.10 (2026-09-09): 완료된 개발·검토 JSON/PY의 볼트 외부 보관과 메인 MD의 기획·경로·재개 기록을 연결. 초기 Inbox와 완료 보관을 구분하며 file-creation-rules의 종료 절차를 정본으로 사용. 과거 자료 일괄 이관·공개 배포는 별도."
  - "4.9 (2026-08-29): CMDS Process 커맨드 8 → 10 확장 — `/seeds` (제목만 걸어둔 씨앗 노트를 씨앗/잔해/How-to 로 분류·클러스터링 → 글감 제안 + 📚 101 Interests / 📚 102 Topics 허브 생성, 마더십 전용) 와 `/harvest` (7볼트 생태계 교차 수확 — 끊긴 쌍·이미 컴파일된 씨앗·위키 고아·개념 drift, companion 볼트는 읽기 전용) 신설. Command Map 표·결정 트리 갱신. 배경: /lint all 에서 제목만 있는 노트 833건(인바운드 있는 47 / 없는 786)이 확인됐고, 이는 결함이 아니라 의도적 백로그이므로 read-only 진단인 lint 가 아니라 전용 생성 커맨드가 담당하도록 분리."
  - "4.8 (2026-08-27): Cross-vault 상호참조 표준 도입 (macro v4.10.2) — wikiVaultRelated(모선→위키)/mainVaultRelated(위키→모선) 방향별 필드 + advanced-uri 마크다운 링크 표준 + 플러그인 부재 시 obsidian://open 폴백. Cross-Vault Reference Convention 섹션·인용 표기·v2 필드 목록 갱신. 정본은 wikilink-rules.md §6. tags inline 회귀 복원 (6번째 재발)."
  - "4.7 (2026-08-22): 데일리·위클리 로그 이관 (macro v4.10.1) — 00. Inbox/01. Daily Notes (01-1. Planners·01-2. Weekly Notes 포함) 폐지, 10. CMDS Process/15. Periodic/ (Daily/·Weekly/) 신설. /daily·/weekly 산출 경로 표 갱신. 근거: 데일리는 트리아지 대상이 아닌 영구 시계열 로그 — Inbox 성격과 모순."
  - "4.6 (2026-08-17): Periodic Agent Notes 체제 신설 (macro v4.10.0) — /daily·/weekly 에이전트 작성 노트 섹션 추가 (04:00 하루 경계, draft 21:23 + finalize 04:53 OmniControl 잡, dailyStatus 멱등성, 사람 영역 불변, 스냅샷 표 = /weekly 원천 데이터). 에이전트 작성 노트의 model/effort frontmatter 컨벤션 (LLM Wiki 페르소나 컨벤션 이식) 참조 추가."
  - "4.5 (2026-07-12): 경량화 패스 (macro v4.9.4) — 중복 제거 diet (848→722줄, 53.7→48.2KB). (a) 동기화 8-destination 목록 3회 반복 → 1회 (ASCII 다이어그램·자동화 플로우 블록 제거, 인트로 문단+bash 정본 유지), (b) Claude Settings Sync 를 directory-structure.md 정본 포인터로 압축, (c) When to Use Which File 리스트 제거 (9-file 표와 1:1 중복), (d) 멤버 별 vault 매핑 표 → 한 줄 요약, (e) Decision Tree 를 AGENTS.md 압축형으로 통일, (f) frontmatter 필드 리스트·Mermaid 핵심 3가지·Special Characters 섹션 제거 (@import rules 와 중복), (g) AI Integration symlink 서술 압축. 별도 픽스: Vault Commands heredoc 에 description 필드 추가 + 'EOF' quote 제거 ($(date) 미확장 버그). token-estimate 14000→12500 재실측."
  - "4.4 (2026-07-02): 전수 감사 픽스 세트 (macro v4.9.3, Fable 5 멀티에이전트 audit) — (a) tags 회귀 5번째 재수정 (stray 1, 2 inline 재발분 제거·리스트 복원), (b) 동기화 다이어그램 소스 목록에 DESIGN.md 누락 보완, (c) Multi-Vault Architecture bare cross-vault wikilink 2곳 → obsidian URL, (d) /query 크로스-볼트 서술 정정 (mothership /query 는 qmd 기반으로 cross-vault 동작), (e) '91 카테고리' → 실측 87 정정, (f) /inbox 서브폴더 하드카운트 제거, (g) -v2 설명의 v4.2 하드코딩 제거, (h) Guide/HQ @import 표기 2건 wikilink 로 정정 (공백 경로는 import 불가), (i) token-estimate 5800→14000 실측화, (j) /share 스킬 예시에 cmds-sns-promo 반영. 별도 기록: 2026-06-29 편집분은 Pre-Flight Checklist 의 Table blank-line 항목 추가 (blank-line-rules.md 2026-06-27 개정 반영)."
  - "4.3 (2026-06-16): tags 회귀 재수정 (macro v4.9.1) — stray `1, 2` 태그가 v4.9.0 배포 후 inline 포맷(`[CMDS, system, 1, 2]`)으로 재발(2026-06-05). 리스트 포맷 복원. 3.8/4.0/4.1 에 이은 4번째 재발이라 근본 원인(Obsidian inline-tag 변환 추정) 추적 필요. 콘텐츠 변경 없음."
  - "4.2 (2026-05-30): v4.9.0 pass — deploy section 4-way→8-way, ZIP/matrix counts to 6/9, dedup system-files tables."
  - "4.1 (2026-05-22): 8→9 system files 전환 — DESIGN.md (precedence 9, Visual Language tier) 추가. Related System Files 표를 9-file 로 갱신. 공개 배포 파일 5→6개로 확장 (DESIGN.md 공개 결정). Tags 진짜 정리(`1, 2` 잔존분 제거)."
  - "4.0 (2026-05-20): Tags 실제 정리 (3.8 changelog 가 claim 했지만 실제로는 `1, 2` 잔존 — 이번에 진짜 제거). Last Updated 헤더 및 date modified 2026-05-20 동기화. CMDS.md v2.6 다이어트와 한 세트."
  - "3.9 (2026-05-04): Documented 2-Layer Version System (매크로 = CHANGELOG.md / 마이크로 = 파일별 version) in 'System Files Deployment' section. 사용자 질문 ('파일마다 버전 다른 게 괜찮나? 전체 버전은?') 에 응답 — 두 layer 가 보완적이며 매크로 entry 마다 파일별 version snapshot matrix 가 매핑 추적 보장."
  - "3.8 (2026-05-04): Removed stray numeric tag artifact (`tags: [CMDS, system, 1, 2]` ← `1, 2` came from precedence/audience leak). Restored proper YAML array format. Routine cleanup, no content changes."
  - "3.7 (2026-05-04): Added Sequencing Rule (누락 방지 #2) — Vercel deploy is a snapshot, so any DEV folder change after deploy needs a redeploy. GitHub auto-deploy is NOT connected, so git push alone doesn't update live. 사고 사례: CHANGELOG v4.5 entry deploy 후 추가해서 라이브 미반영, 사용자가 'GitHub 은 했으면서 왜 라이브는 안 해?' 지적."
  - "3.6 (2026-05-04): Documented 4-way sync (backup + share + DEV + Vercel) as a single comprehensive bash command in 'System Files Deployment' section. Added 누락 방지 룰 + 사고 사례 (2026-04-18 ~ 05-03 share folder 16일 stale)를 명시. system-docs-updater 스킬도 Quick Update Command → All-in-One Sync Command 로 재구성."
  - "3.5 (2026-05-03): Added Antigravity 03-7/03-8 output lanes. Fixed deployment flow rules count (7→8, includes blank-line-rules). Clarified that 5 of 8 system files are publicly deployed."
  - "3.4 (2026-05-03): Synced AI Agent output lane rules with AGENTS.md by documenting Codex MBP/Studio lanes in shared rules."
  - '3.3 (2026-04-23): description 필드 double-quote 강제 규칙 추가 — YAML plain scalar의 ": " 금지로 Obsidian Properties 렌더 깨짐 방지 (frontmatter-standard rule #7, pre-flight checklist, Essential 섹션 반영).'
  - "3.2 (2026-04-20): Project Overview 정정 — 사용자 포지셔닝(개인사업자/법인 신설 준비/박사 논문 중단/LG 임원·회장단 교육/4대 초점) 반영. 상세 프로필은 CMDS.md 2.3 로 위임."
  - "3.1 (2026-04-07): 필수 프로퍼티 7개로 확장 (description 추가, English required for LLMs)"
  - "3.0 (2026-04-01): @include 기반 공통 규칙 분리, 9개 아키텍처 패턴 적용"
  - "2.1 (2026-03-30): frontmatter 표준 추가, 백업 경로 이동"
  - "2.0 (2026-03-15): 전면 리뷰, 통계 갱신, GitHub/Web 링크"
---
> **🔄 Last Updated: 2026-12-17** | Backup: `40. Docs/47. CMDS Docs/cmds-system-files/CLAUDE_backup.md` | GitHub: [cmds-system-files](https://github.com/johnfkoo951/cmds-system-files) (코드 히스토리, 자동 배포 아님) | Web: [system.cmdspace.work](https://system.cmdspace.work) (Vercel `cmds-system-files-v2`)

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **📌 Related System Files (9 System Files)** — audience 별 그룹. **자동 로드는 CLAUDE.md 와 `.claude/rules/` 뿐**이고, 나머지는 작업이 닿을 때 명시 Read 한다 (2026-10-06 1차 · 10-30 2차 · 12-17 3차 컨텍스트 다이어트 — 3차에서 CMDS.md 자동 로드도 끊었다).
>
> **🤖 LLM Coding Agents**:
> - [[CLAUDE.md]] — Claude Code specific (precedence: 1, 이 파일)
> - [[AGENTS.md]] — Codex, Cursor, Windsurf 용 (precedence: 2 · Claude 에 필요한 규칙은 아래 § On-Demand System Files 로 이전함)
>
> **🧪 Vendor-Specific Agent**:
> - [[ANTIGRAVITY.md]] — Google Gemini / Antigravity IDE 전용 (precedence: 3)
>
> **📚 Context & Standards** (referenced by all agents):
> - [[CMDS.md]] — System philosophy & user context (precedence: 4 · 2026-12-17 부터 자동 로드 안 함 — 핵심은 아래 § Project Overview)
> - [[🏛 CMDS Guide]] — Standards & templates (precedence: 5 · 필요 시 명시 Read)
> - [[🏛 CMDS Head Quarter]] — Navigation hub (precedence: 6 · 필요 시 명시 Read)
>
> **🧠 Gobi Persona System** (Gobi 앱 전용 — 코딩 에이전트는 읽지 않는다):
> - [[BRAIN.md]] — 구요한 brain profile (precedence: 7)
> - [[BRAIN_PROMPT.md]] — Agent Rules of Engagement (precedence: 8)
>
> **🎨 Visual Language**:
> - [[DESIGN.md]] — Visual language spec (precedence: 9 · 시각 산출물을 만들기 **전에** 반드시 Read)

<!-- STATIC: 아래 내용은 거의 변경되지 않는 규칙입니다. AI는 높은 신뢰도로 캐시할 수 있습니다. -->

## ⚠️ CRITICAL RULES — READ FIRST

> 공통 규칙은 `.claude/rules/` 에 분리되어 있습니다. 아래는 핵심 요약입니다.

@.claude/rules/indentation-rules.md

@.claude/rules/frontmatter-standard.md

@.claude/rules/wikilink-rules.md

@.claude/rules/mermaid-rules.md

@.claude/rules/blank-line-rules.md

### Pre-Flight Checklist (Before Every Write/Edit)

Every time you create or edit a .md file, verify:

- [ ] **YAML frontmatter uses 2 SPACES** (not tabs)
- [ ] **Markdown body uses TAB** (not spaces)
- [ ] **No unnecessary blank lines** between heading→sub-heading, heading→content, list end→next heading (Obsidian-tight)
- [ ] **Wikilinks in YAML are quoted, and the link is the whole value**: `"[[link]]"` not `[[link]]`. 설명은 별칭 안에 `"[[구요한|구요한(역할)]]"` — `"[[구요한]] (역할)"` 처럼 `]]` 뒤에 글자가 붙으면 링크가 안 걸린다 (frontmatter-standard Rule 1)
- [ ] **File reference form is correct**: vault 내부 → `[[wikilink]]` (default) · 에이전트 자동 로드 필요 → `@path/to/file.md` · vault 외부(`/DEV/`, `~/.claude/`) → 백틱 코드. 인라인 코드로 vault 내부 .md 파일명 쓰지 말 것 (decision tree: `.claude/rules/wikilink-rules.md`)
- [ ] **Mermaid node/edge labels are quoted**: `A["label"]`, no `[/` start
- [ ] **Table has a blank line before it**: a sentence/list immediately followed by a `| ... |` row breaks rendering — insert one blank line between the lead-in line and the table header (see `.claude/rules/blank-line-rules.md`)
- [ ] **Arrays use proper format**: hyphen + space + value
- [ ] **Dates use ISO 8601**: `YYYY-MM-DD` format
- [ ] **`description` field present and in English**: 1-2 sentences explaining the note for LLMs
- [ ] **`description` wrapped in double quotes `"..."`**: unquoted `: ` or ` #` inside description breaks YAML parser and corrupts Obsidian Properties rendering
- [ ] **File lifecycle/location checked**: 볼트 코드의 초기 위치는 에이전트 Inbox, 기존 DEV 작업은 해당 프로젝트. 완료 JSON/PY는 외부 보관하고 메인 MD에 기획·경로·재개 기록
- [ ] **Filename follows convention**: `YYYY-MM-DD-description.ext`

---

## Essential (Post-Compact)

> 컨텍스트 압축 후에도 반드시 기억해야 할 핵심 규칙:
> 1. **YAML frontmatter: 2 SPACES** / **Markdown body: TAB**
> 2. **Wikilinks in YAML: 반드시 큰따옴표, 따옴표 안 전체가 링크 하나** `"[[link]]"` · 설명은 별칭 `"[[link|link(설명)]]"` (`]]` 뒤 글자 금지)
> 3. **Mermaid 라벨: 큰따옴표** `A["label"]` / `[/` 로 시작 금지
> 4. **코드 초기 출력 경로**: `00. Inbox/03. AI Agent/{환경 하위폴더}/` (기존 DEV 프로젝트는 해당 위치 유지). 완료 JSON/PY는 외부 보관, 기획·경로·재개는 메인 MD — file-creation-rules의 Completed Artifact Closeout 준수.
> 5. **필수 프로퍼티 7개**: type, aliases, **description** (English, 1-2 sentences for LLMs), author, date created, date modified, tags
> 6. **`description` 은 항상 `"..."` double-quote**: 안에 `: ` / ` #` 들어가면 YAML 파서 깨짐 (Obsidian Properties 렌더 실패)
> 7. **날짜 포맷**: ISO 8601 (YYYY-MM-DD)
> 8. **배열 포맷**: hyphen + space (`- value`)
> 9. **빈 줄 최소화 (Obsidian-tight)**: 헤딩→sub-heading, 헤딩→콘텐츠, 리스트 끝→다음 헤딩 사이 빈 줄 X. `---` / `##` 단락 분리에만 빈 줄 허용
> 10. **파일 참조 3종 결정 트리**: vault 내부 .md → `[[wikilink]]` (default · 이모지 prefix 정확히) · 에이전트 자동 로드 필요 → `@path/to/file.md` · vault 외부 경로/코드 → 백틱. 인라인 코드로 vault 내부 .md 쓰면 wikilink 깨짐

---

## Project Overview

This is an Obsidian vault for the **CMDSPACE (커맨드스페이스)** knowledge management system operated by Yohan Koo (구요한). CMDSPACE is currently a **sole proprietorship transitioning to a formal corporation**. The operator is a PhD ABD (dissertation writing currently paused) whose primary time is spent on **business + education** — notably corporate executive programs including **LG 임원 교육 · LG 회장단 교육**.

The vault implements the CMDS framework — a comprehensive Personal Knowledge Management (PKM) system with 9 major categories (100-900 series) — and follows the CMDS Process: Connect → Merge → Develop → Share.

**Active research-through-practice axes** (what the user is simultaneously researching and teaching): (1) Obsidian-based PKM, (2) System Files infrastructure, (3) LLM Wiki satellite vault, (4) 9Yohan multi-agent system. Detailed context in [[CMDS.md]].

### CMDS 핵심 (CMDS.md 요약 — 전문은 필요할 때 Read)
- **CMDS Process**: Connect(📖 100 Themes) → Merge(📖 200 Literature) → Develop(📖 300–600) → Share(📖 700–800). 📖 900 Divisions 는 운영 층이다.
- **9 카테고리**: 100 Themes · 200 Literature · 300 Data · 400 Methodologies · 500 Products · 600 Specialties · 700 Creatives · 800 Outputs · 900 Divisions. 87개 📚 서브카테고리 이름은 [[🏛 CMDS Head Quarter]] 에서 확인하고 frontmatter `CMDS:` 에 정확히 쓴다.
- **903 ↔ 909 경계**: 고객이 기관이면 909 Consulting & Advisory, 개인·불특정 수강생이면 903 Teaching & Curriculum.
- **9Yohan**: 900 Divisions × 역사적 요한 × 성령의 열매 9개 에이전트(`kepler.map` … `calvin.advise`). 정본 `70. Outputs/74. Projects/9yohan Constellation/1. Identity/canonical.md`.
- 강의·컨설팅·콘텐츠 기획처럼 사용자 맥락이 필요한 글은 [[CMDS.md]] § The User · § Understanding User Intent 를 먼저 읽는다.

## 💻 Working Environments
- **MBP (Primary)**: `/Users/yohankoo/Local Obsidian_MBP/CMDSPACE_Local_MBP` · **Mac Studio (Secondary)**: `/Users/yohankoo/Obsidian_Local/CMDSPACE_Studio_Local_Org`. 두 볼트는 Obsidian Sync 로 구조가 같고, 이 문서의 상대경로는 볼트 루트 기준이다.
- AI 코딩 산출물 레인 `00. Inbox/03. AI Agent/03-1`~`03-9`: 03-1/03-2 Claude Code, 03-3/03-4 OpenClaw, 03-5/03-6 Codex, 03-7/03-8 Antigravity, 03-9 Grok Bot (홀수 MBP, 짝수 Studio).

### Claude Settings Sync (Symlink Strategy)
`.claude/{agents,commands,hooks,rules,skills}`·`.codex/{commands,hooks,agents}`·`.agents/skills` 는 `90. Settings/94. Agent Settings/{claude,codex,agents}/` 정본으로 가는 symlink 다(Obsidian Sync 는 점폴더를 옮기지 않는다). `settings.json`·`settings.local.json`·`sessions/` 같은 머신 전용 파일은 잇지 않는다. 새 Mac 은 `bash "90. Settings/94. Agent Settings/setup-agent-links.sh"`(`--check` 는 점검만). 결정 이력과 절차는 [[90. Settings/94. Agent Settings/claude/reference/agent-settings-links|agent-settings-links]].
**`.claude/rules/` 의 .md 는 import 와 상관없이 전부 매 세션 자동 로드된다.** 규칙 폴더에는 매번 필요한 규칙만 두고, 가끔 필요한 상세 절차는 `claude/reference/` 에 둔다 (2026-12-17).

### 📦 System Files Deployment (system.cmdspace.work)
공개 6개(CLAUDE·AGENTS·CMDS·HQ·Guide·DESIGN)와 rules 를 배포한다. 시스템 파일을 고친 뒤에는 8곳(① 백업 ② 공유 ③ DEV+ZIP ④ GitHub(+태그·Release) ⑤ Vercel, ⑥~⑧ 위성 점검)을 갱신하거나 no-op 를 확인하고, DEV 변경은 ⑤ 배포 전에 끝낸다. 실행 정본은 스크립트 하나다.

```bash
bash "90. Settings/94. Agent Settings/claude/scripts/sync-system-files.sh" --check
bash "90. Settings/94. Agent Settings/claude/scripts/sync-system-files.sh"
bash "90. Settings/94. Agent Settings/claude/scripts/sync-system-files.sh" --push --deploy --notes FILE
```

절차·누락 방지 룰·사고 기록은 [[CMDS 시스템 파일 배포 절차]].

## 🛰 Companion Vaults — 7 Other Vaults Beyond Mothership
모선 밖에 볼트가 7개 있다. 모두 `/Users/yohankoo/Local Obsidian_MBP/<볼트>` 에 있고 Obsidian Sync 대상이 아니며 각자 git 을 쓴다. 합의 모델·결정 트리·이론 배치 2층 규칙·제작 위성 규칙·가이드 목록은 [[90. Settings/94. Agent Settings/claude/reference/vault-ecosystem|vault-ecosystem]] — **다른 볼트를 읽거나 쓸 때, 새 볼트나 노트 배치를 정할 때 먼저 Read** 한다.

| Vault | 유형 | 멤버 | 용도 |
|---|---|---|---|
| `CMDSPACE_Local_MBP` | 🌍 Mothership | 구요한 | 모든 작업의 바탕 (이 볼트) |
| `CMDS_LLM_Wiki` | 🛰 Compiled Satellite | 구요한 + LLM | 출처 있는 외부 지식의 컴파일 |
| `CMDS_Production` | 🎬 Production Satellite | 구요한 + LLM | 영상·이미지 작품의 제작 기록 |
| `CMDS_Gobi` | 🤖 Personal Product | 구요한 | 고비 개인 사용 |
| `CMDS_JoonLab` | 🤝 Pair | 구요한 + 박준 | 교육·강의·컨설팅·코칭 |
| `CMDSPACE_Admin` | 🤝 Pair | 구요한 + 이태극 | 커맨드스페이스 운영 총괄 |
| `GOBI` | 👥 Team | 5인 | 커맨드스페이스 × 고비 팀 |
| `cmds-vault` | 📤 Public | 구요한 → 외부 | CMDS 스타터킷 |

- **역할 분담**: 모선 = 왜(기획·결정·에세이·내재화한 이론), 위키 = 무엇이 알려져 있는가, 제작 볼트 = 무엇을 어떻게 만들었는가. 다른 사람의 콘텐츠가 섞이지 않게 governance 로 나눈다.
- **새 영상·이미지 작품은 제작 볼트에서 Work 로 시작**한다. 모선에는 DEV 추적 노트와 인덱스 행만 둔다(`.claude/rules/video-project-workflow.md` § 제작 볼트 연동).
- **교차 볼트 링크**: wikilink 는 볼트 경계를 넘지 못한다. frontmatter 는 `wikiVaultRelated:`(모선→위키)·`mainVaultRelated:`(위키→모선)에 advanced-uri 마크다운 링크, 본문의 가벼운 언급은 `→ LLM Wiki: {page}`. 형식 정본은 wikilink-rules §6.
- **이론·프레임워크**: 직접 공부해 자기 언어로 쓰는 노트는 모선 📖 200 Literature, LLM 이 컴파일하는 레퍼런스는 위키.

### Cross-Vault Query from Mothership
qmd MCP 는 user-scope 라 이 세션에서도 위키를 검색한다. **LLM·AI 아키텍처, 멀티에이전트 패턴, Karpathy·kepano·Anthropic 이 등장하는 토픽, 지식관리 이론, "위키에 정리해둔 X" 같은 질문이면 답하기 전에 `mcp__qmd__query` 를 먼저 한 번 돌린다** (사용자가 말하지 않아도 기본). 정확한 제목을 알아도 관련 개념 1-hop 을 찾으려고 qmd 를 건너뛰지 않는다. Grep·Read 는 path 를 `/Users/yohankoo/Local Obsidian_MBP/CMDS_LLM_Wiki` 로 명시해야 위키에 닿는다. 위키 쪽 `/query` 커맨드는 위키 세션 전용이다.

---

## CMDS Process Command Suite (2026-04-14+)
마더십 슬래시 커맨드는 13개다(CMDS Process 10 + `/daily`·`/weekly` + `/insight`). 정본은 `90. Settings/94. Agent Settings/claude/commands/`(`.claude/commands` 는 symlink), 개수 정본은 [[CMDS 에이전트 시스템 원장]] § 마더십 슬래시 커맨드 13. 설계 결정·대화 밀도·세션 패턴·주기 노트 상세는 [[90. Settings/94. Agent Settings/claude/reference/cmds-process-commands|cmds-process-commands]].

| Command | 역할 |
|---|---|
| `/status` | 볼트 단계 스냅샷 + 다음 행동 추천 (대화 없음) |
| `/inbox` | 00. Inbox 를 훑어 단계 커맨드로 라우팅만 한다 (쓰지 않음) |
| `/connect` | inbox → 📖 100 Themes 자동 분류·중복 제거·stub |
| `/merge` | 여러 노트 → 📖 200 Literature 합성 노트 하나 (대화가 가장 많음) |
| `/develop` | 방법 적용·산출물 → 300–600 |
| `/share` | 기존 스킬에 위임해 700–800 산출물 (직접 쓰지 않음) |
| `/lint {scope}` | 단계별 건강 점검, 읽기 전용 (고치기는 확인 뒤) |
| `/query` | 볼트 + 위키 검색·합성. 남길 가치가 있으면 CMDS 분류대로 저장 (별도 queries 폴더 없음) |
| `/seeds` · `/harvest` | 씨앗 노트 → 글감·허브 (월간) · 7볼트 교차 수확 (분기, 다른 볼트는 읽기만) |
| `/daily` · `/weekly` · `/insight` | 데일리·위클리 에이전트 노트, 최근 24시간 해석 리포트 |

### Periodic Agent Notes — /daily · /weekly (2026-08-17+)
- 하루의 경계는 **04:00 KST** 다. 데일리 노트 D 는 D 04:00 → D+1 04:00 을 다루고, 상태는 frontmatter `dailyStatus: pending → filled → final`.
- 노트가 이미 있으면 섹션 단위로만 패치한다. **템플릿 재삽입 금지**, 사람 영역(사람 한 줄·To Do·Log)은 건드리지 않는다.
- 에이전트가 만드는 노트에는 `model:`·`effort:` 를 넣는다 (빠지면 데일리 보드가 사람 작성으로 분류한다).
- 수집·합성 규칙 정본은 `.claude/commands/daily.md`, 노트 구조는 `90. Settings/91. Templates/Template_01. Daily Note.md`.

---

## System Documentation Structure
9개 시스템 파일의 audience·precedence 는 맨 위 📌 인용 블록과 [[CMDS.md]] § System Documentation Overview 가 정본이다. BRAIN.md·BRAIN_PROMPT.md 는 Gobi 앱 전용이라 코딩 에이전트 컨텍스트에 넣지 않는다.

### On-Demand System Files (자동 로드 안 됨 — 트리거가 오면 Read)
2026-12-17 부터 CLAUDE.md 는 `.claude/rules/` 밖의 파일을 `@` import 하지 않는다(CMDS.md 포함). 아래 트리거가 오면 해당 문서를 직접 Read 한다.

| 트리거 | 할 일 |
|--------|-------|
| **사용자 맥락·CMDS 철학**이 필요한 글(강의·컨설팅·콘텐츠 기획, 연구 프레이밍), 📚 서브카테고리 고르기 | [[CMDS.md]] 를 Read. 카테고리 이름은 [[🏛 CMDS Head Quarter]] |
| **다른 볼트**를 읽거나 쓸 때, 새 볼트·노트 배치 결정, 교차 볼트 링크 | [[90. Settings/94. Agent Settings/claude/reference/vault-ecosystem|vault-ecosystem]] |
| CMDS Process 커맨드의 설계 의도·세션 패턴·주기 노트 상세 | [[90. Settings/94. Agent Settings/claude/reference/cmds-process-commands|cmds-process-commands]] |
| 점폴더 링크·새 Mac 설정 | [[90. Settings/94. Agent Settings/claude/reference/agent-settings-links|agent-settings-links]] |
| 완료 JSON/PY 외부 보관·재개·복원 | [[90. Settings/94. Agent Settings/claude/reference/artifact-closeout|artifact-closeout]] |
| 파일·폴더 **이동·개명** | [[90. Settings/94. Agent Settings/claude/reference/file-move-procedure|file-move-procedure]] (계약은 자동 로드되는 file-move-rules) |
| 웹·PDF·슬라이드·이미지·영상·다이어그램 등 **시각 산출물** | 생성 전에 [[DESIGN.md]] 를 Read 하고 CI 토큰(`#134538`/`#E985A2`), SF Pro + Pretendard, Anti-AI-Slop 목록을 따른다 |
| **CMDS Process 커맨드 8종**(connect·merge·develop·share·inbox·lint·query·status) 추가·수정 | 세 진입점을 함께 고친다 — `90. Settings/94. Agent Settings/claude/commands/{op}.md`(정본, `.claude/commands` 는 symlink) · `.codex/commands/{op}.md` · `.agents/skills/{op}/SKILL.md`(이 둘도 2026-12-12 부터 `94. Agent Settings/codex/commands`·`agents/skills` 로 가는 symlink). 시작 시 `GIT_OPTIONAL_LOCKS=0 git rev-parse --show-toplevel` 로 저장소를 확인하고, 영향 경로만 `git status --short -- <paths>` / `git diff -- <paths>` 로 본다. symlink 경로 diff 만으로는 정본 변경을 놓치므로 실제 파일을 본다. 미추적 파일도 확인한다. 상세는 [[AGENTS.md]] § Cross-Agent Operation Map |
| **버전 이력이 있는 시스템 파일** 수정 후 | `date modified`·`Last Updated` 배너 날짜가 최신 changelog 항목 날짜보다 이르면 안 된다. 볼트 루트에서 `ruby "90. Settings/94. Agent Settings/claude/scripts/check-system-dates.rb" --require-history -- <파일들>` (exit 0 = 이상 없음, 1 = 검토 필요, 2 = 입력 오류) |
| **시스템 파일 수정·배포** (매크로 릴리스, 8-way 동기화) | [[CMDS 시스템 파일 배포 절차]] 를 Read 하고 `bash "90. Settings/94. Agent Settings/claude/scripts/sync-system-files.sh" --check` 로 게이트·드리프트를 먼저 본다 |
| **Obsidian CLI 명령 상세**(검색·eval·plugin:reload 등) | `obsidian-cli` 스킬 · [[Obsidian CLI 사용 가이드 (CMDS)]] |
| **지시 계층 정례 점검**(릴리스 때 또는 90일) | `bash "90. Settings/94. Agent Settings/claude/scripts/instruction-layer-check.sh"` → 결과 표를 `40. Docs/47. CMDS Docs/system-file-reviews/` 노트에 남긴다 |
| 공통 필드·볼트 프로필 검증 | [[AGENTS.md]] § Shared field and vault profile entrypoint (I01) |
| Codex·Gemini 와 함께 쓰는 작업, 또는 이 두 파일 자체 수정 | [[AGENTS.md]] · [[ANTIGRAVITY.md]] 를 Read |

**Remember**: This file (CLAUDE.md) is **Claude Code specific**. For other AI agents, use **AGENTS.md** (general) or **ANTIGRAVITY.md** (Gemini). 파일별 용도는 위 표가 정본.

## File Creation Rules

@.claude/rules/file-creation-rules.md

## Video Project Workflow

@.claude/rules/video-project-workflow.md

## Directory Structure

@.claude/rules/directory-structure.md

---

## CMDS-Specific Conventions

### Hierarchy System
- 🏛 - Home/Guide notes (top level)
- 📖 - 1st level CMDS (100-900 series)
- 📚 - 2nd level CMDS (N01-N99)
- (No icon) - 3rd level (detailed topics)

### File Prefixes
- 📎 - Web Clips
- 🏷 - Index
- 📦 - Review
- 🔖 - Personal idea outputs
- 📜 - Others' idea outputs
- 📈 - Code/Syntax
- 🎹 - Music
- 📘 - Books/Reference

### Note Types (type property)
Most common types in the vault (2026-10-30 실측, 파일 수 기준 — 재측정: `for t in note people research-pipeline meeting api curriculum terminology manuscript CMDS channel moc; do printf '%s ' "$t"; grep -rlE "^type: *\"?$t\"? *$" --include='*.md' --exclude-dir=.trash --exclude-dir=_starter-kit --exclude-dir=.obsidian . | wc -l; done`):
- `note` - General notes (2,106)
- `people` - People profiles (334)
- `research-pipeline` - Research pipeline documents (248)
- `meeting` - Meeting notes (240)
- `api` - API documentation (236)
- `curriculum` - Course curriculum (216)
- `terminology` - Term definitions (181)
- `manuscript` - Manuscripts and drafts (177)
- `CMDS` - CMDS index pages (replaces traditional MOC concept) (105)
- `channel` - YouTube/Blog/Newsletter 채널 프로필 (102)
- `moc` - Map of Content (37)

## Obsidian-Specific Guidelines

### Markdown Files
- Always use wikilinks `[[]]` for internal references, NOT markdown links
- Include YAML frontmatter for metadata — 필수 7필드 + 선택 필드 (`CMDS:`/`index:`/`status:`) 정의는 `.claude/rules/frontmatter-standard.md` (@import 됨) 가 정본

### Academic Citations (CMDS Zotero)
- 원고의 인용은 Better BibTeX 인용 키로 쓴다: `[@citekey]`, 쪽수 `[@citekey, p. 3]`, 여러 문헌 `[@a; @b]`. 키를 추측하거나 APA 문자열을 손으로 쓰지 않는다. 키는 Zotero 색인(CMDS Zotero 설정의 *Index path*)에서 확인한다.
- `[[@citekey]]`는 문헌 노트(`@citekey.md`)로 가는 위키링크다. 그래프와 백링크에는 남지만 쪽수를 붙일 수 없다. 쪽수가 필요한 인용은 항상 `[@`로 쓴다.
- 노트 끝의 참고문헌은 CMDS Zotero가 관리하는 블록(`<!-- cmds-zotero-references… -->` 표식 사이)이다. 블록 안은 손대지 않고 *Insert or update references section*으로 갱신한다.
- Word로 넘길 때는 CMDS Zotero의 Word kit(인용이 Zotero 필드로 남는다)을 쓴다. 내보내기 산출물은 볼트 밖에 둔다(file-creation-rules). 사용법 정본: [[Zotero 연동 사용법]].

### Note Templates
Templates are located in `90. Settings/91. Templates/`
Key templates include:
- [[Template_00. Basic Note]] - Basic note structure
- [[Template_01. Daily Note]] - Daily journal
- [[Template_05. Meeting Minutes]] - Meeting notes
- [[Template_20. Research Note]] - Research documentation
- [[Template_51. People]] - People profiles
- [[Template_80. AI Summary]] - AI-generated summaries
- [[Template_90. CMDS MOC]] - Map of Content

### Mermaid Diagrams
`.claude/rules/mermaid-rules.md` (@import 됨) 가 정본 — 라벨 큰따옴표, `[/` 시작 금지, 엣지 라벨 따옴표.

## Key Integration Points

### Main Hub Notes
- [[🏛 CMDS Head Quarter]] - Central navigation hub with 9 categories
- [[🏛 CMDS Guide]] - Properties standardization and operational guidelines

### AI Integration
- ChatGPT custom GPTs linked in CMDS Head Quarter
- Claude integration via Claude Code directory
- Agent settings: `90. Settings/94. Agent Settings/claude/` 원본 → `.claude/{agents,commands,hooks,rules,skills}` symlink · `codex/`·`agents/` 원본 → `.codex/{commands,hooks,agents}`·`.agents/skills` symlink (§ Claude Settings Sync 참조)

### Automation
- n8n workflows for automation
- Obsidian Webhook integration
- Various API integrations (OpenAI, Anthropic, Google)

## Obsidian CLI (v1.12+)

> **📖 Full Reference**: [[Obsidian CLI]] | **📘 실전 가이드**: [[Obsidian CLI 사용 가이드 (CMDS)]]

Obsidian CLI는 터미널에서 Obsidian을 직접 제어하는 명령줄 인터페이스다. **Claude Code에서 `obsidian` 명령을 Bash 도구로 호출**해 Obsidian 네이티브 기능(검색·백링크·eval·플러그인 리로드)을 쓴다. 명령 목록과 CLI vs 직접 조작 가이드는 `obsidian-cli` 스킬과 [[Obsidian CLI 사용 가이드 (CMDS)]] 에 있다.

### 요구사항
- Obsidian 1.12+ (Early Access, Catalyst 필요)
- Settings → General → CLI 활성화
- Obsidian 앱 실행 중이어야 함

### Claude Code에서 사용 시 주의사항
- `obsidian` 명령은 Bash 도구로 호출
- 볼트 타겟팅: `obsidian vault=CMDSPACE_Local_MBP <command>`
- 파일 타겟팅: `file=<name>` (wikilink 방식) 또는 `path=<경로>` (볼트 루트 기준)
- 출력 복사: `--copy` 플래그
- `create template=` 은 core Templates 플러그인의 템플릿 폴더가 설정돼 있어야 동작한다 — 2026-10-30 기준 `.obsidian/templates.json` 이 없어(폴더 미지정) 사용자가 Settings → Templates 에서 `90. Settings/91. Templates` 를 지정하기 전까지 실패한다. Templater 기반 생성은 영향 없음.

## Vault Commands

### Note Creation with Proper Metadata
```bash
cat > "00. Inbox/$(date +%Y-%m-%d)-new-note.md" << EOF
---
type: note
aliases: []
description: ""
author:
  - "[[구요한]]"
date created: $(date +%Y-%m-%d)
date modified: $(date +%Y-%m-%d)
tags: []
CMDS:
index:
status:
---

# Title

EOF
```

### Vault Analysis Commands
```bash
find . -name "*.md" -type f | wc -l

grep -L "^type:" **/*.md 2>/dev/null | head -20

grep -h "^type:" **/*.md | sort | uniq -c | sort -rn

find . -name "*.md" -mtime -7 -type f | head -20
```

<!-- DYNAMIC: 아래 내용은 주기적으로 갱신됩니다. 검증이 필요할 수 있습니다. -->

## Critical Workflow Rules

1. **Code Output Lifecycle**: 볼트에서 시작한 경량 코드는 초기 `00. Inbox/03. AI Agent/{environment subfolder}/`, 기존 DEV 작업은 해당 프로젝트. 완료 JSON/PY는 [[90. Settings/94. Agent Settings/claude/rules/file-creation-rules|file-creation-rules]]의 Completed Artifact Closeout에 따라 외부 보관하고 기획·결과·경로·재개 방법은 메인 MD에 남긴다.
2. **Required Properties**: Every note needs 7 fields: type, aliases, **description** (English, LLM hint), author, date created, date modified, tags
3. **Properties v2.0 Standards**:
	- Dates: ISO 8601 (YYYY-MM-DD)
	- Author: `[[구요한]]` wikilink format
	- Status: Use standard 5 values only
	- CamelCase: myRate, totalPage (⚠️ `rating` 사용 금지 → 반드시 `myRate`)
	- **description**: English only, 1-2 sentences, skill-description style (what + when to reference)
4. **CMDS Hierarchy**: 🏛 (top) → 📖 (100-900) → 📚 (N01-N99) → no icon (details)
5. **Vault Scale**: 10,000+ notes with established patterns - respect existing conventions

## Key Obsidian Plugins

설치 156 / 런타임 활성 약 70 (2026-10-30 실측). Lazy Plugin Loader(`lazy-plugins`)가 단계 로드하므로 `.obsidian/community-plugins.json`(19개)은 즉시 시작분만이다. 활성 수 재측정: `obsidian vault=CMDSPACE_Local_MBP eval code="Object.keys(app.plugins.plugins).length"`. 에이전트가 기대어도 되는 플러그인:
- **Dataview** · **Templater** · **Periodic Notes** · **Calendar**: 쿼리·템플릿·데일리 노트 (`90. Settings/91. Templates/`, `10. CMDS Process/15. Periodic/`)
- **Advanced URI** · **Notebook Navigator**: 볼트 간 `obsidian://advanced-uri` 링크(wikilink-rules §6)·탐색
- **Bases 계열** (`lovely-bases`·`achmage-bases-look`): 데일리 보드·Note-taking (Live) 뷰 보조
- **cmds-pele-vault**: 볼트 안 Mermaid 를 Pele 로 렌더 (mermaid-rules Pele 규칙)
- **Excalidraw**: 시각 사고·다이어그램 (lazy short 로드)
- 설치돼 있지만 비활성(lazy disabled): Copilot, Smart Connections, Excalibrain, Chronology — 문서에서 "주요 플러그인"으로 부르지 않는다
