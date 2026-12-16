---
type: documentation
aliases:
  - Claude Code Guide
  - CC System File
description: "Claude Code specific technical implementation guide. Defines file creation/editing rules, YAML/Markdown indentation rules, vault commands, and code output paths. Reference when Claude Code is writing or modifying code in the CMDS vault."
author:
  - "[[구요한]]"
date created: 2025-09-27T17:53
date modified: 2026-12-16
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
token-estimate: 15000
CMDS: "[[📚 501 Obsidian]]"
index: "[[🏛 CMDS Head Quarter]]"
version: "4.18"
status: completed
changelog:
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
> **🔄 Last Updated: 2026-12-16** | Backup: `40. Docs/47. CMDS Docs/cmds-system-files/CLAUDE_backup.md` | GitHub: [cmds-system-files](https://github.com/johnfkoo951/cmds-system-files) (코드 히스토리, 자동 배포 아님) | Web: [system.cmdspace.work](https://system.cmdspace.work) (Vercel `cmds-system-files-v2`)

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **📌 Related System Files (9 System Files)** — audience 별 그룹. **자동 로드는 CLAUDE.md 와 CMDS.md 뿐**이고, 나머지는 작업이 닿을 때 명시 Read 한다 (2026-10-06 컨텍스트 다이어트 — `@` import 를 빼서 세션 시작 컨텍스트 약 22K 절감, 실측 111K → 89K).
>
> **🤖 LLM Coding Agents**:
> - [[CLAUDE.md]] — Claude Code specific (precedence: 1, 이 파일)
> - [[AGENTS.md]] — Codex, Cursor, Windsurf 용 (precedence: 2 · Claude 에 필요한 규칙은 아래 § On-Demand System Files 로 이전함)
>
> **🧪 Vendor-Specific Agent**:
> - [[ANTIGRAVITY.md]] — Google Gemini / Antigravity IDE 전용 (precedence: 3)
>
> **📚 Context & Standards** (referenced by all agents):
> - @CMDS.md → [[CMDS.md]] — System philosophy & user context (precedence: 4 · 유일하게 자동 로드)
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

## 💻 Working Environments

This vault is accessed from two different Mac environments:

### Primary Environment (MacBook Pro) ✅
**Base Path**: `/Users/yohankoo/Local Obsidian_MBP/CMDSPACE_Local_MBP`

**System**: MacBook Pro (14-inch)
**Status**: Primary (Most Frequently Used)
**Usage**: Main development and knowledge management workstation

### Secondary Environment (Mac Studio)
**Base Path**: `/Users/yohankoo/Obsidian_Local/CMDSPACE_Studio_Local_Org`

**System**: Mac Studio
**Status**: Secondary
**Usage**: Desktop workstation for heavy processing tasks

### Vault Sync
- Two machines are synced via **Obsidian Sync** (official Obsidian cloud server)
- The vault structure and all files/subfolders remain identical across both environments
- Sync is automatic and continuous — changes on one machine propagate to the other

### Claude Settings Sync (Symlink Strategy) — 결정 로그 (2026-04-14)

Obsidian Sync 는 dotfile (`.claude/`) 을 동기화하지 않는다. **결정**: `90. Settings/94. Agent Settings/claude/` 를 **원본** 으로 두고, 각 Mac 의 `.claude/` 하위 5개 폴더 (`agents`/`commands`/`hooks`/`rules`/`skills`) 를 상대 경로 symlink 로 연결한다. `settings.json`·`settings.local.json`·`sessions/` 는 머신 로컬 전용 (symlink 안 함). 트리 구조·이유·새 Mac 수동 설정법은 `.claude/rules/directory-structure.md` 의 "Symbolic Link" 섹션이 정본.

**user-scope 추가 (2026-09-21)**: `~/.claude/agents` 도 같은 볼트 폴더로 symlink 한다. project-scope(`<vault>/.claude/`)와 user-scope(`~/.claude/`)는 **별개 계층**이고 Claude Code 가 양쪽을 모두 읽는다 — 볼트 밖(`/DEV/` 등)에서도 써야 하는 9Yohan 에이전트가 user-scope 일반 폴더에 있어 Sync·git 어디에도 안 들어가던 문제를 이렇게 닫았다. 절차는 정본 참조.

**`.codex`·`.agents` 추가 (2026-12-12)**: 같은 방식으로 `.codex/{commands,hooks,agents}`·`.codex/README.md`·`.agents/skills` 를 `90. Settings/94. Agent Settings/codex/`·`agents/` 로 옮기고 링크로 이었다. `.codex/config.toml`·`.codex/hooks.json`·`.gemini/settings.json` 은 머신에 실제 파일로 두고 원본을 `94. Agent Settings/local-files/` 에 둔다. Codex 훅(`.codex/hooks/post-write.sh`)은 Claude 훅과 같은 재색인 큐에 표를 넣으며, 머신마다 Codex `/hooks` 에서 신뢰해야 돌고, `hooks.json` 이 바뀌면 다시 신뢰해야 한다.

**주의**: Obsidian Sync 가 symlink 자체를 실체 폴더로 복제해버리는 경우가 있다. 새 Mac 에서 처음 볼트를 받으면 `.claude/`·`.codex/`·`.agents/` 가 일반 폴더일 수 있으니, **각 Mac 마다** `bash "90. Settings/94. Agent Settings/setup-agent-links.sh"` 로 링크를 다시 건다 (`--check` 는 점검만. 아무것도 지우지 않고 실제 폴더는 `*_backup-<시각>` 으로 옮긴다).

### 📦 System Files Deployment (system.cmdspace.work)

**9 system files 중 공개 가능한 6개(CLAUDE, AGENTS, CMDS, HQ, Guide, DESIGN)** 만 `system.cmdspace.work` 에 배포한다. 나머지 3개(ANTIGRAVITY = Gemini 전용, BRAIN/BRAIN_PROMPT = Gobi 페르소나 전용)는 vendor·product 특화라 외부 배포 대상에서 제외한다. 배포 소스는 `/Users/yohankoo/DEV/cmds-system-files/`(Vercel `cmds-system-files-v2`, GitHub `johnfkoo951/cmds-system-files`, 단독 관리)이고 매크로 버전은 그 `CHANGELOG.md` 최상단, 파일별 마이크로 버전은 각 frontmatter `version:` 이다(2-layer).

> **⚠️ 누락 방지 룰 #1 (8 destinations)**: 시스템 파일 수정 후 ① 백업 ② 공유(sanitized) ③ DEV + ZIP ④ GitHub push(+ 매크로 버전업이면 태그·Release) ⑤ Vercel deploy 와 위성 ⑥ cmds-vault frontmatter ⑦ CMDS_LLM_Wiki 의존성 ⑧ cmds-llm-wiki 스타터킷 버전 일치(main·최신 태그·Latest Release) 를 모두 갱신하거나 no-op 를 확인한다. ② 를 빼먹으면 외부 공유본이 stale 해진다(2026-04-30 ~ 05-03 사고).
> **⚠️ 누락 방지 룰 #2 (Sequencing)**: ⑤ `vercel deploy` 는 그 순간의 DEV 스냅샷을 배포한다. CHANGELOG·HTML·README 변경은 ⑤ 전에 끝내고, 뒤에 바꿨으면 재배포한다(2026-05-04 사고). GitHub 자동 배포는 없다.
> **⚠️ 누락 방지 룰 #3 (웹·README 수치)**: `index.html`·`docs/index.html`·`README.md` 의 버전 라벨과 수치(rules·subcategories·commands)는 하드코딩이라 매크로 버전업마다 sweep 한다(2026-10-30 감사: README 가 v4.9.0·8 rules·91 subcategories 로 다섯 달 정체). <!-- version-audit: ignore -->

**실행 정본은 스크립트 하나다** (2026-10-30, 세 곳에 갈라져 있던 bash 블록 통합):

```bash
bash "90. Settings/94. Agent Settings/claude/scripts/sync-system-files.sh" --check                 # 게이트 + 8-way 드리프트 보고만
bash "90. Settings/94. Agent Settings/claude/scripts/sync-system-files.sh"                         # ① ② ③
bash "90. Settings/94. Agent Settings/claude/scripts/sync-system-files.sh" --push --deploy --notes FILE   # + ④ ⑤ (Release notes 파일 필수)
```

절차·배포 스택·위성 ⑥~⑧·새 Mac 권한은 [[CMDS 시스템 파일 배포 절차]] (2026-10-30 에 이 절에서 이관), 8-way fan-out 자동화는 `system-docs-updater` 스킬, 정례 점검은 `bash "90. Settings/94. Agent Settings/claude/scripts/instruction-layer-check.sh"`.

### Important Notes:
- All relative paths in this document (e.g., `00. Inbox/03. AI Agent/`) are relative to the base path above
- When switching between environments, Claude Code will automatically use the appropriate base path
- AI coding outputs are separated by environment subfolder (`03-1` ~ `03-9`) to track which machine/agent created each file. Lanes: 03-1/03-2 = Claude Code, 03-3/03-4 = OpenClaw, 03-5/03-6 = Codex, 03-7/03-8 = Antigravity (Google), 03-9 = Grok Bot (MBP only) — odd = MBP, even = Studio.

## 🛰 Companion Vaults — 7 Other Vaults Beyond Mothership

This mothership vault has **7 companion vaults** — separate Obsidian vaults with specialized purposes, classified by *governance* (who has authoring authority) and *purpose*. Not part of Obsidian Sync; each has its own git repo (or external sync).

> **Canonical reference**: `CMDS_LLM_Wiki` 의 [Multi-Vault Architecture](obsidian://open?vault=CMDS_LLM_Wiki&file=20.%20Wiki%2F23.%20Guides%2FMulti-Vault%20Architecture) 가이드가 모든 vault 의 멤버·합의 모델·workflow 의 single source of truth. 이 섹션은 mothership 측 요약.

### Vault Inventory by Governance (2026-04-30)

| Type                       | Vault                | Path                                                | 멤버                             | Purpose                             |
| -------------------------- | -------------------- | --------------------------------------------------- | ------------------------------ | ----------------------------------- |
| 🌍 **Mothership**          | `CMDSPACE_Local_MBP` | (this vault)                                        | 구요한 (Solo)                     | 마더십 — 모든 작업의 substrate              |
| 🛰 **Compiled Satellite**  | `CMDS_LLM_Wiki`      | `/Users/yohankoo/Local Obsidian_MBP/CMDS_LLM_Wiki`  | 구요한 + LLM                      | 학습·연구·정리된 지식 (Karpathy LLM Wiki 패턴) |
| 🎬 **Production Satellite** | `CMDS_Production`   | `/Users/yohankoo/Local Obsidian_MBP/CMDS_Production` | 구요한 + LLM                     | 영상·이미지 작품의 제작 기록 (2026-12-10 생성) |
| 🤖 **Personal Product**    | `CMDS_Gobi`          | `/Users/yohankoo/Local Obsidian_MBP/CMDS_Gobi`      | 구요한 (Solo)                     | 고비 스페이스 / 고비 데스크탑 개인 사용             |
| 🤝 **Pair Collaboration**  | `CMDS_JoonLab`       | `/Users/yohankoo/Local Obsidian_MBP/CMDS_JoonLab`   | 구요한 + 박준                       | 교육·강의·컨설팅·코칭                        |
| 🤝 **Pair Collaboration**  | `CMDSPACE_Admin`     | `/Users/yohankoo/Local Obsidian_MBP/CMDSPACE_Admin` | 구요한 + 이태극                      | 커맨드스페이스 운영 총괄                       |
| 👥 **Team Collaboration**  | `GOBI`               | `/Users/yohankoo/Local Obsidian_MBP/GOBI`           | 5인 (구요한·이태극·김진영·강민석·Greg Moon) | 커맨드스페이스 × 고비 팀                      |
| 📤 **Public Distribution** | `cmds-vault`         | `/Users/yohankoo/Local Obsidian_MBP/cmds-vault`     | 구요한 → 외부                       | CMDS 스타터킷 (외부 사용자 배포)               |

→ 멤버 매핑은 위 표의 멤버 열이 정본: 구요한 = 8 vault 모두 · 박준 = *JoonLab 만* · 이태극 = *Admin + GOBI 2 vault* · 김진영/강민석/Greg = GOBI · 외부 사용자 = cmds-vault. 다른 사람의 콘텐츠가 *섞이지 않도록* governance 분리.

### Registered Satellites (Karpathy 의미의 satellite — LLM 협업)

| Satellite | Purpose | Entry Point |
|-----------|---------|-------------|
| `CMDS_LLM_Wiki` | Karpathy LLM Wiki pattern (3-Layer: Raw Sources / Wiki / Schema). LLM ingests external sources and compiles persistent wiki. | [[🛰 CMDS_LLM_Wiki Satellite Vault]] |
| `CMDS_Production` | 영상·이미지 제작 위성 (2026-12-10). 작품·시리즈·시나리오 판·씬·샷·캐릭터와 시점별 상태·등장 기록·연출 어휘·레퍼런스와 오마주·권리·납품을 관리. 미디어 원본은 볼트 밖(DEV·NAS·Eagle·Higgsfield). git 원격은 사무실 NAS(대외유의 자료 때문에 GitHub 미사용). | [🎬 CMDS Production Home](obsidian://advanced-uri?vault=CMDS_Production&filepath=%F0%9F%8E%AC%20CMDS%20Production%20Home.md) |

**세 볼트의 역할 분담** (복사본이 아니라 분업): 🌍 mothership = **왜**(기획·결정·에세이·내재화한 이론), 🛰 `CMDS_LLM_Wiki` = **무엇이 알려져 있는가**(출처 있는 외부 지식의 컴파일), 🎬 `CMDS_Production` = **무엇을 어떻게 만들었는가**(작품별 제작 기록).
- **새 영상·이미지 작품은 제작 볼트에서 Work 로 시작한다** (2026-12-11 사용자 결정). 모선에는 DEV 추적 노트와 영상 인덱스 행만 두고 추적 노트 상단에 Work 링크를 적는다. 이식했지만 인계 전인 작품(STEPI 등)은 모선이 작업 정본이고, 고친 뒤 제작 볼트 스냅샷을 갱신한다. 절차: `.claude/rules/video-project-workflow.md` § 제작 볼트 연동. 터미널 `prod`.
- 제작 위성의 설계 정본은 mothership `70. Outputs/74. Projects/CMDS Creative Harness/07 CMDS_Production 스키마/` 다. 스키마를 바꾸려면 이 기획서를 먼저 고치고 제작 볼트에 반영한다. 운영 규칙은 제작 볼트의 CLAUDE.md = AGENTS.md.
- 링크 방향: 제작 → mothership 은 `mainVaultRelated:`·`mainVaultCmds:`, 제작 → 위키는 `wikiVaultRelated:`. mothership → 제작 frontmatter 키(`productionVaultRelated`)는 wikilink-rules 개정 전까지 쓰지 않고 본문 advanced-uri 링크(`vault=CMDS_Production`)만 쓴다. 위키 → 제작 키는 두지 않는다.
- 제작 교훈은 일반화한 형태로만 위키 `00. Inbox/04. Clippings/` 에 인계 후보로 넘어가 위키 `/ingest` 를 거친다. 미공개 작품의 대본·캐릭터 설정·실존 인물 정보는 위키나 공동 작성자가 있는 companion 볼트로 옮기지 않는다.

### Cross-Vault Reference Convention

Obsidian does not support direct wikilinks between vaults. Use the following:

**Frontmatter 상호참조 (2026-08-27 표준 — 정본: `.claude/rules/wikilink-rules.md` §6)**: 볼트 간 링크는 **advanced-uri 마크다운 링크**가 표준. 방향별 필드 — mothership 노트 → 위키 페이지는 `wikiVaultRelated:`, 위키 페이지 → mothership 노트는 `mainVaultRelated:`.

```yaml
# Mothership 노트에서 위키 페이지 참조
wikiVaultRelated:
  - "[LLM Wiki: Epistemic Infrastructure](obsidian://advanced-uri?vault=CMDS_LLM_Wiki&filepath=20.%20Wiki%2F21.%20Concepts%2FEpistemic%20Infrastructure.md)"
# 그 외 companion vault 는 기존 관례 유지
source-vault: CMDS_LLM_Wiki   # 또는 CMDS_Production, CMDS_JoonLab, CMDS_Gobi, GOBI, CMDSPACE_Admin, cmds-vault
related:
  - "[[🛰 CMDS_LLM_Wiki Satellite Vault]]"  # always link the entry point
```

> **폴백**: advanced-uri 는 *대상 볼트에* `obsidian-advanced-uri` 플러그인이 있어야 동작. 플러그인이 없는 볼트를 가리킬 때는 기본형 `obsidian://open?vault=...&file={path}` 사용 (액션 `open` · 파라미터 `file=` · `.md` 는 선택). 액션 이름은 `adv-uri`·`advanced-uri` 둘 다 정상, filepath 는 URL 인코딩 필수 — 상세는 wikilink-rules.md §6.
>
> **기기별 볼트 이름**: `vault=` 는 링크를 여는 기기의 볼트 이름 — 맥 `CMDSPACE_Local_MBP`, 폰(iOS) `CMDSPACE_iOS(Sync%20updated)`. 폰에서도 `open`·`adv-uri`·`advanced-uri` 모두 열림 (2026-10-25 확인).

```markdown
# Body text (companion vault pages — advanced-uri 권장, 가벼운 언급은 텍스트 참조 허용)
[Multi-Vault Architecture](obsidian://advanced-uri?vault=CMDS_LLM_Wiki&filepath=20.%20Wiki%2F23.%20Guides%2FMulti-Vault%20Architecture.md)

# 또는 텍스트 참조
→ LLM Wiki: Multi-Vault Architecture
→ JoonLab: 강의 자료 / 2026-04-15 LG 임원 교육
→ GOBI: 제품 PRD / 2026-04 마케팅
```

**To reference this vault from any companion:**

Companion 노트는 `source-vault: CMDSPACE_Local_MBP` + `mainVaultRelated:` (advanced-uri, `vault=CMDSPACE_Local_MBP`) 사용. 플러그인 없는 환경은 `obsidian://open?vault=CMDSPACE_Local_MBP&file=...` 폴백.

### When to Work in Which Vault — Governance 우선 결정 트리

```
새 자료가 생겼다 → 누가 합의 권한 가짐?
├─ 나 혼자 → 무엇을 위함?
│   ├─ 일상 PKM → 🌍 mothership (here)
│   ├─ 학습·연구·정리 (LLM compile) → 🛰 CMDS_LLM_Wiki
│   ├─ 영상·이미지 제작 기록 (작품·시리즈·캐릭터·연출) → 🎬 CMDS_Production
│   ├─ 고비 제품 개인 사용 → 🤖 CMDS_Gobi
│   └─ 임시·미분류 → mothership/00. Inbox
├─ 나 + 박준 → 🤝 CMDS_JoonLab
├─ 나 + 이태극 (운영) → 🤝 CMDSPACE_Admin
├─ 5인 팀 (Gobi) → 👥 GOBI
└─ 외부 배포 → 📤 cmds-vault
```

**핵심 원칙** ([Multi-Vault Architecture](obsidian://open?vault=CMDS_LLM_Wiki&file=20.%20Wiki%2F23.%20Guides%2FMulti-Vault%20Architecture) § 1 — 5 Forces):
1. **주저자 분리** — 사람 vs LLM, 개인 vs 협업 (Contamination Mitigation)
2. **합의 모델 분리** — Solo / Pair / Team / Public 의 git/sync 충돌 방식이 다름
3. **수명 분리** — Permanent vs Project-bound vs Time-boxed
4. **도구 분리** — vault 별 plugin / hook / `.claude/` 다를 수 있음
5. **검색 인덱스 분리** — qmd collection 단위로 분리 가능

**Anti-pattern**: 다음은 새 vault 만들지 말 것:
- 단순 카테고리 분리 (mothership 의 9 categories 로 충분)
- 임시 프로젝트 (00. Inbox 또는 mothership 의 project 폴더)
- 혼자 쓰는 새 도메인 (mothership 의 새 subcategory 로 처리)

### 이론·프레임워크(학술 지식) 배치 — 2층 규칙 (2026-08-25 확정)

트리의 "학습·연구·정리 (LLM compile) → 🛰 CMDS_LLM_Wiki" 는 *LLM 이 컴파일하는 레퍼런스* 에 한정된다. 학자들의 theory / framework / model 을 다룰 때의 판단 기준은 **주제가 아니라 주저자와 이해의 깊이** (Force 1 주저자 분리의 적용):

| 층 | 볼트 | 성격 | 홈 |
|----|------|------|-----|
| **내재화 층** | 🌍 mothership | 직접 공부하며 자기 언어로 쓰는 이론 노트 — 본인 해석, 강의·컨설팅 연결, 비판 | 📖 200 Literature (📚 201 Concepts / 202 Frameworks / 203 Models / 204 Theories · 해석은 📚 220 Personal Insights). 물리 폴더 `30. Permanent Notes/`, 분류는 `CMDS:` frontmatter |
| **레퍼런스 층** | 🛰 CMDS_LLM_Wiki | LLM 이 컴파일한 넓은 커버리지 — 논문 원문 ingest (Raw Sources), 이론 간 cross-reference, "찾아보는" 지식 | 10. Raw Sources → 20. Wiki |

- 워크플로: 내재화 층은 `/connect`(용어·관심 stub) → `/merge`(N 소스 → 1 Literature 노트). 레퍼런스 층은 satellite 의 `/ingest`.
- 두 층은 복사본이 아니라 역할 분담 — mothership 노트는 `wikiVaultRelated:` (advanced-uri 링크, wikilink-rules.md §6)로 위키를 가리키고, 위키 페이지는 `mainVaultRelated:` 로 역참조. 본문 산문의 가벼운 언급은 `→ LLM Wiki: {page}` 텍스트 참조 허용.
- 예시 패턴: "학습 이론 30개 훑어 정리" = 위키 컴파일 → 그중 강의 척추가 되는 이론만 mothership 에서 본인 노트로 재작성.

→ 위키 측 정본: [Multi-Vault Architecture](obsidian://open?vault=CMDS_LLM_Wiki&file=20.%20Wiki%2F23.%20Guides%2FMulti-Vault%20Architecture) § 3 Type B "이론·프레임워크 배치" · [Wiki Vault as Learning Outpost](obsidian://open?vault=CMDS_LLM_Wiki&file=20.%20Wiki%2F21.%20Concepts%2FWiki%20Vault%20as%20Learning%20Outpost)

### Canonical Guide References (LLM Wiki 측 가이드)

새 vault 결정·운영·검색 인프라·인덱싱·임베딩 관리는 모두 satellite `CMDS_LLM_Wiki` 의 가이드를 *single source of truth* 로 참조한다. mothership 에서는 이 가이드들로 링크하고, 자세한 내용은 satellite 측에서 유지·갱신.

| 주제 | Canonical Guide | 위치 |
|------|----------------|------|
| Vault 운영·결정·governance | [Multi-Vault Architecture](obsidian://open?vault=CMDS_LLM_Wiki&file=20.%20Wiki%2F23.%20Guides%2FMulti-Vault%20Architecture) | LLM Wiki |
| 검색 방법 5 종 종합 비교 (master) | [Wiki Search Methods Comparison](obsidian://open?vault=CMDS_LLM_Wiki&file=20.%20Wiki%2F23.%20Guides%2FWiki%20Search%20Methods%20Comparison) | LLM Wiki |
| BM25 (어휘 검색) | [BM25 Search (qmd lex)](obsidian://open?vault=CMDS_LLM_Wiki&file=20.%20Wiki%2F23.%20Guides%2FBM25%20Search%20%28qmd%20lex%29) | LLM Wiki/23. Guides |
| Vector (의미 검색) | [Vector Search (qmd vec)](obsidian://open?vault=CMDS_LLM_Wiki&file=20.%20Wiki%2F23.%20Guides%2FVector%20Search%20%28qmd%20vec%29) | LLM Wiki/23. Guides |
| HyDE (가설 답변 검색) | [HyDE Search (qmd hyde)](obsidian://open?vault=CMDS_LLM_Wiki&file=20.%20Wiki%2F23.%20Guides%2FHyDE%20Search%20%28qmd%20hyde%29) | LLM Wiki/23. Guides |
| Grep (정규식·분포) | [Grep Search](obsidian://open?vault=CMDS_LLM_Wiki&file=20.%20Wiki%2F23.%20Guides%2FGrep%20Search) | LLM Wiki/23. Guides |
| Graphify (구조·커뮤니티) | [Graphify Knowledge Graph](obsidian://open?vault=CMDS_LLM_Wiki&file=20.%20Wiki%2F23.%20Guides%2FGraphify%20Knowledge%20Graph) | LLM Wiki/23. Guides |
| 인덱싱·로컬 임베딩 운영 (qmd, GGUF, hook) | [Wiki Indexing and Embedding Maintenance](obsidian://open?vault=CMDS_LLM_Wiki&file=20.%20Wiki%2F23.%20Guides%2FWiki%20Indexing%20and%20Embedding%20Maintenance) | LLM Wiki |
| RAG / VectorDB / GraphDB 산업 매크로 | [Search Technology Landscape](obsidian://open?vault=CMDS_LLM_Wiki&file=20.%20Wiki%2F23.%20Guides%2FSearch%20Technology%20Landscape) | LLM Wiki |
| LLM Wiki 토큰 절감 전략 | [LLM Wiki Token Optimization Strategies](obsidian://open?vault=CMDS_LLM_Wiki&file=20.%20Wiki%2F23.%20Guides%2FLLM%20Wiki%20Token%20Optimization%20Strategies) | LLM Wiki |

→ Mothership 의 system files 는 *철학·전체 정책*, satellite 의 가이드는 *실행 디테일*. 갱신 권한은 satellite 측에 있음. 이 mothership 섹션은 *주기적으로 satellite 가이드 와 정합성 확인* 필요.

### Cross-Vault Query from Mothership

메인 볼트 세션에서도 **`CMDS_LLM_Wiki` 볼트의 컴파일된 지식을 바로 검색/인용 가능**하다. Obsidian wikilink는 볼트 경계를 넘지 못하지만, qmd MCP는 user-scope로 등록되어 cwd 무관하게 satellite vault를 인덱싱한다.

**가능한 것**:

```
✅ qmd로 LLM Wiki 검색 (자동 — cwd 무관)
   mcp__qmd__query(searches=[{type:"vec", query:"..."}])

✅ Grep/Read에 명시 path
   Grep(pattern="...", path="/Users/yohankoo/Local Obsidian_MBP/CMDS_LLM_Wiki")
   Read(file_path="/Users/yohankoo/Local Obsidian_MBP/CMDS_LLM_Wiki/20. Wiki/...")
```

**불가능한 것**:

```
❌ LLM Wiki 측 /query 커맨드 — index.md를 cwd 기준으로 읽으므로 satellite 세션 전용
   (mothership 세션의 /query 는 qmd 기반 cross-vault 커맨드라 여기서도 동작 — § CMDS Process Command Suite)
❌ cwd만 믿는 기본 Grep — path 명시 안 하면 메인 볼트만 스캔
❌ [[LLM Wiki 페이지]] 직접 wikilink — 볼트 경계 넘지 못함
```

**메커니즘**:
- qmd config: `~/.config/qmd/index.yml` — absolute path로 `CMDS_LLM_Wiki/20. Wiki` 등 하드코딩
- qmd MCP: `~/.claude.json` user-scope 등록 (모든 Claude Code 세션에서 사용 가능)
- qmd 인덱스 DB: `~/.cache/qmd/index.sqlite` (cwd 독립)

**기본 동작 (Default Trigger)**: 사용자 질문/작성 주제가 아래 카테고리에 닿으면 **답변 전에 `mcp__qmd__query` 를 먼저 한 번 돌린다** — 사용자가 명시적으로 "wiki 검색해줘"라고 안 해도 default behavior. LLM Wiki는 컴파일된 cross-reference 와 관련 개념 묶음을 이미 보유하고 있어서, Grep 만으로는 구조적 연결을 놓친다.

**qmd 트리거 카테고리**:
- LLM/AI 아키텍처 개념 (RAG, Compiled Wiki, Context Engineering, Persistent Knowledge Base 등)
- 멀티에이전트 패턴 (Orchestrator-Subagent, Agent Teams, Shared State, Message Bus, Generator-Verifier)
- Karpathy / kepano / Anthropic 등 wiki 에 등록된 entity 가 등장하는 토픽
- Knowledge Management 이론 (Memex, Zettelkasten 의 LLM 시대 변용, Ingest-Query-Lint Cycle 등)
- "내가 LLM Wiki 에 정리해뒀던 X" 같은 사용자의 self-reference

**도구 선택 규칙**:

| 상황 | 도구 | 이유 |
|------|------|------|
| 정확한 파일명/제목 안다 | `Grep` + path 명시 | 빠르고 결정적 |
| 추상 쿼리 / 의미 검색 / 관련 개념 묶음 | `mcp__qmd__query` (vec/hyde) | cross-reference 자동 surfacing |
| 키워드는 명확하지만 어디 있는지 모름 | qmd `lex` 먼저, fallback 으로 Grep | 키워드 매칭 + 의미 보강 |
| 답변 풍부하게 / 관점 다층화 | qmd `vec` 또는 `hyde` (intent 명시) | "사용자가 묻지 않았지만 관련 있는 것" 발굴 |

**Anti-pattern (이번 세션의 실수)**: 정확한 제목(`RAG vs Compiled Wiki`)을 알아서 Grep + Read 로 직행했더니, 같은 주제에 묶여있던 `Shared State Pattern`, `Choosing Multi-Agent Patterns` 페이지를 놓침 → 팀 멀티 저자 시나리오에서 결정적인 통찰 누락. 정확한 페이지를 안다고 해서 qmd 를 건너뛰면 안 됨 — **확장 검색 (관련 개념 1-hop) 의 비용이 매우 낮다**.

**인용 표기**: 클릭 가능해야 하는 크로스-볼트 참조는 advanced-uri 마크다운 링크 (frontmatter 는 `wikiVaultRelated:`), 본문 산문의 가벼운 언급은 `→ LLM Wiki: {page name}` 텍스트 참조 (Obsidian wikilink 는 볼트 경계 못 넘음 — 형식 정본: wikilink-rules.md §6).

---

## CMDS Process Command Suite (2026-04-14+)

The mothership has 13 slash commands: 10 aligned with the **CMDS Process** (Connect → Merge → Develop → Share; table below) plus the periodic agent-note commands `/daily`·`/weekly` and the daily analysis command `/insight` (§ Periodic Agent Notes below). 개수와 층 구분의 정본은 [[CMDS 에이전트 시스템 원장]] § 마더십 슬래시 커맨드 13 (실측 표 — 숫자를 여기 하드코딩하지 않는다). They live in `90. Settings/94. Agent Settings/claude/commands/` (symlinked from `.claude/commands/`).

### Command Map

| Command | Type | Role | Key dialogs |
|---------|------|------|-------------|
| `/inbox` | Router | Scan 00. Inbox/ subfolders, AskUserQuestion to route to a stage command | scope + stage |
| `/connect` | Stage | Triage inbox → 100 Themes (interest/topic/variable/term). **Auto-classifies, auto-dedupes, auto-stubs.** | only at ambiguity |
| `/merge` | Stage | N inbox/Theme notes → 1 synthesized 200 Literature note. **Heaviest command, most dialogs.** | purpose, candidates, angle, draft review |
| `/develop` | Stage | Apply method/build artifact → 300-600 (code, prompts, specialty, curriculum). | artifact type, review |
| `/share` | Stage / Orchestrator | Auto-delegate to existing skills (`thebetter-writer`, `markdown-slides`, `tone-writer`, etc.) → 700-800 | format, tone (when needed) |
| `/lint` | Cross-cutting | Health check by stage scope (inbox/connect/merge/develop/share/files/storage/all — `files`=`storage` 파일 위생 인벤토리). **Read-only**, surfaces issues. | only if user asks for fix |
| `/query` | Cross-cutting | Search vault + LLM Wiki, synthesize answer, optionally file back into appropriate CMDS category (NOT a separate /queries folder). | wiki-worthy + classify |
| `/status` | Cross-cutting | One-screen vault stage snapshot + recommended next action. **Zero dialogs**, fast. | none |
| `/seeds` | Cross-cutting | 제목만 걸어둔 씨앗 노트를 씨앗/잔해/How-to 로 가르고 클러스터링 → 글감 제안 + 📚 101/102 허브 생성. **마더십 전용**. | 3분류 확인, 클러스터 승인 |
| `/harvest` | Cross-cutting | 7볼트 생태계를 가로질러 끊긴 쌍·이미 컴파일된 씨앗·위키 고아·개념 drift 수확. companion 볼트는 **읽기만**. | 적용 승인 |
| `/insight` | Cross-cutting | 최근 24h 생성·수정 노트를 해석 → 주제·패턴·공백·다음 글감 제안. 리포트 1개를 `03-1 … /insight/` 레인에 저장 (매일, `obs-ck` 스케줄). /daily 는 기록, /insight 는 해석. | none (quiet/7d 인자) |

### Decision Tree (When to Use Which)

```
세션 시작 / 뭐 할지 모름             → /status
방대한 inbox에서 시작                → /inbox → 라우팅
inbox 항목 빠르게 분류·등록          → /connect
여러 노트 합성해서 한 노트로         → /merge  (핵심 워크플로)
방법론 적용 / 코드·프롬프트 생성     → /develop
기존 합성 → 외부용 산출물            → /share
볼트에 질문 (자신의 글 + LLM Wiki)   → /query
제목만 걸어둔 씨앗 → 글감·허브        → /seeds   (월 1회)
볼트 생태계 전체 교차 수확           → /harvest (분기 1회)
어제 기록을 해석해 오늘 쓸 글감        → /insight  (매일)
위생 점검 (모순/orphan/stale)        → /lint {scope}
```

### Settled Design Decisions (record of intent)

- **Vocabulary**: stage commands use the user's own framework (CMDS Process) instead of LLM Wiki's `ingest/query/lint` triad. The LLM Wiki vocabulary stays satellite-side; mothership uses Connect/Merge/Develop/Share.
- **Inbox is router-only**: `/inbox` never writes; it only scans, summarizes, and uses `AskUserQuestion` to route. This matches the user's mental model of inbox as triage zone.
- **`/share` as orchestrator, not writer**: auto-delegates to existing skills (`thebetter-writer`, `markdown-slides`, `tone-writer`, `pptx-cmds`, `series-writer`, `cmds-sns-promo`, `course-designer`, `markdown-video`, `business-docs`, etc.). Never produces content directly. Routing map maintained in `share.md`.
- **`/query` results are NOT folder-isolated**: per user policy "내 모든 노트가 쿼리의 소재이고 결과이기 때문에 구분하지 않고 — CMDS 지식분류 체계에 따라 분류". Query results that survive the wiki-worthiness gate get classified into the appropriate CMDS category (220 Personal Insights, 210 Literature Reviews, 5XX Product, etc.) and saved to the correct physical folder (mostly `30. Permanent Notes/`).
- **Automation density per command**: `/connect` auto-pilots with minimal user input; `/merge` deliberately preserves multi-dialog because synthesis involves information loss; `/develop` and `/share` ask only at the type/format decision; `/lint` and `/status` are zero-dialog.
- **`AskUserQuestion` everywhere it's used**: stage commands use the MCP tool with multiSelect where applicable, max 4 options per question. Always include a "(Recommended)" first option based on context.
- **CMDS categorization is metadata, not folders**: there is no `100/`, `200/`, etc. physical folder. Notes live in the existing folder structure (`30. Permanent Notes/`, `60. Collections/`, etc.) and are categorized via `CMDS:` and `index:` frontmatter.
- **All commands honor pre-flight rules**: `frontmatter-standard.md`, `wikilink-rules.md`, `indentation-rules.md`, `file-creation-rules.md`. New v2 fields introduced: `mergePurpose`, `sourceNotes`, `wikiVaultRelated` (mothership→wiki, advanced-uri — 2026-08-27 `mainVaultRelated` 텍스트형 대체; `mainVaultRelated` 는 위키→mothership 역방향 전용으로 존치), `developSources`, `shareSourceNotes`, `shareFormat`, `sharePurpose`, `queryOrigin`, `querySources`.

### Typical Session Patterns

**Daily**: `/status` → `/inbox` → (`/connect` 또는 `/merge`) → 종료
**Weekly**: `/lint inbox` → 정리 후 `/merge {topic}` → `/share` (필요 시)
**프로젝트 작업**: `/query {topic}` → `/merge {topic}` → `/develop` 또는 `/share`
**시스템 점검 (월 1회)**: `/lint all` → `/refresh-context` (TBD)

### Periodic Agent Notes — /daily · /weekly (2026-08-17+)

CMDS Process 10종과 별개로, 시간 축 기록(데일리·위클리)은 에이전트가 작성한다. 사람 입력 영역은 데일리의 "사람 한 줄"·To Do·Log, 위클리의 "사람 결정 1줄" 뿐.

| Command | 주기 (OmniControl 잡) | 산출 |
|---------|----------------------|------|
| `/daily` | 매일 draft 21:23 (`daily-note`) + 어제 확정 04:53 (`daily-note-final`) | `10. CMDS Process/15. Periodic/Daily/YYYY-MM-DD.md` |
| `/weekly` | 매주 일 21:41 (`weekly-review`) | `10. CMDS Process/15. Periodic/Weekly/YYYY-Www.md` |
| `/insight` | 매일 1회 — Claude Code scheduled task `obs-ck` 가 호출 (OmniControl 잡 아님 · 수동 `/insight` 가능 · 정본 `.claude/commands/insight.md` § 자동화) | `00. Inbox/03. AI Agent/03-1. Claude Code (MBP)/insight/YYYY-MM-DD-insight.md` (Studio 는 `03-2.` 레인 · 소비형 triage 리포트 — 데일리 노트는 건드리지 않음) |

핵심 규칙:
- **하루의 경계는 04:00 (KST)** — 데일리 노트 D 는 D 04:00 → D+1 04:00 창을 다룬다. 자정 이후 새벽 작업은 전날 노트에 편입(finalize 모드가 처리). 파일명은 달력 날짜 유지.
- **하루 3단계**: skeleton(04:53, finalize 잡이 어제 확정 직후 오늘 뼈대 생성) → draft(21:23, 에이전트 섹션 채움) → final(다음날 04:53). 노트가 하루 시작부터 존재해야 사용자가 데일리 노트 본문의 `## Note-taking (Live)` 절(인라인 `base` 코드블록 2개 — 정본 `Template_01. Daily Note`; 67. Bases 에 별도 파일 없음)을 실시간으로 보고 사람 영역을 낮 동안 쓸 수 있다.
- **멱등성**: frontmatter `dailyStatus: pending → filled → final` 로 상태 관리. 노트가 이미 있으면 섹션 단위 패치만 — **템플릿 재삽입 절대 금지** (과거 이중 삽입 사고 7회). 사람 영역은 불변.
- **Bases 작성자 구분**: 데일리 노트의 `## Note-taking (Live)` 인라인 base(및 `60. Collections/67. Bases/데일리 보드(Daily Board) Base.base`)의 `authorKind` formula 가 `model:` frontmatter 로 노트를 👤 사람 / 🤖 Claude / 🤖 Codex / 🤖 Antigravity 로 나눠 보여준다. 에이전트가 노트를 만들 때 `model:` 을 빠뜨리면 사람 작성으로 오분류된다.
- **데일리 "스냅샷" 표** (md 카운트 4종, 오늘 생성 사람/기계 분리, 백업 상태, 타임존) 는 /weekly 가 diff 하는 원천 데이터.
- **에이전트 작성 노트는 `model:` + `effort:` frontmatter** 로 작성 모델을 기록 (`.claude/rules/frontmatter-standard.md` Optional Properties 참조).
- 정본: 수집 파이프라인·합성 규칙은 `.claude/commands/daily.md`, 노트 구조는 `90. Settings/91. Templates/Template_01. Daily Note.md` (본문의 `%%agent: ...%%` 지시 주석이 계약 — wikilink-rules §5).

---

## System Documentation Structure

This vault has **9 system files** that work together to provide complete guidance, organized by audience. (Detailed per-file blurbs live in the top "📌 Related System Files" blockquote; this is the compact reference matrix.)

| File | Audience | Focus | Precedence |
| ---- | -------- | ----- | :--------: |
| **CLAUDE.md** (this file) | Claude Code | **HOW** - Claude Code 기술 규칙, file ops, commands | 1 |
| **AGENTS.md** | Codex, Cursor, Windsurf | **HOW** - 타 AI coding agent 용 기술 규칙 | 2 |
| **ANTIGRAVITY.md** | Google Gemini / Antigravity IDE | **HOW (Gemini)** - Gemini 전용 행동 규칙·도구 매핑 | 3 |
| **CMDS.md** | All LLM assistants | **WHY & WHAT** - 시스템 철학·사용자 프로필·9 카테고리 | 4 |
| **🏛 CMDS Guide.md** | User + AI | **STANDARDS** - Properties v2, 템플릿, naming | 5 |
| **🏛 CMDS Head Quarter.md** | User + AI | **WHERE** - 87 서브카테고리 네비게이션 허브 | 6 |
| **BRAIN.md** | Gobi agent + 사람 | **WHO** - 구요한 brain profile (사람을 기술하는 grounding source) | 7 |
| **BRAIN_PROMPT.md** | Gobi agent | **HOW (Gobi)** - Rules of Engagement (BRAIN.md 사용 메타 지침) | 8 |
| **DESIGN.md** | All LLM agents producing visual artifacts | **HOW (Visual)** - v4.3 standards · Anti-Slop · Skill↔Surface mapping | 9 |

> BRAIN.md / BRAIN_PROMPT.md 는 *Claude Code · Gemini CLI 등 일반 LLM coding agent 의 컨텍스트로 들어가지 않음*. Gobi 앱이 외부에서 구요한 페르소나로 답할 때만 사용. 다른 system files 와 audience 가 다르다는 점이 핵심.

### On-Demand System Files (자동 로드 안 됨 — 트리거가 오면 Read)
2026-10-06 부터 CLAUDE.md 는 CMDS.md 만 `@` import 한다. 나머지는 아래 트리거에서 직접 읽는다. AGENTS.md 에만 있던 규칙 중 Claude 가 쓰는 3개는 여기로 옮겼다.

| 트리거 | 할 일 |
|--------|-------|
| 웹·PDF·슬라이드·이미지·영상·다이어그램 등 **시각 산출물** | 생성 전에 [[DESIGN.md]] 를 Read 하고 CI 토큰(`#134538`/`#E985A2`), SF Pro + Pretendard, Anti-AI-Slop 목록을 따른다 |
| **CMDS Process 커맨드 8종**(connect·merge·develop·share·inbox·lint·query·status) 추가·수정 | 세 진입점을 함께 고친다 — `90. Settings/94. Agent Settings/claude/commands/{op}.md`(정본, `.claude/commands` 는 symlink) · `.codex/commands/{op}.md` · `.agents/skills/{op}/SKILL.md`(이 둘도 2026-12-12 부터 `94. Agent Settings/codex/commands`·`agents/skills` 로 가는 symlink). 시작 시 `GIT_OPTIONAL_LOCKS=0 git rev-parse --show-toplevel` 로 저장소를 확인하고, 영향 경로만 `git status --short -- <paths>` / `git diff -- <paths>` 로 본다. symlink 경로 diff 만으로는 정본 변경을 놓치므로 실제 파일을 본다. 미추적 파일도 확인한다. 상세는 [[AGENTS.md]] § Cross-Agent Operation Map |
| **버전 이력이 있는 시스템 파일** 수정 후 | `date modified`·`Last Updated` 배너 날짜가 최신 changelog 항목 날짜보다 이르면 안 된다. 볼트 루트에서 `ruby "90. Settings/94. Agent Settings/claude/scripts/check-system-dates.rb" --require-history -- <파일들>` (exit 0 = 이상 없음, 1 = 검토 필요, 2 = 입력 오류) |
| **시스템 파일 수정·배포** (매크로 릴리스, 8-way 동기화) | [[CMDS 시스템 파일 배포 절차]] 를 Read 하고 `bash "90. Settings/94. Agent Settings/claude/scripts/sync-system-files.sh" --check` 로 게이트·드리프트를 먼저 본다 |
| **Obsidian CLI 명령 상세**(검색·eval·plugin:reload 등) | 전역 `~/.claude/CLAUDE.md` § Obsidian CLI · [[Obsidian CLI 사용 가이드 (CMDS)]] |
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

Obsidian CLI는 터미널에서 Obsidian을 직접 제어하는 명령줄 인터페이스다. **Claude Code에서 `obsidian` 명령을 Bash 도구로 호출**해 Obsidian 네이티브 기능(검색·백링크·eval·플러그인 리로드)을 쓴다. Quick Reference 표와 CLI vs 직접 조작 가이드는 전역 `~/.claude/CLAUDE.md` § Obsidian CLI 와 [[Obsidian CLI 사용 가이드 (CMDS)]] 에 있다(2026-10-30 컨텍스트 다이어트 2차로 여기서 이관).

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
