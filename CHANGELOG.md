---
type: documentation
aliases:
  - System Files Changelog
  - 시스템 파일 변경 로그
description: Central version history for the 6 publicly deployed CMDS system files (CLAUDE, AGENTS, CMDS, CMDS Guide, CMDS Head Quarter, DESIGN) — 9 total incl. 3 private. Tracks schema changes, architecture upgrades, and frontmatter standard evolution. Reference when auditing version lineage or planning migrations.
author:
  - "[[구요한]]"
date created: 2026-04-01T11:30
date modified: 2026-12-20
tags: [CMDS, system, changelog]
CMDS: "[[📚 501 Obsidian]]"
---

# CMDS System Files — Changelog

> 공개 배포되는 6개 시스템 파일(CLAUDE.md, AGENTS.md, CMDS.md, 🏛 CMDS Head Quarter, 🏛 CMDS Guide, + DESIGN.md)의 변경 이력을 추적합니다. 볼트 내부에는 추가로 3개 비공개 시스템 파일(ANTIGRAVITY.md, BRAIN.md, BRAIN_PROMPT.md)이 있어 비공개 3개 포함 총 9개로 운영되며, 이 3개는 vendor·product 전용이라 외부 배포 대상이 아닙니다.

## 📐 2-Layer Version System

이 changelog 는 **2-layer 버전 시스템**의 매크로 레이어:

| Layer | 단위 | 위치 | 예시 |
|-------|------|------|------|
| 🌐 **매크로 (시스템 전체)** | Vercel 배포 스냅샷 | **이 CHANGELOG.md** | v4.5, v4.5.1 |
| 🔬 **마이크로 (파일별)** | 각 파일의 evolution | 각 파일 frontmatter `version:` | CLAUDE 3.8, CMDS 2.5, ... |

각 매크로 entry 에는 **그 시점의 9 files version snapshot matrix** 를 포함해 마이크로 ↔ 매크로 매핑이 명시됩니다.

---

## v4.19.1 — 2026-12-20 (제작 볼트 작업에서 모선과 위키를 함께 본다)

### File Version Snapshot

| File | Version | Δ from v4.19.0 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.19 | — |
| AGENTS.md | 2.23 | — |
| ANTIGRAVITY.md | 2.14 | — |
| CMDS.md | 2.19 | — |
| 🏛 CMDS Guide.md | 2.16 | — |
| 🏛 CMDS Head Quarter.md | 1.10 | — |
| DESIGN.md | 1.6 | — |
| BRAIN.md *(internal)* | 1.0.1 | — |
| BRAIN_PROMPT.md *(internal)* | 1.0.1 | — |

### Changes

- **`rules/video-project-workflow.md`** — 제작 볼트 연동에 7번을 더했다. 제작 볼트에서 기획하고 만들 때도 모선(브랜드, 인물·목소리, 지난 작품과 결정, 작품 소재)과 위키(연출 개념, 모델 비교, 생성물 표시 규정)를 단계마다 qmd 로 찾아 쓰고, 근거로 쓴 노트는 `prod.py ref` 로 Work·판·샷에 단다. 제작 볼트는 qmd 에 색인하지 않는다(위키 세션 검색에 미공개 작품이 섞이지 않게).
	- 12-17 v4.19.0 릴리스 뒤에 다른 세션이 넣은 항목이라 그 릴리스에 빠졌다. 시스템 파일 6개의 버전은 그대로다.
- **점검만 함: 공통 스키마 묶음 1.1.0 은 바뀌지 않았다.** v4.19.0 에서 새로 생긴 `claude/reference/` 문서 5개를 resolver 가 규칙과 같은 `runtime-config` 로 분류하고 진단이 0건인 것을 확인했다. 위키 사본(`90. Settings/Schema/`)도 byte 동일하다.

---

## v4.19.0 — 2026-12-17 (지시 파일 다이어트 3차: CMDS.md 자동 로드 해제, 규칙의 상세 절차 분리)

### File Version Snapshot

| File | Version | Δ from v4.18.1 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.19 | ⬆ 4.18 → 4.19 |
| AGENTS.md | 2.23 | — |
| ANTIGRAVITY.md | 2.14 | — |
| CMDS.md | 2.19 | — |
| 🏛 CMDS Guide.md | 2.16 | — |
| 🏛 CMDS Head Quarter.md | 1.10 | — |
| DESIGN.md | 1.6 | — |
| BRAIN.md *(internal)* | 1.0.1 | — |
| BRAIN_PROMPT.md *(internal)* | 1.0.1 | — |

### Changes

- **세션 시작 컨텍스트를 실측하고 줄였다** — Claude Code 헤드리스 `claude -p "/context"` 로 잰 모선 볼트 세션의 지시 파일(memory files)이 106.8K → 59.2K 토큰, 시작 컨텍스트 전체가 177K → 128K 가 됐다.
- **CLAUDE.md 4.19** — `@CMDS.md` 자동 로드를 끊고 § Project Overview 에 CMDS 핵심 요약(Process·9 카테고리·903↔909·9Yohan)을 두었다. CMDS.md 는 On-Demand 표에서 필요할 때 읽는다.
	- § Companion Vaults · § CMDS Process Command Suite · § Claude Settings Sync 는 같은 제목의 요약과 포인터만 남기고, 본문은 볼트 내부 reference 문서(`90. Settings/94. Agent Settings/claude/reference/`)로 원문 그대로 옮겼다. 다른 문서의 `§` 참조는 그대로 유효하다. reference 문서는 개인 볼트 운영 문서라 배포 ZIP 에 넣지 않는다.
	- § System Documentation Structure 표는 맨 위 인용 블록과 중복이라 지웠고, On-Demand 표에 트리거 7행을 더했다. 본문 40.6K → 20.8K 자.
- **`.claude/rules/` 는 import 와 상관없이 전부 자동 로드된다** — 그래서 가끔만 필요한 상세 절차를 규칙 밖으로 옮겼다.
	- `file-move-rules.md` — 계약(완료 기준)과 핵심 3줄만 남기고 §1~§5 상세 절차는 reference 로.
	- `directory-structure.md` — Symbolic Link 절을 요약 6줄로. 트리에 `claude/reference/` 추가.
	- `file-creation-rules.md` — Completed Artifact Closeout 을 요약 4줄로.
	- `wikilink-rules.md` — §4 의 `@file-move-rules` import 줄 제거(규칙 폴더 자동 로드와 중복).
- **`video-project-workflow.md`** — 제작 볼트 연동 6번: 새 작품은 `cmds-production` 스킬(`prod.py new-work`)로 연다.

---

## v4.18.1 — 2026-12-16 (프론트매터 위키링크는 따옴표 안 전체가 링크 하나)

### File Version Snapshot

| File | Version | Δ from v4.18.0 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.18 | ⬆ 4.17 → 4.18 |
| AGENTS.md | 2.23 | ⬆ 2.22 → 2.23 |
| ANTIGRAVITY.md | 2.14 | ⬆ 2.13 → 2.14 |
| CMDS.md | 2.19 | — |
| 🏛 CMDS Guide.md | 2.16 | — |
| 🏛 CMDS Head Quarter.md | 1.10 | — |
| DESIGN.md | 1.6 | — |
| BRAIN.md *(internal)* | 1.0.1 | — |
| BRAIN_PROMPT.md *(internal)* | 1.0.1 | — |

### Changes

- **프론트매터 위키링크 값은 따옴표 안 전체가 링크 하나여야 한다** — `rules/frontmatter-standard.md` Rule 1 과 `rules/wikilink-rules.md` §1 에 추가했다. 기존 규칙은 「YAML 안 위키링크는 따옴표로 감싼다」까지만 있었다.
	- `"[[구요한]] (역할)"` 처럼 `]]` 뒤에 글자가 붙으면 Obsidian 이 그 값을 링크로 읽지 않는다(Properties 패널, 백링크, 그래프에서 모두 빠짐). 설명은 별칭 안에 넣는다: `"[[구요한|구요한(역할)]]"`.
	- 링크가 둘 이상이면 한 문자열에 넣지 않고 배열 항목을 나눈다.
	- 점검 명령: `grep -nE '^  - "\[\[[^]]+\]\][^"]+"' <파일>` 결과 0건.
	- 계기: 회의록 attendees 7개 10줄의 링크가 걸리지 않은 것을 사용자가 지적했다. 같은 날 모두 고쳤고 Obsidian `frontmatterLinks` 로 해석을 확인했다.
- **Pre-Flight Checklist 와 Essential #2** — `CLAUDE.md` 4.18, `AGENTS.md` 2.23, `ANTIGRAVITY.md` 2.14 에 같은 규칙을 한 줄씩 넣었다.

---

## v4.18.0 — 2026-12-12 (제작 위성 등록 + Codex·agents 층 정본화와 Codex 훅)

### File Version Snapshot

| File | Version | Δ from v4.17.0 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.17 | ⬆ 4.14 → 4.17 |
| AGENTS.md | 2.22 | ⬆ 2.19 → 2.22 |
| ANTIGRAVITY.md | 2.13 | ⬆ 2.10 → 2.13 |
| CMDS.md | 2.19 | ⬆ 2.18 → 2.19 |
| 🏛 CMDS Guide.md | 2.16 | ⬆ 2.15 → 2.16 |
| 🏛 CMDS Head Quarter.md | 1.10 | ⬆ 1.9 → 1.10 |
| DESIGN.md | 1.6 | — |
| BRAIN.md *(internal)* | 1.0.1 | — |
| BRAIN_PROMPT.md *(internal)* | 1.0.1 | — |

### Changes

- **제작 위성 `CMDS_Production` 등록 (2026-12-10 ~ 12-11 에 볼트에 들어갔고 이번에 배포)** — CLAUDE.md 4.15·4.16, AGENTS.md 2.20·2.21, ANTIGRAVITY.md 2.11·2.12.
	- Companion Vaults 가 6 → 7 이 됐다. `CMDS_Production` 은 영상·이미지 작품의 제작 기록(작품·시리즈·시나리오 판·씬·샷·캐릭터·레퍼런스·권리·납품)을 맡는 Solo + LLM 위성이다.
	- 세 볼트의 역할 분담을 적었다. mothership 은 왜(기획·결정·에세이), `CMDS_LLM_Wiki` 는 무엇이 알려져 있는가(출처 있는 외부 지식), `CMDS_Production` 은 무엇을 어떻게 만들었는가(작품별 제작 기록)다.
	- 새 영상·이미지 작품은 제작 볼트에서 Work 로 시작하고 모선에는 추적 노트와 인덱스 행만 둔다(2026-12-11 사용자 결정). 링크 방향과 위키 인계 규칙도 CLAUDE.md § Companion Vaults 에 있다.
	- `rules/video-project-workflow.md` 에 § 제작 볼트 연동을 새로 넣었다(작업 전 제작 볼트 확인, 인계 전 작품의 스냅샷 갱신, 제작 볼트 git 원격). 추적 MD 예시 블록의 닫는 펜스를 백틱 4개로 고쳐, 그 뒤 절들이 코드블록으로 렌더되던 것을 바로잡았다.
- **Codex·agents 층 정본화 (2026-12-12)** — `.codex/{commands,hooks,agents}`, `.codex/README.md`, `.agents/skills` 의 내용을 Obsidian Sync 가 옮기는 일반 폴더 `90. Settings/94. Agent Settings/codex/`·`agents/` 로 옮기고, 점폴더에는 상대경로 링크를 걸었다. `.claude` 가 2026-04-14 부터 쓰던 방식과 같다.
	- 머신에 실제 파일로 두는 설정 3개(`.codex/config.toml`, `.codex/hooks.json`, `.gemini/settings.json`)는 원본을 `94. Agent Settings/local-files/` 에 두고 없는 머신에만 복사한다.
	- 설정 스크립트 `94. Agent Settings/setup-agent-links.sh` 를 새로 두었다. 폴더 링크 9개와 파일 링크 1개를 걸고 머신 로컬 파일 3개를 복사한다. `--check` 는 점검만 한다. 아무것도 지우지 않고, 링크 자리에 실제 폴더가 있으면 `*_backup-<시각>` 으로 옮긴다.
	- 옮긴 파일 35개는 옮긴 직후 옮기기 전 사본과 내용이 같았다(sha256). 그 뒤 5개(connect·query adapter, connect 래퍼, `codex/README.md`, `codex/hooks/qmd-reindex.sh`)를 아래 'Codex 문서' 항목대로 고쳤다. 옮긴 뒤 Codex CLI 0.172 가 스킬 17개와 에이전트 프로필 2개를 그대로 읽는 것을 `codex debug prompt-input` 으로 확인했다.
	- frontmatter 검사 훅(`claude/hooks/validate-frontmatter.sh`)에 3줄을 더해, 정본 경로(`94. Agent Settings/agents/skills/*/SKILL.md`, `codex/commands/*.md`)로 쓸 때도 스킬·커맨드 계약을 검사하게 했다. 이관 전에는 실제 파일이 점폴더에 있어 항상 검사됐다.
- **Codex 훅 (2026-12-12)** — `.codex/hooks.json` 을 다시 썼다. matcher 는 `apply_patch|Edit|Write`, 볼트 루트는 현재 폴더에서 위로 올라가며 찾고, timeout 은 15초다. 새 조정자 `.codex/hooks/post-write.sh` 가 Codex 패치(또는 Claude 식 `file_path`)에서 바뀐 파일을 읽어, 볼트 안의 Markdown 이면 Claude Code 훅이 쓰는 재색인 큐에 표 하나를 넣는다. 두 하네스가 작업자 하나와 잠금 하나를 같이 쓴다.
	- Codex 는 신뢰한 프로젝트에서, 그리고 훅을 `/hooks` 에서 검토·신뢰한 뒤에만 이 훅을 돌린다(머신마다, `hooks.json` 이 바뀔 때마다). 신뢰하지 않았으면 쓰기 세션 뒤 `qmd update && qmd embed` 를 직접 돌린다.
	- Codex 훅은 재색인만 한다. Claude Code 가 함께 돌리는 frontmatter 검사와 전사 레인 검사는 돌리지 않는다.
	- 샌드박스에서 조정자 단위 시험 18건, Codex 실행 시험 1건(패치 뒤 훅이 한 번 돌고 백그라운드 작업이 끝까지 살아 있음)을 통과했다. 실제 볼트에서는 조정자가 넣은 표를 재색인 작업자가 처리하는 것까지 확인했다.
- **Gemini CLI 진입점 (2026-12-12)** — `.gemini/settings.json` 을 추가해 `context.fileName` 에 `AGENTS.md` 를 넣었다. Gemini CLI 문서 기준이고 실행해 보지는 않았다. `ANTIGRAVITY.md` 는 여전히 자동으로 읽히지 않으므로 `AGENTS.md` 첫머리의 안내를 따라 직접 읽는다.
- **AGENTS.md 2.22** — 위 세 가지를 반영했다. Working Environments, Runtime Entrypoints 표, qmd Refresh, Skill Registry, Cross-Agent Operation Map, Runtime Compatibility Matrix, 훅 경고 콜아웃을 고쳤다. "Codex 에는 사용자 정의 슬래시 커맨드가 없다"는 단정은 "이 볼트는 Codex 용 슬래시 커맨드를 두지 않는다"로 바꿨다(Codex 0.172 에는 재사용 프롬프트를 저장하는 preset 기능이 있다). 절단 자가 점검의 파일 크기를 약 51 KB 로 고쳤다.
- **ANTIGRAVITY.md 2.13** *(internal)* — Loading facts 에 Gemini CLI 진입점을 적고 "진입점 추가는 사용자 결정 대기"를 걷어 냈다. Working Environments 에 `.codex`·`.agents` 정본화를 적었다.
- **CLAUDE.md 4.17** — § Claude Settings Sync 에 2026-12-12 결정(정본화, 머신 로컬 파일 원본, 설정 스크립트, Codex 훅)을 더했다. On-Demand 표의 세 진입점 행과 Key Integration Points 를 같은 사실로 맞췄다. 누락 방지 룰 #1 의 ⑧ 을 '스타터킷 3-place'에서 'cmds-llm-wiki 버전 일치'로 고쳤다.
- **CMDS.md 2.19** — cmds-llm-wiki 스타터킷 버전 주장을 v1.13.0 → v1.15.0 으로 고쳤다. 배포 방식 서술을 "3곳 동기화"에서 "git 저장소 단일 정본 + CI 릴리스"로 바꿨다(2026-12-11 변경). Agent Settings 서술에 정본화를 반영했다. Multi-Vault Ecosystem 표에 `CMDS_Production` 을 더하고 7 → 8 볼트로 고쳤다.
- **🏛 CMDS Guide.md 2.16** — Directory 트리의 `94. Agent Settings` 에 `codex/`, `agents/`, `local-files/`, `setup-agent-links.sh` 를 더했다. 본문 머리의 버전 표기(2.12 로 멈춰 있었다)를 2.16 으로 맞췄다.
- **🏛 CMDS Head Quarter.md 1.10** — Companion Vaults 표에 `CMDS_Production` 을 더하고 6 → 7(8-vault ecosystem)로 고쳤다.
- **rules/directory-structure.md** — 트리와 점폴더 동기화 정책 1·3번, 링크 구성 그림에 `.codex`·`.agents`·`.gemini` 를 더했다. "새 머신 설정"은 스크립트 실행을 먼저 안내하고 손으로 거는 방법은 `.claude` 용으로 남겼다.
- **Codex 문서 (볼트 안, 배포 대상 아님)** — `codex/README.md` 를 새 구성과 훅에 맞게 고쳤다. `codex/hooks/qmd-reindex.sh` 는 수동 스크립트로 남기고 머리 주석을 고쳤다. connect·query adapter 와 connect 래퍼의 재색인 안내에 "훅이 이미 넣지 않았으면"을 붙였다. `.codex/config.toml` 주석의 절단 위치를 2.22 기준으로 고쳤다.
- **남은 한계** — 재색인 큐 스크립트(`claude/hooks/qmd-reindex-mothership.sh`)에 MBP 볼트 경로가 고정돼 있어 Studio 에서는 Claude Code 훅과 Codex 훅 모두 재색인을 걸지 않는다(2026-10-30 감사의 대기 항목 그대로). Studio 에서는 설정 스크립트를 한 번 돌려야 링크가 걸린다(스크립트는 MBP 에서만 실행해 봤다). Antigravity 와 Gemini CLI 가 링크가 된 `.agents/skills` 를 따라가는지, Fugu 작업자의 쓰기에도 Codex 훅이 도는지는 확인하지 않았다(Codex CLI 만 확인). 공통 프로필 resolver(`94. Agent Settings/schema/resolve-profile.rb`, 묶음 1.1.0)는 새 구성을 아직 모른다. 링크가 된 `.codex/README.md` 와 `.agents/skills/*/references/*.md` 는 `needs_review` 로 나오고 정본 경로의 스킬·커맨드는 `runtime-config` 로 분류된다. 묶음을 다음 판으로 올릴 때 고친다.
- **위성 (같은 날)** — 스타터킷 cmds-vault v1.4.0 을 릴리스했다(PR #20 병합, GitHub Release 와 ZIP). cmds-llm-wiki 는 v1.14.0 과 v1.15.0 이 2026-12-11 ~ 12-12 에 릴리스됐다.

---

## v4.17.0 — 2026-12-05 (여러 하네스에서 읽히는 지침 층 + 공통 스키마 묶음 1.1.0)

### File Version Snapshot

| File | Version | Δ from v4.16.3 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.14 | — |
| AGENTS.md | 2.19 | ⬆ 2.18 → 2.19 |
| ANTIGRAVITY.md | 2.10 | ⬆ 2.9 → 2.10 |
| CMDS.md | 2.18 | ⬆ 2.17 → 2.18 |
| 🏛 CMDS Guide.md | 2.15 | ⬆ 2.14 → 2.15 |
| 🏛 CMDS Head Quarter.md | 1.9 | — |
| DESIGN.md | 1.6 | — |
| BRAIN.md *(internal)* | 1.0.1 | — |
| BRAIN_PROMPT.md *(internal)* | 1.0.1 | — |

### Changes

- **배경: 하네스가 지침 파일을 실제로 얼마나 읽는지 확인 (2026-12-04)** — Codex CLI 0.172 실측: `AGENTS.md` 를 기본 32 KiB 까지만 읽고, 한도를 올리는 프로젝트 `.codex/config.toml` 은 신뢰한 프로젝트에서만 적용한다. Antigravity 는 공식 문서 기준으로 파일당 24,000바이트까지만 읽는다(실측하지 않았다). 이 볼트의 `AGENTS.md`(2.18, 약 45 KB)는 설정 없는 Codex 에서 "Obsidian Wikilinks" 절부터 끝("CMDS Process Command Suite", "Important Notes" 포함)까지 보이지 않고 있었다.
- **AGENTS.md 2.19**
	- 제목 아래에 절단 자가 점검을 넣었다. 마지막 절 `## Important Notes` 가 컨텍스트에 없으면 노트를 만들거나 고치기 전에 파일을 디스크에서 끝까지 읽으라는 안내다.
	- 스킬 발견 서술을 사실로 고쳤다. Codex CLI 가 `.agents/skills/*/SKILL.md` 를 직접 발견하고 `$op` 나 자연어로 부른다(사용자 정의 `/op` 슬래시 커맨드는 없다). Antigravity 와 Gemini CLI 도 같은 경로를 발견한다(Gemini CLI 는 폴더를 신뢰한 뒤).
	- 훅 서술을 고쳤다. Codex 는 신뢰한 프로젝트의 `.codex/hooks.json` 을 실행할 수 있다. 이 볼트의 hooks.json 은 `/hooks` 에서 검토·신뢰한 적이 없어 지금은 실행되지 않고, 켜는 일은 사용자 결정 대기다. 그때까지 쓰기 세션 뒤 재색인은 수동이다.
	- Runtime Entrypoints 표와 Runtime Compatibility Matrix 의 Codex 칸(진입점, 스킬 발견, sub-agents)을 실제와 맞췄다. sub-agents 는 `.codex/agents/*.toml` 2개다.
	- `Skill(...)` 폴백 경로에 `~/.claude/skills/<name>/SKILL.md` 를 더했다(`/share` 가 위임하는 스킬 대부분이 볼트가 아니라 사용자 폴더에 있다).
	- 에이전트 레인 표에 03-9(Grok Bot, MBP 전용)를 더했고, 공통 스키마 묶음 표기를 1.1.0 으로 올렸다. 블록 링크 예시를 `[[Note Name#^block-id]]` 로 고쳤다.
- **ANTIGRAVITY.md 2.10** *(internal)* — "Antigravity 에는 스킬이 없다"는 서술을 고쳤다. `.agents/skills/<name>/SKILL.md` 를 자동 발견하고 `/name` 으로도 부른다(핵심 8개 작업에 래퍼가 있고 `/seeds`·`/harvest` 에는 없다). 워크플로(`.agents/workflows`)는 deprecated. `Skill(...)` 행의 폴백은 AGENTS.md 와 같은 3단(`.agents/skills` → 볼트 스킬 폴더 → `~/.claude/skills`)이다. Operating Notes 에 로딩 사실을 더했다: 루트 `AGENTS.md` 자동 로드, 규칙 파일당 24,000바이트 한도, Claude 식 `@path` import 미지원, `ANTIGRAVITY.md` 라는 파일명은 Antigravity 와 Gemini CLI 어느 쪽도 자동으로 읽지 않음(진입점 추가는 사용자 결정 대기). 레인 표 8 → 9.
- **CMDS.md 2.18** — Key Directories 의 에이전트 레인 범위를 03-1~03-9 로 고쳤다.
- **🏛 CMDS Guide.md 2.15** — `schemaVersion` 현재값과 폴더 트리의 묶음 버전 표기를 1.1.0 으로 고쳤다. 에이전트 레인 트리와 Sync 안내에 03-9 를 더했다.
- **공통 스키마 묶음 1.0.1 → 1.1.0** (`90. Settings/94. Agent Settings/schema/`, 위키 사본 `90. Settings/Schema/` 는 byte 동일) — 규칙에는 있었지만 프로필에 없던 선택 필드를 선언으로 옮겼다: 공통 `sessionLink`·`provenance.shape`, Main 의 `published`·`publishedUrl`·`publishedChannels`·`model`·`effort`·`session-link`·`schemaVersion`·`dailyStatus`·`timezone`, Wiki 공통 기본값의 `session-link`. `dailyStatus` 만 닫힌 3값(pending·filled·final)이고 `publishedChannels`·`timezone`·`effort` 는 열린 어휘다(`publishedChannels`·`timezone` 은 규칙에 적힌 권장값과 2026-12-04 실측 관측값을 따로 기록). 필수 7필드와 프로필 선택 결과는 그대로이며 resolver 는 여전히 값을 검증하지 않는다.
- **rules 4개**
	- `frontmatter-standard.md` — 묶음 버전 표기 두 곳을 1.1.0 으로 고쳤다(이전 값 `1.0.1` 로 적힌 노트는 그대로 둔다).
	- `wikilink-rules.md` — 블록 링크 문법 표를 `[[Note Name#^block-id]]` 로 고쳤다(`#` 이 빠져 있었다).
	- `file-move-rules.md` — 본문의 `#heading`·`#^block-id` 를 백틱으로 감쌌다(Obsidian 이 `#heading` 을 태그로 읽지 않게). `@./`·`@../`·`@` import 표기도 백틱으로 감쌌다.
	- `directory-structure.md` — 수동 링크 명령을 볼트 루트에서 `ln -sfn` 으로 실행하게 바꿨다. `ln -s` 는 이미 걸린 링크를 따라가 정본 폴더 안에 끊어진 링크를 만들었다(스타터킷 검토에서 재현). 블록 전체를 `cd "<vault-path>" && [ -d … ] && { … }` 로 묶어, 경로가 틀렸거나 볼트 루트가 아니면 아무 일도 하지 않는다(`cd` 가 실패한 채 뒤 줄이 돌면 지금 있는 폴더의 `.claude` 를 건드렸다). 백업 폴더를 바로 지우던 마지막 줄은 "정본과 대조한 뒤 정리"로 바꿨다. LLM Wiki 절의 '머신 전용 실제 파일' 문장도 위키 스키마 1.19 와 같게 고쳤다. 점폴더 안의 실제 파일은 git 으로 오고 `settings.local.json` 만 머신 전용이다.
- **commands 1개 (볼트 안, 배포 대상 아님)** — Claude 정본 `claude/commands/inbox.md` 스캔 표의 `03. AI Agent/` 행을 Grok Bot 포함 03-1~03-9 로 고쳤다(Codex adapter `.codex/commands/inbox.md` 와 같은 정정).
- **Codex 층 (볼트 안, 배포 대상 아님)** — `.codex/config.toml` 신설(`project_doc_max_bytes = 131072`), `.codex/README.md` 에 호출법(`$op`, `/status` 는 Codex 내장)과 크기·신뢰 설명 추가, `.codex/commands/status.md` 를 Claude 정본과 같은 집계로 맞춤, share·connect·merge·query adapter 에 빠진 행과 back-link 단계 보충, develop adapter 의 `Skill(...)` 폴백에 `~/.claude/skills` 추가, lint·inbox adapter 문구 정정, `.codex/hooks.json` 주석과 `.codex/hooks/qmd-reindex.sh` 머리 주석을 "이 볼트에서는 아직 실행되지 않음"으로 정정, `.agents/skills` 래퍼 8개에 다른 하네스용 안내 추가.
- **위성 (같은 날)** — LLM Wiki 스키마 미러 1.19(Codex 버전 문구, 폴더 트리, `core-context` type, `session-link` 한 줄 등 사실 정정, 새 머신 설정 블록도 같은 방식으로 묶음), 위키 사본 스키마 묶음 1.1.0. 스타터킷은 cmds-vault v1.4.0 (PR #20), cmds-llm-wiki v1.14.0 (PR #18) 으로 각 저장소에 PR 을 열었다(병합·릴리스 전).

---

## v4.16.3 — 2026-11-26 (볼트 Pele 기준선 1.15.1)

### File Version Snapshot

| File | Version | Δ from v4.16.2 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.14 | — |
| AGENTS.md | 2.18 | — |
| ANTIGRAVITY.md | 2.9 | — |
| CMDS.md | 2.17 | — |
| 🏛 CMDS Guide.md | 2.14 | — |
| 🏛 CMDS Head Quarter.md | 1.9 | — |
| DESIGN.md | 1.6 | ⬆ 1.5 → 1.6 |
| BRAIN.md *(internal)* | 1.0.1 | — |
| BRAIN_PROMPT.md *(internal)* | 1.0.1 | — |

### Changes

- **볼트 Pele 기준선 1.15.0(Pele 1.8.0) → 1.15.1(Pele 1.13.0)** — MBP·Mac Studio·iOS 모두 Obsidian 1.15.1 이상이 되어(iOS 는 사용자 확인) cmds-pele `catalog.json` 의 절차대로 기준선을 옮기고 `peleVaultGap` 9건을 닫았다. 지금은 볼트와 발행본이 같은 Pele 1.13.0 으로 그린다.
- **rules/mermaid-rules.md** — 규칙 8: sankey 노드 이름에 한글을 쓸 수 있다. 규칙 10: 지금은 볼트판 차이가 없고, 발행본이 먼저 오르면 그 차이를 `peleVaultGap` 에 적는다. 두 규칙 모두 Obsidian 1.15.0 이하에서도 열릴 소스(스타터킷 등)에는 예전 제약을 남긴다. 검사 줄의 `vault-parse` 는 볼트가 늦을 때만 의미가 있다.
- **DESIGN.md 1.6** — §4.6 도식 서술 두 줄을 같은 기준으로 고쳤다.
- 같은 날 사이트 도식은 `pele-publish` 로 다시 렌더했다(커밋 `8ac8d1c`, 플러그인 스탬프만 변경).

---

## v4.16.2 — 2026-11-26 (규칙 배포 누락분 + CMDS.md 커맨드 서술)

### File Version Snapshot

| File | Version | Δ from v4.16.1 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.14 | — |
| AGENTS.md | 2.18 | — |
| ANTIGRAVITY.md | 2.9 | — |
| CMDS.md | 2.17 | ⬆ 2.16 → 2.17 |
| 🏛 CMDS Guide.md | 2.14 | — |
| 🏛 CMDS Head Quarter.md | 1.9 | — |
| DESIGN.md | 1.5 | — |
| BRAIN.md *(internal)* | 1.0.1 | — |
| BRAIN_PROMPT.md *(internal)* | 1.0.1 | — |

### Changes

- **rules/wikilink-rules.md §5** — `%%...%%` 주석 규칙의 2026-11-08 볼트 개정판을 배포본에 반영했다. 주석을 프롬프트(기본값)·노트 주석·기능성 주석 세 종류로 먼저 가르고, 판별 기준을 "문장형인가"에서 "에이전트에게 무언가를 하라는 말인가"로 바꿨다. 애매하면 지우지 않고 결과를 주석 아래에 덧붙인 뒤 보고에서 묻는다. 볼트에서는 11-08 에 바뀌었지만 배포 절차를 타지 않아 공개 번들이 옛 규칙이었다(`sync-system-files.sh --check` ③ 드리프트로 발견).
- **CMDS.md 2.17** — CMDS Process as Operational Verbs 절에 `/insight` 를 넣었다. CMDS Process 커맨드 10개와 별도인 `/daily`·`/weekly`·`/insight` 를 합친 13개의 정본은 에이전트 시스템 원장이다(CLAUDE.md § Command Map 과 일치).
- 점검 결과: `instruction-layer-check.sh` 9항목 통과, 위성 ⑦ stale 표현 0(no-op), ⑧ 스타터킷 canonical↔DEV 차이 0.

---

## v4.16.1 — 2026-10-31 (감사 후속: 사용자 승인 정리 반영)

### File Version Snapshot

| File | Version | Δ from v4.16.0 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.14 | — |
| AGENTS.md | 2.18 | — |
| ANTIGRAVITY.md | 2.9 | — |
| CMDS.md | 2.16 | — |
| 🏛 CMDS Guide.md | 2.14 | ⬆ 2.13 → 2.14 |
| 🏛 CMDS Head Quarter.md | 1.9 | — |
| DESIGN.md | 1.5 | — |
| BRAIN.md *(internal)* | 1.0.1 | — |
| BRAIN_PROMPT.md *(internal)* | 1.0.1 | — |

### Changes

- 사용자가 v4.16.0 감사 노트 §5 의 정리 후보를 승인해 실행했다: 빈 중복 번호 폴더 `00. Inbox/03. Transcripts`·`00. Inbox/08. Unlisted`·`20. Literature Notes/21. Web Articles`·`80. References/86. Omnivore`(89 의 부분집합, 고유 파일 0)·루트 `shots/` 를 볼트 `.trash/audit-cleanup-2026-10-31/` 로 격리(원장 LEDGER.json), Inbox 의 📚·🏛 접두 stray 5건 정리(루트 허브와 이름이 겹치는 빈 stub 2건 격리, 3건은 접두 제거 개명 + 인바운드 링크 3곳 갱신).
- **🏛 CMDS Guide.md 2.14** — Folder Structure 트리에서 제거된 두 폴더 줄 삭제.
- **rules/directory-structure.md** — `08. Unlisted` 줄과 `shots/` 언급 제거. **commands/inbox.md** — 미등재 폴더 예시 갱신.
- Obsidian Linter `filesToIgnore` 에 시스템 파일 9개 regex 가드를 적용했다(사용자 승인, 플러그인 설정이라 배포본과 무관 — 재발 클래스 1 의 근본 차단). cmds-vault PR #18 에 v4.13.0~v4.16.0 frontmatter 동기화를 얹어 push 했다(병합은 사용자).

---

### 같은 날 사이트 보강 (2026-10-31, 파일 버전 변동 없음 — 매크로 v4.16.1 유지)

system.cmdspace.work 의 랜딩(`index.html`)과 문서(`docs/index.html`)에 설명과 도식을 넣었다. 시스템 파일·규칙 본문은 바뀌지 않아 버전은 그대로다.

- **Pele 도식 9종 (한·영 × 라이트·다크 × 데스크톱·폰)** — 랜딩 4: `arch-load`(CLAUDE.md 입구와 @include/트리거/Gobi 전용 구분) · `process-flow`(노트 → Connect→Merge→Develop→Share + 가로 커맨드) · `sync-fanout`(볼트 원본 → 8곳, ⑤ Vercel = 이 사이트) · `note-metadata`(폴더 ≠ `CMDS:` 두 축, 필수 7 + 선택 3). 문서 5: `load-swimlane`(독자별 입구 파일 — 검토 후 flowchart 로 단순화) · `rules-include`(규칙 9 = @include 8 + wikilink-rules 안 import 1, 타 에이전트는 명시 Read) · `commands-parity`(핵심 8 = 세 하네스 미러, 5 = Claude Code 전용) · `vault-tree`(루트 폴더 10 + 에이전트 설정 정본) · `release-flow`(게이트 → ①②③ → ④ GitHub → ⑤ Vercel, 버전 2층). 기획했던 `categories-map`(9 카테고리 마인드맵)은 바로 아래 카테고리 그리드와 같은 내용이라 뺐다.
- **설명 문단과 가이드** — 도식마다 한·영 설명 2~3문장 + 캡션 한 문장. 랜딩 Architecture 절에 "Start here" 읽는 순서 3단계. 문서 페이지에 정적 가이드 4절(Who reads what · Commands · Where things live · Versions & releases)과 사이드바 "Guides" 묶음, Shared Rules 소개절에 규칙 로딩 도식.
- **빌드 파이프라인** — 소스 `diagrams/src/<slug>-{en,ko}.md`, `scripts/build-diagrams.py` 가 `pele-render.py --profile screen --widths 680,340 --theme auto` 로 렌더해 `<!-- diagram:<slug>:begin/end -->` 마커 사이에 인라인 SVG 로 넣는다(`--w` 자연폭을 달아 0.8배까지 줄이고 그 아래는 카드 안 가로 스크롤). 테마는 `assets/pele/cmds-pele.css`(cmds-pele 소비처 `cmds-system-files` 로 등록, `pele-sync.py --check` 대상) 가 페이지 토큰(`--bg-elev`·`--fg`·`--accent`)을 `--cp-*` 로 받아 라이트 초록/다크 분홍으로 칠한다.
- **같은 김에 교정** — "ten slash commands" → "ten CMDS Process commands"(13 = 10 + /daily·/weekly·/insight 와 정합), 문서 사이드바 배지를 순번(3·4·5)에서 precedence(4·5·6)로, 한국어 `doc.rules.desc` 의 "8개" 잔재 → 9개, 언어 전환 시 TOC 재생성.

## v4.16.0 — 2026-10-30 (전수 감사 4회차: 시스템·스키마 파일 총점검과 업그레이드)

### File Version Snapshot

| File | Version | Δ from v4.15.1 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.14 | ⬆ 4.13 → 4.14 |
| AGENTS.md | 2.18 | ⬆ 2.17 → 2.18 |
| ANTIGRAVITY.md | 2.9 | ⬆ 2.8 → 2.9 |
| CMDS.md | 2.16 | ⬆ 2.15 → 2.16 |
| 🏛 CMDS Guide.md | 2.13 | ⬆ 2.12 → 2.13 |
| 🏛 CMDS Head Quarter.md | 1.9 | ⬆ 1.8 → 1.9 |
| DESIGN.md | 1.5 | ⬆ 1.4 → 1.5 |
| BRAIN.md *(internal)* | 1.0.1 | ⬆ 1.0 → 1.0.1 (changelog 배열 신설, 본문 무변경) |
| BRAIN_PROMPT.md *(internal)* | 1.0.1 | ⬆ 1.0 → 1.0.1 (들여쓰기 TAB 정정 + changelog) |

> 2026-07-02(v4.9.3) 이후 첫 전수 감사. finder 22 → 중복 제거 236건 → 파일 그룹별 적대 검증(사실·의도 두 렌즈) → 확인 176·반박 8·개선 채택 45·개선 기각 7. 감사 노트: 마더십 `40. Docs/47. CMDS Docs/system-file-reviews/2026-10-30-system-schema-full-audit.md`.

### Changes

- **CLAUDE.md 4.14** — § System Files Deployment 본문을 볼트 노트 `CMDS 시스템 파일 배포 절차` 로 이관하고 요약·누락 방지 룰 3개·스크립트 포인터만 남겼다(컨텍스트 다이어트 2차). § Obsidian CLI 는 포인터로 축소. 커맨드 13종(10 CMDS Process + /daily·/weekly + /insight)로 정리하고 `/insight` 를 Command Map·결정 트리·Periodic 표에 추가, /lint 범위에 files·storage. § Key Obsidian Plugins 를 런타임 실측(설치 156 / 활성 약 70 / 즉시 시작 19, Lazy Plugin Loader)으로 고쳐 비활성 플러그인(Copilot·Smart Connections·Chronology·Excalibrain)을 "주요"에서 뺐다. Note Types 11종 재측정(moc 85+→37), symlink 폴더 4→5(hooks), 레인 03-9, Note-taking (Live) 는 데일리 노트 인라인 base, 본문 stray `@import` 백틱화, 템플릿 목록 wikilink, On-Demand 표에 배포 절차·Obsidian CLI·정례 점검 행.
- **AGENTS.md 2.18** — BRAIN·BRAIN_PROMPT·DESIGN 의 "always-loaded/@" 표기를 on-demand 로, 두 Mac 동일 서술을 점폴더 정책대로, Codex Rule Loading 에 file-move-rules(9 rules), 커맨드 10 + Claude 전용 3, /lint 범위, /seeds·/harvest 미러 없음 명시, Companion Vaults 교차 참조 advanced-uri 표준, Cross-Vault Query(qmd 기본 트리거)·Obsidian CLI 절 신설.
- **ANTIGRAVITY.md 2.9** — 7주 만의 catch-up: token-estimate 실측화, 레인 주석 오류 수정, Rule Loading 9 rules, 커맨드·훅·check-system-dates·I01·qmd·Obsidian CLI·advanced-uri·Academic Citations(CMDS Zotero) 포인터, 2026-08-24 치환으로 깨진 changelog 2.0 표기 복원.
- **CMDS.md 2.16** — 마더십 노트 수 ~8,000→~14,000(14,134 md 실측), Vault Statistics 2026-10-30 재측정(Note Types 11종), DESIGN on-demand, LLM Wiki 3-layer(Raw Sources·Wiki·Schema), 903↔909 중복 통합, HQ 중복 제거, 플러그인 서술 실측화, 커맨드 8→10.
- **🏛 CMDS Guide.md 2.13** — Optional Properties 절, 예시 frontmatter 인용·배열 형식, Folder Structure 실측 정합(없는 01. Articles·23. Sermon 제거, 48. Finance·56/57 Assets·94 schema/cmux/hooks/scripts, rules 9), Index 19종, 14인치, Version History 보강.
- **🏛 CMDS Head Quarter.md 1.9** — audience User + AI, Public 링크 배너, 커맨드 10종, Vault Folders(15. Periodic·설교 단일 홈·94. Agent Settings), 레인 03-9, advanced-uri 표준.
- **DESIGN.md 1.5** — Pele 버전 하드코딩(1.9.0)을 `vendor/pele/CURRENT` 참조로, v4.9.x 네임스페이스 주석 제거, 영상 라우팅에 cmds-motion-video·cmds-shorts-builder, §9 를 이력으로.
- **Shared rules (9)** — directory-structure(실제 트리 정합: 03-9·08. Unlisted·67. Bases·94 schema/cmux/scripts·96. Index·Smart Composer·shots, 01. Articles 삭제, symlink 5), file-creation-rules(03-9 레인), frontmatter-standard(Linter `yaml-timestamp` 가 date modified 를 덮어쓰는 메커니즘 기록, 예시 배열 형식), mermaid-rules(Pele 버전 참조화·style 금지 일관), video-project-workflow(중첩 코드 펜스 수정).
- **Commands (13)** — allowed-tools 누락(daily·weekly·connect·share) 보완, daily.md 의 백업 시각 19:3x→03:33 정정, 하드코딩 레포 수 제거, inbox 스캔 표에 03. Transcripts·08. Unlisted, lint 설명과 Edit 권한 정합, query 저장 템플릿의 고정 날짜 제거, seeds Step 1 실행 가능 명령, share 라우팅 맵에 새 스킬. `.codex/commands` 6종에 Claude 스펙의 Promotions Ledger·Folder Numbering Collision Check·share Step 7-8.5 를 이식.
- **New** — `90. Settings/94. Agent Settings/claude/scripts/sync-system-files.sh`(8-way 동기화 정본 스크립트: 게이트·①~⑤·위성 보고), `instruction-layer-check.sh`(정례 점검 9종 표), 볼트 노트 `CMDS 시스템 파일 배포 절차`, 에이전트 시스템 원장 § 마더십 슬래시 커맨드 13 인벤토리 표.
- **Public surfaces** — README.md(v4.9.0·8 rules·91 subcategories·8 slash commands 로 다섯 달 정체)와 `docs/index.html`(8 rules·8 commands·precedence 3/4/5·rule 8종)·`index.html`(91 categories) 수치를 실측으로 교정.
- **Satellites (보고·제안)** — cmds-vault PR #18(v4.12.0 sync) 열린 채 CLEAN: 같은 브랜치에 v4.13.0~v4.16.0 frontmatter 갱신을 얹을 것을 제안. LLM Wiki `Core Context` snapshot 51일 경과(/refresh-context 후보), Multi-Vault Architecture 가이드 stale 3건. 스타터킷 3-place 드리프트 0.

---

## v4.15.1 — 2026-10-29 (🏛 CMDS Guide 보류 해제: 태그 노이즈 정리)

### File Version Snapshot

| File | Version | Δ from v4.15.0 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.13 | — |
| AGENTS.md | 2.17 | — |
| ANTIGRAVITY.md | 2.8 | — |
| CMDS.md | 2.15 | — |
| 🏛 CMDS Guide.md | 2.12 | ⬆ 2.11 → 2.12 |
| 🏛 CMDS Head Quarter.md | 1.8 | — |
| DESIGN.md | 1.4 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

> v4.13.0부터 배포본·공유본에서 빼 두었던 🏛 CMDS Guide를 다시 넣는다.

### Changes

- **🏛 CMDS Guide.md 2.12** — 2026-09-29 기록 없는 변경을 되돌렸다. Obsidian Linter의 `move-tags-to-yaml` 규칙(저장·파일 전환 때 실행)이 본문 예시 태그 7개(태그는자유로워야지·index·NoteClass·maps·example·operation·service)를 한 줄 배열로 frontmatter에 올리고 `date modified`를 바꾼 것이다. `tags`를 목록 형식(`CMDS`, `system`)으로 되돌렸다. 2.6·2.8에 이은 세 번째 같은 회귀라, 본문 예시 태그를 백틱으로 감싸 Linter와 Obsidian이 태그로 읽지 않게 했다(Tags·Index·Wis' Rule 절).
	- Last Updated 배너를 다른 시스템 파일처럼 frontmatter 바로 아래(제목 위)로 옮겼다(`check-system-dates.rb`가 배너를 찾는 위치). 본문 Version 표기를 2.12로 고쳤다.
- 배포본 `files/CMDS-Guide.md`와 ZIP, 공유본 `CMDS-Guide_share.md`를 2.12로 갱신했다.

---

## v4.15.0 — 2026-10-29 (학술 원고 인용 규칙 + 내보내기 산출물 볼트 밖, v4.14.0 함께 배포)

### File Version Snapshot

| File | Version | Δ from v4.14.0 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.13 | ⬆ 4.12 → 4.13 |
| AGENTS.md | 2.17 | ⬆ 2.16 → 2.17 |
| ANTIGRAVITY.md | 2.8 | — |
| CMDS.md | 2.15 | ⬆ 2.14 → 2.15 |
| 🏛 CMDS Guide.md | 2.11 | — |
| 🏛 CMDS Head Quarter.md | 1.8 | — |
| DESIGN.md | 1.4 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

> Obsidian에서 Zotero 인용 키로 쓴 원고를 Word로 넘기는 흐름(CMDS Zotero 0.6.6)을 에이전트 규칙에 올린다.

### Changes

- **CLAUDE.md 4.13 / AGENTS.md 2.17** — Academic Citations (CMDS Zotero) 절: 원고 인용은 `[@citekey]`(쪽수 `[@citekey, p. 3]`, 여러 문헌 `[@a; @b]`), `[[@citekey]]`는 문헌 노트로 가는 위키링크라 쪽수를 붙일 수 없다, 노트 끝 참고문헌은 플러그인 관리 블록, Word로는 Word kit(인용이 Zotero 필드로 남음).
- **CMDS.md 2.15** — LLM Wiki 스타터킷 버전 주장 v1.12.0 → v1.13.0 (GitHub Release 기준, 감사 스크립트의 정본 드리프트 해소).
- **CLAUDE.md 동기화 문단** — 볼트 원본 rules 개수 8 → 9 (`file-move-rules.md` 포함). 지시 계층 감사 3회차(2026-10-29)에서 찾음.
- **`file-creation-rules.md`** — Export Outputs Stay Outside the Vault: Word·PDF 같은 md가 아닌 내보내기 산출물과 그 빌드 파일은 볼트 밖(`~/Documents/CMDS Zotero exports`, 이미 생긴 것은 `_archive`)에 두고, 노트가 임베드하는 이미지와 첨부는 예외. 강의·실습 키트는 `DEV/lecture-kits`.

### 보류
- 🏛 CMDS Guide.md 는 v4.13.0·v4.14.0 과 같은 이유로 배포본·공유본에 넣지 않았다.

---

## v4.14.0 — 2026-10-21 ~ 10-23 (다이어그램 시스템: Pele + cmds-pele, 볼트 도식 색) · v4.15.0과 함께 2026-10-29 배포

### File Version Snapshot

| File | Version | Δ from v4.13.0 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.12 | — (frontmatter `date modified` 만 바뀜) |
| AGENTS.md | 2.16 | — |
| ANTIGRAVITY.md | 2.8 | — |
| CMDS.md | 2.14 | — (frontmatter `date modified` 만 바뀜) |
| 🏛 CMDS Guide.md | 2.11 | — |
| 🏛 CMDS Head Quarter.md | 1.8 | — |
| DESIGN.md | 1.4 | ⬆ 1.2 → 1.4 (1.3 10-21, 1.3.1 10-22, 1.4 10-23) |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

> 이번 릴리스는 CMDS 콘텐츠의 도식 정본을 시각 규칙에 올린다. 원고의 Mermaid 펜스 하나를 Pele(Obsidian, MIT)가 그리고, 색과 글꼴은 cmds-pele 모듈의 토큰이 정한다. 33종 갤러리는 https://pele.cmdspace.work 에 공개했다.

### Changes

- **DESIGN.md 1.3** — §1.6 도식 토큰을 v4.3 확장으로 추가했다. `--cp-*` 훅, 시리즈 8색(라이트 최저 대비 5.15:1, 다크 6.12:1), 바탕 대비 4.5:1 규칙(Pele가 일부 글자를 바탕색으로 칠함), 측정 글꼴과 표시 글꼴을 같게 하는 Pretendard 규칙이다. 시리즈 팔레트를 확정하면 v4.4로 올린다.
	- §2.1 금지 목록: 도식 소스의 색 하드코딩, 확산 모델로 만든 흐름·구조 도식.
	- §4.6: 진입점 스킬 `cmds-diagram`과 지면별 스킬(브리프, 덱, 보고서 PDF·HWPX, 블로그, 뉴스레터, 웹). Obsidian 1.14.4(내장 Mermaid 11.13.0) 미리보기는 33종 중 25종이고, 두 볼트의 기존 Mermaid 789블록 중 775블록이 Pele로 그려진다.
	- §5.5 도식 일관성(펜스 하나가 정본, 캡션은 펜스 다음 줄의 이탤릭), §7.6 도식 사전 점검, §8 출처.
- **`mermaid-rules.md` 6~10** — Pele 발행 규칙: 색 하드코딩 금지와 `%% @key` 지시문, 캡션 줄, 타입별 따옴표(quadrantChart title은 감싸지 않음, architecture `["…"]`, sankey ASCII), 블록 첫 줄의 빈 `%%` 금지, 볼트에서 안 보이는 8종.
- **DESIGN.md 1.3.1 (10-22)** — §4.6 도식 행의 Pele 버전 표기를 모듈 `vendor/pele/CURRENT` 참조로(Pele 1.6.0 → 1.8.0).
- **DESIGN.md 1.4 (10-23)** — Obsidian 1.15가 Mermaid 대신 Pele 1.8.0을 내장해 볼트 미리보기가 33/33이 되었다. §4.6의 25/33 서술과 §7.6의 8종 점검을 고치고, 볼트 노트 행과 볼트·발행본 버전 차이(볼트 1.8.0, 발행본 1.9.0)를 적었다. §1.6에 볼트 연결: `cmds-pele-vault` 플러그인이 같은 토큰을 Obsidian `--mermaid-*`에 넣고 `%% @key/@interp/@aux`를 적용해 볼트와 발행본이 같은 색과 강조를 쓴다. 발행본 Pele 1.9.0.
- **`mermaid-rules.md` 갱신 (10-23)** — 머리말을 볼트 Pele·발행본 Pele로, 6번에 볼트 플러그인, 8번 sankey 이유(발행본 1.9.0은 한글을 받지만 볼트 1.8.0은 오류), 10번을 "볼트에서 안 보이는 8종"에서 "볼트 버전 기준으로 쓴다"(꺾쇠 글자 `#lt;T#gt;`, 라벨 HTML 태그는 발행본만)로, 검사 줄에 `--surface vault`.

### 보류
- 🏛 CMDS Guide.md 는 v4.13.0 과 같은 이유로 이번에도 배포본·공유본에 넣지 않았다(2026-09-29 기록 없는 frontmatter `tags` 변경, 한 줄 배열에 본문에서 수집된 태그가 섞임).

---

## v4.13.0 — 2026-10-10 (점폴더 동기화 정책 + 컨텍스트 다이어트 + 누적 미배포분)

### File Version Snapshot

| File | Version | Δ from v4.12.0 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.12 | ⬆ 4.11 → 4.12 |
| AGENTS.md | 2.16 | — |
| ANTIGRAVITY.md | 2.8 | — |
| CMDS.md | 2.14 | ⬆ 2.13 → 2.14 |
| 🏛 CMDS Guide.md | 2.11 | — |
| 🏛 CMDS Head Quarter.md | 1.8 | — |
| DESIGN.md | 1.2 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

> 이번 릴리스의 신규 변경은 `directory-structure.md` 의 점폴더 동기화 정책이다. 2026-10-06 ~ 10-08 사이 볼트에 반영됐지만 배포되지 않은 CLAUDE.md 4.12 와 규칙 2건도 함께 싣는다.

### Changes

- **점폴더 동기화 정책 (`directory-structure.md` · 이번 릴리스의 신규 변경)** — Obsidian Sync 는 `.obsidian` 외 점폴더를 동기화하지 않고, 점폴더를 다른 방법으로 실시간 동기화하면 `.git` 손상·비밀값 유출·머신 전용 훅 경로 실행·symlink 의 실제 폴더 복제·캐시 충돌이 생긴다. 그래서 (1) 공유할 에이전트 설정은 일반 폴더 `90. Settings/94. Agent Settings/` 에 두고, (2) 각 머신에서 점폴더 symlink 를 상대경로로 한 번 만들고, (3) 머신 전용 설정은 동기화하지 않고, (4) `.git` 은 git 으로만 옮기고, (5) rsync 류에서는 `.git .claude .codex .agents .smart-env .trash node_modules` 를 제외한다.
	- 새 머신 절차를 절대경로에서 **상대경로 symlink** 반복문으로 바꾸고 `hooks/` 링크와 훅 `chmod +x` (Obsidian Sync 가 실행 권한을 떨어뜨림), Sync 의 "기타 파일 유형" 설정을 추가.
	- LLM Wiki 위성도 같은 패턴으로 이관 (Claude·Codex·스킬 3갈래 정본 표). 같은 구조가 공개 스타터킷 `cmds-llm-wiki` v1.12.0 · `cmds-vault` v1.3.0 에도 들어갔다 (링크 복구용 `setup-agent-links` 스크립트 포함).
- **컨텍스트 다이어트 (CLAUDE 4.12, 2026-10-06)** — Related System Files 인용블록의 `@` import 를 CMDS.md 하나만 남기고 제거 (인용블록 안의 `@` 도 실제 import 됨). 세션 시작 컨텍스트 실측 111K → 89K. AGENTS.md 에만 있던 Claude 필요 규칙 3개를 § On-Demand System Files 로 이전.
- **advanced-uri 액션 이름 정정 (`wikilink-rules.md` · `frontmatter-standard.md`, 2026-10-08)** — `adv-uri`(현행 기본)와 `advanced-uri`(1.44.0 이전 이름) 둘 다 정상 액션이다. 기존 "adv-uri 는 존재하지 않는 액션" 서술과 해당 anti-pattern 을 삭제. `open` 폴백의 `.md` 확장자는 선택. `wikilink-rules.md` 의 `@` import 예시도 CLAUDE 4.12 패턴에 맞춤.
- **스타터킷 버전 주장 갱신 (CMDS 2.14)** — `cmds-llm-wiki` v1.11.0 → v1.12.0.

### 보류
- 볼트의 `🏛 CMDS Guide.md` 에 2026-09-29 frontmatter `tags` 변경이 있으나 버전·changelog 기록이 없어 이번 배포본에는 넣지 않았다 (배포본은 v4.12.0 과 같은 2.11).

---

## v4.12.0 — 2026-09-21 (Agent scope 분리 + 누적 미배포분 릴리스)

### File Version Snapshot

| File | Version | Δ from v4.11.0 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.11 | ⬆ 4.9 → 4.11 |
| AGENTS.md | 2.16 | ⬆ 2.12 → 2.16 |
| ANTIGRAVITY.md | 2.8 | ⬆ 2.5 → 2.8 |
| CMDS.md | 2.13 | ⬆ 2.10 → 2.13 |
| 🏛 CMDS Guide.md | 2.11 | ⬆ 2.10 → 2.11 |
| 🏛 CMDS Head Quarter.md | 1.8 | — |
| DESIGN.md | 1.2 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

> 이 릴리스는 **2026-09-03 ~ 09-21 사이 누적된 미배포 변경**을 함께 싣는다. v4.11.0 배포 이후 5개 파일이 개별적으로 갱신됐으나 매크로 엔트리가 끊기지 않아 라이브에 반영되지 않은 상태였다 (`system-version-audit.py` 가 "미배포 변경 5건" 으로 검출).

### Changes

- **Agent scope 분리 (CLAUDE 4.11 · 이번 릴리스의 신규 변경)** — project-scope(`<vault>/.claude/`)와 user-scope(`~/.claude/`)가 **별개 계층**이며 Claude Code 가 양쪽을 모두 읽는다는 사실을 명시. 볼트 밖(`/DEV/` 등)에서도 써야 하는 자산은 **볼트를 정본으로 두고 user-scope 를 symlink** 한다.
	- 배경: 9Yohan 에이전트 9개가 user-scope 일반 폴더에 있어 Obsidian Sync·git 어디에도 포함되지 않은 채 한 머신에만 존재했다. 두 번째 Mac 으로 전파되지 않았고 백업 대상도 아니었다.
	- `directory-structure.md` 에 scope 구분 표 + user-scope 트리 + 새 머신 연결 절차를 추가 (절차 정본).
- **완료 산출물 외부 보관 (Completed Artifact Closeout)** — 개발·검토가 끝난 JSON/PY 보조 산출물을 볼트 밖으로 이관하고, 기획·결과·보관 위치·재개 방법은 메인 볼트 MD 에 남기는 종료 절차. 작업 중의 초기 Inbox 저장과 완료 후 보관을 구분한다. (CLAUDE 4.10 · AGENTS 2.14 · ANTIGRAVITY 2.8 · CMDS 2.13)
- **버전·카운트 드리프트 자동 검출** — `system-version-audit.py` 신설로 "정본이 딴 데 있는 숫자" 를 감시. 경로와 달리 링크가 죽지 않아 아무도 모르는 종류의 드리프트를 잡는다. 첫 수확: `CMDS.md` 의 스타터킷 버전 주장 v1.7.0 → v1.11.0 (넉 달 stale), `ANTIGRAVITY.md` 의 서브카테고리 수 91 → 87 (두 달 stale). (CMDS 2.11 · ANTIGRAVITY 2.6)
- **Cross-vault 참조 방향 교정** — 마더십 `wikiVaultRelated` / 위키 `mainVaultRelated` 의 방향 구분, 실재 대상 기준 advanced-uri 예시, `open` 폴백과 legacy 읽기 호환, 반대 볼트 쓰기 권한 경계를 명시. (Guide 2.11)
- **공통 필드·볼트 프로필 (I01)** — Main/Wiki 프로필 v1.0.1 과 읽기 전용 resolver 진입점. 프로필 선택(`resolved`)과 실제 콘텐츠 검증 PASS 를 구분한다. frontmatter 로컬 탐색 값은 실제 발급·대상 확인한 Hookmark URI 를 쓰되 기존 필드명·legacy 값·Raw 원문과 재현 경로를 보존. (AGENTS 2.15 · 2.16)
- **Git·parity 검사 진입점** — scoped Git 상태 검사와 filesystem parity 를 함께 안내. Claude symlink 정본 경로 검사와 명시 파일 날짜 검사 추가. (AGENTS 2.13)
- **웹 surface 카운트·버전 라벨 정정 (배포 전 sweep 에서 적발)** — 랜딩·docs 의 버전 라벨이 `v4.10.2` 에 정체해 있었다 (v4.11.0 배포 때 HTML sweep 누락). 함께 `eight shared rules` → `nine` (실측 9 — `file-move-rules.md` 누락), `eight slash commands` → `ten` (v4.11.0 에서 `/seeds`·`/harvest` 추가분 미반영), 한국어 대응 표현도 동일 교정. `CLAUDE.md` 본문의 `rules/ (8개 .md)` 3곳도 9 로 정정.

- **메타데이터 날짜 정렬 (E09)** — 변경 이력보다 오래된 `date modified`·`Last Updated` 를 교정일로 갱신. 본문 전체 사실의 재검증이나 공개 배포를 뜻하지 않는다. (CMDS 2.12 · ANTIGRAVITY 2.7)

---

## v4.11.0 — 2026-08-29 (커맨드 8 → 10: /seeds · /harvest · 레거시 0XX 넘버링 전면 폐기)

### File Version Snapshot

| File | Version | Δ from v4.10.2 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.9 | ⬆ 4.8 → 4.9 |
| AGENTS.md | 2.12 | ⬆ 2.11 → 2.12 |
| ANTIGRAVITY.md | 2.5 | ⬆ 2.4 → 2.5 |
| CMDS.md | 2.10 | ⬆ 2.9 → 2.10 |
| 🏛 CMDS Guide.md | 2.10 | — |
| 🏛 CMDS Head Quarter.md | 1.8 | ⬆ 1.7 → 1.8 |
| DESIGN.md | 1.2 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

### Changes

- **CMDS Process 커맨드 8 → 10 확장**
	- `/seeds` — 제목만 걸어둔 씨앗 노트를 **씨앗 / 잔해 / How-to** 로 가르고 클러스터링해 글감을 제안하며, `📚 101 Interests`(개념의 모음)와 `📚 102 Topics`(이질적인 것의 연결 → 창발) 허브 노트를 생성. 마더십 전용, 월 1회 주기.
	- `/harvest` — 7볼트 생태계를 가로질러 **끊긴 쌍 · 이미 컴파일된 씨앗 · 위키 고아 · 개념 drift** 4종을 수확. companion 볼트(JoonLab·Admin·GOBI)는 거버넌스상 읽기 전용, 분기 1회 주기.
	- 분리 근거: 제목만 있는 노트는 결함이 아니라 **의도적 백로그**이며, 씨앗과 잔해를 가르는 일 자체가 판단이다. read-only 진단인 `/lint` 의 계약에 맞지 않아 전용 생성 커맨드로 분리했다. `/lint`·`/status` 는 카운트 포인터만 제공.
- **레거시 0XX 카테고리 넘버링 전면 폐기** — 구 체계(`📚 015 Generative AI`, `📚 044 Machine Learning`, `📚 011 Interests`, `🏛 000 YHN Home` 등) **49종 · 922 인바운드**가 `09. Legacy/` 안에 3중 복제로 살아 있으면서 Obsidian 의 basename resolve 를 통해 현행 노트의 링크를 흡수하고 있었다.
	- **454개 파일**의 링크를 현행 체계로 이관 (미매핑 0건). `📚 047 Syntax, Codes, and Prompts` 는 참조 노트 내용에 따라 492 Prompts(59) / 491 Codes(8) 로 분배.
	- `🏛 000 YHN Home` → `🏛 CMDS Head Quarter` 리다이렉트 후 구 허브 노트 격리. CMDS.md 의 중복 hub 항목과 HQ 의 자기참조 줄 제거.
	- 구 카테고리 파일 **79개 격리**, 이관된 레거시 노트 중 고유 내용 **208개를 Inbox 로 승격** (`00. Inbox/2026-08-29-legacy-0xx-promoted/`).
- **깨진 wikilink 수정** — `🏛 CMDS Head Quarter` L133 `[[📚 903 clTeaching & Curriculum Division]]` (실파일명에 없는 `cl` 삽입 오염, 2026-08-19 유입). 클릭 시 Inbox 에 빈 placeholder 를 만드는 상태였고, backup·share 사본에도 전파돼 있었다. 9종 시스템 파일 wikilink 전수 검증 결과 실제 파손은 이 1건.
- **배너 날짜 drift 소급 정정** — CMDS.md 배너가 v2.9(07-02) 에 머문 채 08-24 편집분이 changelog 없이 반영돼 53일간 stale 이었던 것을 v2.10 으로 기록. HQ 도 동일 패턴(48일)을 v1.8 로 정리. 감사 플레이북이 지적한 "3자 날짜 불일치" 회귀의 재발 사례.
- Hygiene: `index:` 방향 위반 8건 정정(📚/📖 → 🏷), 개행문자 포함 파일명 4건 정규화, Live Scribe 전사 출력 경로를 볼트 루트 `Transcripts/` → `00. Inbox/08. Transcripts/08-2. STT` 로 이전.

## v4.10.2 — 2026-08-27 (Cross-Vault 상호참조 표준 — advanced-uri + 방향별 필드)

### File Version Snapshot

| File | Version | Δ from v4.10.1 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.8 | ⬆ 4.7 → 4.8 |
| AGENTS.md | 2.11 | ⬆ 2.10 → 2.11 |
| ANTIGRAVITY.md | 2.4 | — |
| CMDS.md | 2.9 | — |
| 🏛 CMDS Guide.md | 2.10 | — |
| 🏛 CMDS Head Quarter.md | 1.7 | — |
| DESIGN.md | 1.2 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

### Changes

- **Cross-vault 상호참조 표준 신설** (`wikilink-rules.md` §6 정본): 볼트 간 링크는 `obsidian://advanced-uri` 마크다운 링크가 표준. 방향별 frontmatter 필드 — 마더십 노트 → 위키 페이지는 `wikiVaultRelated:`, 위키 페이지 → 마더십 노트는 `mainVaultRelated:` (기존 필드 존치, 형식만 갱신).
- **폴백 규칙**: 대상 볼트에 `obsidian-advanced-uri` 플러그인이 없으면 기본형 `obsidian://open?vault=...&file={path without .md}` 사용.
- **Anti-pattern 성문화**: 액션명 `adv-uri` 오타, `obsidian: //` 콜론 뒤 공백, 미인코딩 filepath, 폴백형에 `.md` 부착 — 전부 조용히 죽는 링크의 원인.
- `frontmatter-standard.md` Optional Properties 에 `wikiVaultRelated`/`mainVaultRelated` 정의 추가. CLAUDE.md Cross-Vault Reference Convention·인용 표기·v2 필드 목록, AGENTS.md v2 필드 목록 갱신. `/query`·`/merge`·`/lint` 커맨드 스펙 및 위성 `CMDS_LLM_Wiki` CLAUDE/AGENTS 의 `mainVaultRelated` 형식 동기 갱신.
- Hygiene: tags inline 회귀 복원 (CLAUDE/CMDS/Guide 3파일, 6번째 재발).

## v4.10.1 — 2026-08-22 (Periodic 로그 이관 — Inbox → 10. CMDS Process/15. Periodic)

**트리거**: 사용자 지시 "daily·weekly는 저널이 아니라 로그 기록 — 적정 폴더로 이동" — 4년치 데일리 308개 + 위클리 4개를 트리아지 구역(Inbox)에서 시계열 로그 홈으로 이관.

### File Version Snapshot

| File | Version | Δ from v4.10.0 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.7 | ⬆ 4.6 → 4.7 |
| AGENTS.md | 2.10 | — |
| ANTIGRAVITY.md | 2.4 | — |
| CMDS.md | 2.9 | — |
| 🏛 CMDS Guide.md | 2.10 | ⬆ 2.9 → 2.10 |
| 🏛 CMDS Head Quarter.md | 1.7 | — |
| DESIGN.md | 1.2 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

### Changes

- **폴더 이관**: `00. Inbox/01. Daily Notes/` (01-1. Planners 빈 폴더, 01-2. Weekly Notes 포함) 폐지 → `10. CMDS Process/15. Periodic/` 신설 (`Daily/` 데일리 로그 2022~, `Weekly/` 위클리 회고). 근거: 데일리·위클리는 트리아지 대상이 아닌 영구 시계열 로그로 Inbox 성격과 모순, qmd 인덱스·/inbox·/status·/lint 의 Inbox 스캔 노이즈 제거.
- **CLAUDE.md 4.7**: /daily·/weekly 산출 경로 표 갱신.
- **🏛 CMDS Guide.md 2.10**: Folder Structure 트리 갱신 (Inbox 행 제거 + 15. Periodic 추가), Graph View 필터 예시 경로 교체, tags inline 회귀 6번째 재수정 (noise 5종 복귀분 제거 + 리스트 포맷 복원).
- **rules/directory-structure.md**: Inbox 트리에서 01. Daily Notes 제거, 10. CMDS Process 하위에 15. Periodic 추가.
- **연동 갱신 (볼트 내부, 배포 대상 외)**: 커맨드 5종(daily/weekly/status/lint/inbox) 경로 계약, Obsidian daily-notes·periodic-notes 플러그인 설정 (잘려 있던 weekly 폴더 `00. Inbox/01. Da` 복구 포함), 데일리 템플릿·노트 252건의 base/dataview 폴더 필터 일괄 치환.

---

## v4.10.0 — 2026-08-17 (Periodic Agent Notes — 데일리 노트 에이전트 체제)

**트리거**: 사용자 지시 "이제는 에이전트가 데일리 노트 자동으로 쓰게 할거야" — tp(Templater) 함수 중심 데일리 템플릿을 에이전트 작성 체제로 전환하고 규칙을 시스템 파일에 성문화.

**왜 v4.10.0 (minor) 인가**: 새 운영 체제(Periodic Agent Notes) 도입 — CLAUDE/AGENTS/ANTIGRAVITY 에 신규 섹션, rules/frontmatter-standard.md 에 AI 작성자 표기 컨벤션 추가.

### File Version Snapshot

| File | Version | Δ from v4.9.5 |
|------|:-------:|:------------------:|
| CLAUDE.md | 4.6 | ⬆ 4.5 → 4.6 |
| AGENTS.md | 2.10 | ⬆ 2.9 → 2.10 |
| ANTIGRAVITY.md *(private)* | 2.4 | ⬆ 2.3 → 2.4 |
| CMDS.md | 2.9 | — |
| 🏛 CMDS Guide.md | 2.9 | — (frontmatter tags 위생만) |
| 🏛 CMDS Head Quarter.md | — | — |
| DESIGN.md | 1.2 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

### Changes

- **Periodic Agent Notes 체제 신설** (CLAUDE 4.6 / AGENTS 2.10 / ANTIGRAVITY 2.4): `/daily` (매일 draft 21:23 + 어제 확정 04:53, OmniControl `daily-note`·`daily-note-final` 잡) 와 `/weekly` (일 21:41) 를 에이전트 작성 시간 축 기록으로 문서화. **하루의 경계 04:00 KST** — 자정 이후 새벽 작업은 전날 노트에 편입 (finalize 모드). 멱등성 `dailyStatus: pending → filled → final`, 템플릿 재삽입 금지 (과거 이중 삽입 사고 7회), 사람 영역(사람 한 줄·To Do·Log) 불변. 데일리 "스냅샷" 표 (md 카운트, 사람/기계 생성 분리, 백업 상태, 타임존) 가 /weekly 의 원천 데이터.
- **rules/frontmatter-standard.md**: Optional Properties 에 `model:` / `effort:` AI 작성 노트 표기 컨벤션 추가 (LLM Wiki 페르소나 컨벤션 이식) + 데일리 전용 `timezone:` / `dailyStatus:` 명시.
- 볼트 내부 자산 (배포 대상 아님): `Template_01. Daily Note.md` 에이전트 체제 재설계 (tp 최종판은 `92. Templates (archived)/` 에 아카이브), `.claude/commands/daily.md` 신설.
- 위생: 🏛 CMDS Guide frontmatter inline tags 회귀 복원 (6번째 재발 — 노이즈 8종 제거, hyphen 리스트).

---

## v4.9.5 — 2026-07-13 (Inbox Transcripts 2계층 재구조화)

**트리거**: 사용자 지시 "인박스에 Transcripts 폴더 신설 + 구조 개선" — 인박스(대기열)와 아카이브를 분리하는 2계층 설계 승인.

**왜 v4.9.5 (patch) 인가**: 스키마·정책 변경 없는 폴더 구조 현행화. 미사용 `08. Unlisted` 를 `08. Transcripts` (raw 전사본 착륙 레인 08-1. Plaud / 08-2. STT / 08-3. Manual) 로 재구조화하고, `06. Automation/06-3. STT` 를 08-2 로 이관. 변경 파일은 🏛 CMDS Guide (2.9) + rules/directory-structure.md 2개.

### File Version Snapshot

| File | Version | Δ from v4.9.4 |
|------|:-------:|:-------------:|
| CLAUDE.md | 4.5 | — |
| AGENTS.md | 2.9 | — |
| ANTIGRAVITY.md | 2.3 | — |
| CMDS.md | 2.9 | — |
| 🏛 CMDS Guide.md | **2.9** | ⬆ Inbox 폴더 트리 갱신 — 08. Unlisted → 08. Transcripts (Plaud/STT/Manual 레인), 06. Automation 에서 STT 제거 |
| 🏛 CMDS Head Quarter.md | 1.7 | — |
| DESIGN.md | 1.2 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

### Changes

- **🏛 CMDS Guide 2.9**: Folder Structure 트리에서 `08. Unlisted/`(미분류·미사용) → `08. Transcripts/` (raw 전사본 착륙 레인, 처리 후 `40. Docs/44. Transcripts` 아카이브) 갱신. `06. Automation` 주석에서 06-3. STT 제거 (08-2 로 이관).
- **rules/directory-structure.md**: 같은 트리 변경 반영 (Automation 주석, 08. Transcripts 레인 + 아카이브 포인터).
- **볼트 실물 변경 (배포 외)**: `08. Unlisted` → `08. Transcripts` 개명 + 3 레인 생성, `.stt.md` 13개 이관, 인박스/아카이브 가이드 노트 2개 신설 (`Transcripts Inbox Guide` · `Transcripts Archive Guide`), `.claude/commands/inbox.md` 폴더 표 갱신.
- **웹 surface**: index.html·docs/index.html 버전 문자열 v4.9.4 → v4.9.5.
- **위성**: ⑥ cmds-vault / ⑦ CMDS_LLM_Wiki dep — 시스템 파일 개수·division·focus axis 변경 없음 → no-op 점검. ⑧ starter-kit 3-place drift — report-only 점검.

---

## v4.9.4 — 2026-07-12 (CLAUDE.md 경량화 diet)

**트리거**: 사용자 지시 "CLAUDE.md 검토하고 경량화" — 제안 3그룹 (A 파일 내부 중복 / B @import rules 중복 / C 저가치·stale) 중 **A+B 승인** (중복만 제거, 콘텐츠 정책 변경 없음).

**왜 v4.9.4 (patch) 인가**: 스키마·정책·아키텍처 변경 없는 콘텐츠 diet. 삭제분은 전부 같은 파일 내 다른 위치 또는 @import 되는 `.claude/rules/` 에 정본이 존재하는 중복 — 정보 손실 없음. 변경 파일은 CLAUDE.md 1개 (848→722줄, 53.7→48.2KB, token-estimate 14000→12500).

### File Version Snapshot

| File | Version | Δ from v4.9.3 |
|------|:-------:|:-------------:|
| CLAUDE.md | **4.5** | ⬆ 경량화 diet — 동기화 8-destination 목록 3회→1회 (ASCII 다이어그램·자동화 플로우 블록 제거, bash 정본 유지) · Claude Settings Sync → directory-structure.md 포인터 압축 · When to Use Which File 리스트 제거 (9-file 표와 중복) · 멤버 별 vault 매핑 표 → 한 줄 · Decision Tree → AGENTS.md 압축형 통일 · frontmatter 필드 리스트·Mermaid 요약·Special Characters 제거 (@import rules 중복) · heredoc description 필드 + 'EOF' quote 버그 픽스 |
| AGENTS.md | 2.9 | — |
| ANTIGRAVITY.md | 2.3 | — |
| CMDS.md | 2.9 | — |
| 🏛 CMDS Guide.md | 2.8 | — |
| 🏛 CMDS Head Quarter.md | 1.7 | — |
| DESIGN.md | 1.2 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

### Changes

- **CLAUDE.md 만 변경** — 그룹 A (파일 내부 중복 5건): 동기화 목록 3회 반복 → 인트로 문단 + bash 명령 (정본) 1세트, When to Use Which File 리스트, 멤버 매핑 표, Special Characters 섹션, Decision Tree 장문형. 그룹 B (@import rules 중복 3건): Claude Settings Sync 트리·이유 (→ directory-structure.md), frontmatter 필드 리스트 (→ frontmatter-standard.md), Mermaid 핵심 3가지 (→ mermaid-rules.md).
- **별도 최소 픽스**: Vault Commands heredoc — 7필드 표준 위반 (`description` 누락) 보완 + `<< 'EOF'` 인용 때문에 `$(date +%Y-%m-%d)` 가 리터럴로 박히던 기존 버그 수정 (`<< EOF`).
- **유지 (의도적)**: Pre-Flight / Essential 이중 요약 (AGENTS·ANTIGRAVITY 와 3-파일 parity), 배포 bash 명령 (감사 플레이북이 지정한 동기화 명령 정본), 누락 방지 룰 #1·#2, frontmatter changelog 전체 (역사 기록 무수정 원칙), 그룹 C 후보 (Obsidian CLI·Vault Commands·Canonical Guide References·플러그인 목록 — 사용자가 유지 선택).
- **웹 surface**: index.html·docs/index.html 버전 문자열 v4.9.3 → v4.9.4.
- **위성**: ⑥ cmds-vault / ⑦ CMDS_LLM_Wiki dep — 시스템 파일 개수·division·focus axis 등 위성이 참조하는 사실 변경 없음 (CLAUDE.md 내부 중복 정리뿐) → no-op 점검. ⑧ starter-kit 3-place drift — report-only 점검.

---

## v4.9.3 — 2026-07-02 (전수 감사 픽스 — 멀티에이전트 audit)

**트리거**: 사용자 지시 "cmds system file 전체 점검하고 개선" — Fable 5 멀티에이전트 감사 (finder 17 + verifier 60, 총 77 agents) 가 mothership 9 files + rules 8 + commands 8 + satellite 코어를 전수 검사. raw 127 findings → 적대 검증 후 confirmed 픽스 일괄 적용.

**왜 v4.9.3 (patch) 인가**: 스키마·아키텍처 변경 없는 정합성 픽스 모음 (사실 오류·stale 카운트·깨진 링크·회귀 재수정). 단 6개 공개 .md 전부 + rules 2개 변경이라 전체 재배포.

### File Version Snapshot

| File | Version | Δ from v4.9.2 |
|------|:-------:|:-------------:|
| CLAUDE.md | **4.4** | ⬆ tags 회귀 5차 재수정 · 동기화 다이어그램 DESIGN.md 누락 · cross-vault wikilink 2곳 → obsidian URL · /query 서술 정정 · 91→87 · v4.2 하드코딩 제거 · token-estimate 실측화 |
| AGENTS.md | **2.9** | ⬆ audience 에서 Gemini 선두 표기 제거 (ANTIGRAVITY 우선·fallback 명시) · 백틱 wikilink 정정 · mermaid-rules 로딩 목록 추가 |
| ANTIGRAVITY.md | **2.3** | ⬆ App Sync 경로 오류 (00. Inbox/ prefix 누락) · mermaid-rules 추가 · 날짜 3자 동기화 |
| CMDS.md | **2.9** | ⬆ tags stray 3 재발 제거 · 스타터킷 v1.4.0→v1.7.0 · 최상위 폴더 9→10 · 폴더 wikilink → 백틱 · 필수 프로퍼티 7개 완전 표기 · 91→87 |
| 🏛 CMDS Guide.md | **2.8** | ⬆ tags 노이즈 회귀 재제거 · merge 예시 CMDS:/index: 방향 오류 · 템플릿 5종 description/date modified 보완 · CMDS 중복 정의 제거 · index: 시스템 파일 예외 명문화 · 폴더 트리 실측 6개 추가 |
| 🏛 CMDS Head Quarter.md | **1.7** | ⬆ 91→87 · 인덴트/trailing 정규화 · Links:: 자기참조 제거 · Companion Vaults (6) 표 확장 |
| DESIGN.md | **1.2** | ⬆ 미실존 스킬 2종 교체 · cmds-visual-gen 반영 · cross-vault wikilink → obsidian URL · 4-way → 8-way 정정 · 깨진 링크 구문 정리 |
| BRAIN.md *(internal)* | (Gobi-managed) | 공개 bio 박사수료 표기 제거 (사용자 피드백 룰) · 연락처 placeholder 채움 |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | frontmatter 7필드 보완 (type/aliases/author 추가, description 영어화) |

### Changes

- **Rules**: `mermaid-rules.md` 도형 표 정정 (trapezoid/평행사변형 뒤바뀜 — 공식 문법 정합), `video-project-workflow.md` (인덱스 aliased 링크 + 하드코딩 프로젝트 표 → 인덱스 위임), `directory-structure.md` (01. Articles·_Gobi_Captures 추가 + 비 CMDS 루트 폴더 각주), `frontmatter-standard.md` (시스템 파일 index: 예외 명문화)
- **Commands**: status/lint "5 system files" → 9 · lint 빈 파일 체크에 지식 씨앗 carve-out (2026-06-10 정책) · lint/query/share allowed-tools 와 본문 워크플로 정합 (Edit/Write 추가) · connect stray tags 제거 + qmd mothership 컬렉션 정식 사용 · query qmd 헤지 제거 · share 라우팅 맵 현행화 (cmds-sns-promo/cmds-lecture-builder/cmds-shorts-builder/cmds-visual-gen, essay-reviewer-korean agent 표기, 706 오타) · inbox Antigravity 레인 · `.codex/commands/share.md` + `.agents/skills/share/SKILL.md` parity 동기화
- **신규**: `90. Settings/96. Index/🏷 Books.md` 생성 — Guide·frontmatter-standard·/merge 가 지시해온 인덱스의 실체 부재 해소 (인바운드 12건 resolve)
- **웹 surface**: index.html·docs/index.html 의 v4.9.0 stale 버전 문자열 → v4.9.3
- **위성 (⑦)**: CMDS_LLM_Wiki Core Context v2.4 (9yohan 경로·5+1 카운트·명령 7→11·macro 동기화), satellite CLAUDE/AGENTS (스타터킷 v1.7.0 소급·CMDSPACE/ 경로 오류·archives 경로), LLM-Wiki-Starter-Kit.md v2.5 (Visibility Public 실측·v1.7.0·구조 미리보기 재작성), Multi-Vault Architecture 가이드 9건 (Admin pair 자기모순·GOBI sync 행·카운트 통일·qmd 등록 완료 반영), log.md 무괄호 헤더 14건 정규화
- **위성 (⑥)**: cmds-vault Guide 의 시스템 파일 열거에 DESIGN 추가 — PR 워크플로 준수, 브랜치 `audit/design-md-author-enumeration` 커밋 (main 직접 push 안 함)
- **위성 (⑧, report-only)**: cmds-llm-wiki 3-place 모두 v1.7.0 일치 (drift 없음). 단 `_starter-kit/` 루트에 구버전 v1.6.2.zip 잔존 (archives/ 에 중복) + cmds-vault GitHub Release 가 v1.0.0 에 정체 (태그 v1.2.0 존재, Release 미발행) — 사용자 결정 대기

---

## v4.9.2 — 2026-06-23 (wikilink-rules §4 Dependency Update)

**트리거**: 회의록·프로젝트 파일을 이동·개명하는 작업 중, "파일 이동·개명·삭제 시 인바운드 의존 링크를 함께 갱신하라"는 규칙이 배포 rule `wikilink-rules.md` 에 부재함을 확인. 사용자 지시로 §4 신설.

**왜 v4.9.2 (patch) 인가**: 6개 시스템 .md 스키마·콘텐츠 변경 없이, 배포 8 rules 중 `wikilink-rules.md` 1개에 §4 섹션만 추가. 구조 변경 없음 → patch. 단 rule = 배포 surface 이므로 Vercel 재배포 수행.

### File Version Snapshot (9 files 변경 없음, rules bundle 만 변경)

| File | Version | Δ from v4.9.1 |
|------|:-------:|:-------------:|
| CLAUDE.md | 4.3 | — |
| AGENTS.md | 2.7 | — |
| ANTIGRAVITY.md | 2.2 | — |
| CMDS.md | 2.8 | — |
| 🏛 CMDS Guide.md | 2.7 | — |
| 🏛 CMDS Head Quarter.md | 1.6 | — |
| DESIGN.md | 1.1 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

### Changes

- **wikilink-rules.md §4 추가** — "파일 이동·개명·삭제 → 의존 파일 갱신(Dependency Update)". 변경 전 `grep -rl` 인바운드 전수 → basename 변경 시 전 링크 갱신(표 셀 `\|`) → `@import` 경로 → 인덱스·MOC·허브 → 변경 후 0건 재검증 체크리스트.
- 8 rules 중 `wikilink-rules.md` 만 변경. 6개 시스템 .md 변경 없음.
- ③ DEV (`rules/` + `files/rules/`) 갱신, `CMDS-System-Files.zip` 재생성, ⑤ Vercel 재배포.
- 위성: ⑥ cmds-vault 스타터킷 rules 동일 갱신은 PR 로 별도 진행(다른 기여자 있어 main 직접 push 금지). ⑦ CMDS_LLM_Wiki dep / ⑧ starter-kit drift 는 본 변경과 무관(no-op).

---

## v4.9.1 — 2026-06-16 (CLAUDE.md tags 회귀 hotfix)

**트리거**: v4.9.0 배포(5/30~31) 이후 mothership `CLAUDE.md` 의 `tags` 가 2026-06-05 에 다시 inline 포맷 + stray 숫자 태그 (`[CMDS, system, 1, 2]`) 로 mangle 됨. 동일한 `1, 2` 잔존 버그가 3.8 / 4.0 / 4.1 에 이어 **4번째 재발**. Obsidian inline-tag 변환 등 외부 요인 추정.

**왜 v4.9.1 (patch) 인가**: 콘텐츠·rule·web surface 변경 없는 frontmatter 위생 hotfix. 구조 변경 없음 → patch.

### File Version Snapshot

| File | Version | Δ from v4.9.0 |
|------|:-------:|:-------------:|
| CLAUDE.md | **4.3** | ⬆ 4.2 → 4.3 (tags 회귀 재수정, 리스트 포맷 복원) |
| AGENTS.md | 2.7 | — |
| ANTIGRAVITY.md | 2.2 | — |
| CMDS.md | 2.8 | — |
| 🏛 CMDS Guide.md | 2.7 | — |
| 🏛 CMDS Head Quarter.md | 1.6 | — (date-modified drift only) |
| DESIGN.md | 1.1 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

### Changes

- **CLAUDE.md tags 회귀 수정** — `[CMDS, system, 1, 2]` → 정상 YAML 리스트 (`- CMDS` / `- system`). stray `1, 2` 제거. CLAUDE micro 4.2 → 4.3.
- **재발 패턴 기록** — 동일 버그 4번째 (3.8 / 4.0 / 4.1 / 4.3). 근본 원인 추적은 follow-up (Obsidian inline-tag 변환 가설).
- **date drift 정리** — HQ `date modified`(06-11) 등 배포본 대비 drift 동기화.
- 콘텐츠·rule·web surface 변경 없음 — Vercel 재배포 불요, GitHub 코드 히스토리에만 반영.

---

## v4.9.0 — 2026-05-30 (8→9 Propagation Complete + Engine Hardening)

**트리거**: v4.8.0 (5/27) 에서 8→9 전환은 *체계 선언* 만 완료됐고, 실제 web surface (index/docs/OG/README) 와 sync 엔진 (system-docs-updater) 은 여전히 5-file·5-way 가정을 잔존시킨 채였음. 이번 릴리즈는 그 propagation 을 끝까지 밀어붙이고, 누락을 구조적으로 막는 엔진 보강을 함께 수행.

**왜 v4.9.0 (minor) 인가**: 단순 라벨 갱신이 아니라 *공개 surface 전반의 6-file/8-rule 정합성 확보* + *sync 엔진의 count-canon 내장* — 운영 신뢰성 자체의 업그레이드. patch 아니라 minor.

### File Version Snapshot

| File | Version | Δ from v4.8.0 |
|------|:-------:|:-------------:|
| CLAUDE.md | **4.2** | ⬆ 4.1 → 4.2 (8→9 propagation 잔존 표현 정리, count-canon 정합) |
| AGENTS.md | **2.7** | ⬆ 2.6 → 2.7 (동일 — 9-file/6-public/8-rule 정합) |
| ANTIGRAVITY.md | **2.2** | ⬆ 2.1 → 2.2 (동일 — count-canon 정합) |
| CMDS.md | **2.8** | ⬆ 2.7 → 2.8 (count-canon 정합 + minor edits) |
| 🏛 CMDS Guide.md | **2.7** | ⬆ 2.6 → 2.7 (count-canon 정합) |
| 🏛 CMDS Head Quarter.md | **1.6** | ⬆ 1.5 → 1.6 (placeholder corruption 수정 + DESIGN.md 등재) |
| **DESIGN.md** | **1.1** | ⬆ 1.0 → 1.1 (header de-stale + §9 follow-up 정리, 6번째 공개 다운로드로 surface) |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

### Changes

- **8→9 propagation 완료** — 모든 web surface (index.html / docs/index.html / OG 메타 / README.md) 의 "5 files" · "5-way" · stale 라벨을 6-file/9-total/8-rule 로 정렬. v4.8.0 이 선언만 한 전환을 실제 공개 surface 까지 끝까지 반영.
- **HQ placeholder corruption 수정** — 🏛 CMDS Head Quarter 의 깨진 placeholder/링크 잔재 정리, DESIGN.md 항목 정식 등재.
- **DESIGN.md 를 6번째 공개 다운로드로 surface** — files/ 번들·다운로드 목록·Repository Structure 에 DESIGN.md 노출 (이전엔 별도 `/DESIGN.md` 만 존재, 공식 다운로드 surface 미반영).
- **DESIGN.md header de-stale + §9 정리** — "pending 8→9 file restructure" header note 와 §9 Follow-up Actions 의 미완 항목을 완료 상태로 정리.
- **system-docs-updater 엔진 보강** — (1) 5→6 file sweep 으로 확장, (2) count-canon (9 total / 6 public / 3 private / 8 rules) 을 스킬에 내장, (3) **pre-deploy grep gate** 추가 — 배포 전 `5 (core|system|files)` · `5-way` · stale count 패턴을 grep 으로 차단.
- **git 태그 backfill** — 누락됐던 v4.7.0 / v4.8.0 태그를 backfill.
- **cmds-vault DESIGN.md 추가** (v1.2.0) — starter kit 에 DESIGN.md sanitized 사본 추가.
- **satellite count patch** — CMDS_LLM_Wiki 측 잔존 stale count 표현 패치.

---

## v4.8.0 — 2026-05-27 (8→9 Transition + 7-Way Satellite Sync)

**트리거**: 5/22-23 사이 system file 체계가 **8 → 9 files** 로 전환됨 — DESIGN.md 가 precedence 9 (Visual Language tier) 로 신설. 5/20 v4.7.0 이후 메인 볼트는 빠르게 follow-up 변경 (CLAUDE 4.0→4.1, AGENTS 2.5→2.6, ANTIGRAVITY 2.0→2.1, CMDS 2.6→2.7, HQ 1.4→1.5, DESIGN 신규 1.0) 됐으나 DEV/CHANGELOG/HTML 라벨/위성 vault 가 stale 상태로 5일 누적. 사용자 요청: *"항상 시스템 파일 업데이트되면 다 같이 해줘"* — **7-way satellite sync routine** 으로 정식화.

**왜 v4.8.0 (minor) 인가**: DESIGN.md 9번째 파일 추가 + 모든 LLM agent 파일 (CLAUDE/AGENTS/ANTIGRAVITY) 의 Related System Files 표 갱신 = *system file 체계 자체의 확장*. patch 아니라 minor. 동시에 **sync routine 자체가 5-way → 7-way 로 확장** (cmds-vault starter kit + LLM Wiki dependency check 두 위성 단계 추가).

### File Version Snapshot

| File | Version | Δ from v4.7.0 |
|------|:-------:|:-------------:|
| CLAUDE.md | **4.1** | ⬆ 4.0 → 4.1 (8→9 system file transition: Related System Files 표에 DESIGN.md precedence 9 추가, body 의 "8 system files" → "9 system files") |
| AGENTS.md | **2.6** | ⬆ 2.5 → 2.6 (동일 — 9-file scheme 반영) |
| ANTIGRAVITY.md | **2.1** | ⬆ 2.0 → 2.1 (동일 — 9-file scheme 반영) |
| CMDS.md | **2.7** | ⬆ 2.6 → 2.7 (9-file table + minor edits) |
| 🏛 CMDS Guide.md | 2.6 | — |
| 🏛 CMDS Head Quarter.md | **1.5** | ⬆ 1.4 → 1.5 (DESIGN.md 연결) |
| **DESIGN.md** | **1.0** | 🆕 NEW — Visual Language spec (precedence 9), 공개 배포 6번째 파일 |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

### 8 → 9 System Files (precedence layout)

| Tier | precedence | File | Audience | Public? |
|------|:----------:|------|----------|:-------:|
| 🤖 LLM Coding Agents | 1 | CLAUDE.md | Claude Code | ✅ |
| 🤖 LLM Coding Agents | 2 | AGENTS.md | Codex/Cursor/Windsurf | ✅ |
| 🧪 Vendor-Specific | 3 | ANTIGRAVITY.md | Gemini IDE | ❌ |
| 📚 Context & Standards | 4 | CMDS.md | All LLM | ✅ |
| 📚 Context & Standards | 5 | 🏛 CMDS Guide.md | User + AI | ✅ |
| 📚 Context & Standards | 6 | 🏛 CMDS Head Quarter.md | User + AI | ✅ |
| 🧠 Gobi Persona | 7 | BRAIN.md | Gobi agent + 사람 | ❌ |
| 🧠 Gobi Persona | 8 | BRAIN_PROMPT.md | Gobi agent | ❌ |
| **🎨 Visual Language** | **9** | **DESIGN.md** | **All agents producing visual output** | ✅ |

→ **공개 6개** (5→6 으로 확장: CLAUDE/AGENTS/CMDS/Guide/HQ + **DESIGN**), 비공개 3개 (ANTIGRAVITY/BRAIN/BRAIN_PROMPT) 변동 없음.

### Sync Routine Upgrade: 5-way → 7-way (mothership + 2 satellites)

v4.7 에서 도입한 5-way (backup → share → DEV → GitHub → Vercel) 에 **위성 2개** 를 명시 단계로 추가:

- **⑥ cmds-vault** (starter kit, https://github.com/johnfkoo951/cmds-vault) — 메인 5 system file 의 sanitized + starter-specific 재작성 사본. **단순 복사 ❌, frontmatter only sync 가 default** (사용자 결정 — starter 본문은 의도적 재작성이라 보존). v1.0.0 → v1.1.0 commit + push.
- **⑦ CMDS_LLM_Wiki** (satellite vault) — 자체 CLAUDE.md/AGENTS.md 가 메인을 *동적 참조* 하는 모델 (Karpathy LLM Wiki schema). 메인 변경은 LLM Wiki 의 dynamic reference 가 자동 흡수 — 단, "N system files" 등 stale count 표현이 있으면 패치. **이번에는 잔존 표현 없음 → no-op ✅** (의존성 모델의 가치 증명).

### cmds-vault v1.1.0 변경

이전 v1.0.0 (2026-05-02) 이후 25일간 stale. 사용자가 선택한 "frontmatter only" sync:

- 5 파일 모두: `date modified: 2026-04-28` → `2026-05-27`
- 5 파일 모두: version bump + changelog entry "Synced from mothership v4.8.0"
- 🏛 CMDS Guide.md: tags noise 6개 (`index`, `NoteClass`, `operation`, `maps`, `example`, `service`) 제거 — 메인 v2.6 cleanup 따라옴
- 본문은 starter-specific 표현 그대로 유지 ("this starter vault", `Upstream reference:` 헤더)

### Install Snapshot (v4.8.0)

```bash
curl -O https://system.cmdspace.work/files/CMDS-System-Files.zip
unzip CMDS-System-Files.zip   # → 6 public files + 8 rules (이전 5+8 에서 +1)
git clone --branch v4.8.0 https://github.com/johnfkoo951/cmds-system-files.git
```

### 사용자 약속 (영구 기록)

> *"항상 내 시스템 파일 업데이트 되면 다 같이 해줘"* (2026-05-22) — 앞으로 메인 system file 수정 시 **7-way sync 가 default 루틴**. 5-way 만 끝내고 위성 빼먹지 말 것.

---

## v4.7.0 — 2026-05-20 (CMDS.md Diet · System Files Dedup · 5-Way Sync)

**트리거**: 사용자 지적 — *"CMDS.md 캐릭터 너무 많다"*. 전체 8 system file 검증 후 CMDS.md 가 43,856자 / 883줄로 비대화 확인. 주요 원인은 다른 파일과의 중복 콘텐츠 (Working Environments 4중복, Key Directories vs `.claude/rules/directory-structure.md`, Command Suite 상세 vs CLAUDE.md, Quick Reference 표 vs 본문 9 카테고리).

**왜 v4.7.0 (minor) 인가**: 단순 cleanup 이 아니라 **CMDS.md 의 정체성 재정의** — "철학·사용자·9 카테고리·CMDS Process 의 정본" 으로 좁히고, "기술 정본" 은 CLAUDE.md / `.claude/rules/` 로 위임. 다른 시스템 파일 (CLAUDE / Guide) 도 stray tag 정리. 또한 **5-way sync 패턴 도입** (기존 4-way 에 GitHub push 단계 명시 추가).

### File Version Snapshot

| File | Version | Δ from v4.6.0 |
|------|:-------:|:-------------:|
| CLAUDE.md | **4.0** | ⬆ 3.9 → 4.0 (tags `[CMDS, system, 1, 2]` → `[CMDS, system]`, 3.8 changelog 가 claim 했지만 실제 미적용된 수정을 진짜로 반영) |
| AGENTS.md | 2.5 | — (header 날짜만 갱신) |
| ANTIGRAVITY.md | 2.0 | — (header 날짜만 갱신) |
| CMDS.md | **2.6** | ⬆ 2.5 → 2.6 (**Moderate diet**: 43,856 → 33,519 chars, -23.6%) |
| 🏛 CMDS Guide.md | **2.6** | ⬆ 2.5 → 2.6 (tags noise 5개 제거: `태그는자유로워야지`, `maps`, `example`, `service`, `index`) |
| 🏛 CMDS Head Quarter.md | 1.4 | — (header 날짜만 갱신) |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

### CMDS.md Diet (Moderate ~28k 목표, 결과 33.5k)

- ❌ **삭제**: Working Environments & Sync · Public Deployment 섹션 — CLAUDE.md / AGENTS.md / ANTIGRAVITY.md 와 4중복
- ❌ **삭제**: Key Directories & Their Roles (~100줄) — `.claude/rules/directory-structure.md` 가 정본
- ❌ **삭제**: Command Suite 상세 (28줄) — CLAUDE.md "CMDS Process Command Suite" 가 정본 → 1단락 요약 + 링크
- ❌ **삭제**: Quick Reference 카테고리 표 — 본문 9 카테고리와 자체 중복
- 🔻 **축약**: System Documentation Overview — When to Reference + Quick Decision Tree 를 한 줄 routing block 으로
- 🔻 **축약**: Note Properties & Metadata — 스키마는 [[🏛 CMDS Guide]] 와 frontmatter-standard 로 위임
- 🔄 **갱신**: Vault Statistics 날짜 (2026-03-15 → 2026-05-20)
- ✅ **유지**: 9 카테고리 전문 (사용자 결정) · Workflow Patterns · Understanding User Intent · Guiding Principles

### Header Sync (전체 6개 public-deployable files)

모든 헤더 `Last Updated` 와 frontmatter `date modified` 를 **2026-05-20** 으로 통일. 이전 상태: CLAUDE 2026-05-04, 나머지 2026-05-03 ~ 2026-05-05 혼재.

### Sync Process Upgrade: 4-way → 5-way

스킬 `system-docs-updater` 의 `All-in-One Sync Command` 가 기존 ① backup → ② share → ③ DEV → ④ Vercel 4단계였는데, **④ GitHub push 를 명시적 단계로 추가**해 5-way 로 확장. 사용자 mental model "백업 → 동기화 → github → 홈페이지" 와 1:1 매핑. GitHub repo 는 Vercel 자동배포 없음을 다시 명시 (사고 패턴 #2 재발 방지).

### Install Snapshot (v4.7.0 기준)

```bash
curl -O https://system.cmdspace.work/files/CMDS-System-Files.zip
unzip CMDS-System-Files.zip
git clone --branch v4.7.0 https://github.com/johnfkoo951/cmds-system-files.git
```

---

## v4.6.0 — 2026-05-13 (Design System Surface + Share Folder Catch-Up)

**트리거**: Google Stitch 의 `DESIGN.md` 패턴([google-labs-code/design.md](https://github.com/google-labs-code/design.md)) 도입 결정 + 5/4-5 vault 편집이 share 폴더로 sync 안 된 채 ~9일 stale 상태 발견 (사고 패턴 #2 재발).

**왜 v4.6.0 (minor) 인가**: 이번 릴리즈는 단순 catch-up 이 아니라 **새 public surface 추가**. `DESIGN.md` 와 `design-tokens.json` 은 *AI 코딩 에이전트가 CMDS 디자인 시스템을 직접 학습할 수 있는 새 진입점* 이고, Claude 디자인 시스템·Figma Tokens Studio·Style Dictionary 등 외부 도구가 fetch 하는 정본이 됨. patch (v4.5.4) 가 아니라 minor bump 가 의미상 맞음.

### File Version Snapshot

| File | Version | Δ from v4.5.3 |
|------|:-------:|:-------------:|
| CLAUDE.md | 3.9 | — |
| AGENTS.md | 2.5 | — |
| ANTIGRAVITY.md | 2.0 | — |
| CMDS.md | 2.5 | — |
| 🏛 CMDS Guide.md | 2.5 | — |
| 🏛 CMDS Head Quarter.md | 1.4 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

(8 파일 micro 버전 무변경 — 이번 매크로 bump 는 *기존 파일 변경* 이 아니라 *새 자산 추가* 와 *share 폴더 catch-up* 이 트리거. 5/4-5 vault 편집은 의도적으로 micro bump 안 친 minor edit 들로 처리됨.)

### Added

- **`DESIGN.md`** — Google `design.md` alpha spec 준수. YAML frontmatter (colors / typography / rounded / spacing / layout / components) + canonical section order markdown body. CMDS Green/Pink 듀얼 모드, SF Pro + Pretendard 타이포 시스템 정본화.
- **`design-tokens.json`** — DTCG / Tokens Studio for Figma 호환. light/dark 모드를 별도 token set 으로 분리, `{core.*}` alias 로 brand palette 참조. Figma Variables 자동 import 가능.

### Fixed (share folder drift — 사고 패턴 #2 재발 대응)

5/4 share 스냅샷 (May 4 20:12) 이후 vault 에서 추가 편집되었지만 `files/` 에 반영 안 된 3개 파일을 catch-up sync:

- `files/CLAUDE.md` (vault 5/4 22:10) — ~2h drift
- `files/CMDS-Guide.md` (vault 5/5 12:57) — ~17h drift
- `files/CMDS-Head-Quarter.md` (vault 5/4 21:39) — ~1.5h drift
- `files/CMDS-System-Files.zip` 재생성 (75139 B → 75258 B) — 5 files + 8 rules 반영

### Distribution Policy (재확인)

8개 system file 중 **공개 5개만** `files/` 에 포함:
- ✅ 공개: CLAUDE.md / AGENTS.md / CMDS.md / 🏛 CMDS Guide / 🏛 CMDS Head Quarter
- ❌ 비공개 (vendor / persona): ANTIGRAVITY.md (Gemini 전용) / BRAIN.md / BRAIN_PROMPT.md (Gobi 전용)

이번 릴리즈에서 ANTIGRAVITY.md 를 share 에 추가할지 검토했으나, CMDS.md 의 분배 정책에 따라 *vendor-specific* 으로 분류해 비공개 유지 결정.

### Install Snapshot (v4.6.0 기준)

```bash
# 풀 ZIP 다운로드
curl -O https://system.cmdspace.work/files/CMDS-System-Files.zip
unzip CMDS-System-Files.zip
# → CLAUDE.md, AGENTS.md, CMDS.md, CMDS-Guide.md, CMDS-Head-Quarter.md + rules/ (8개)

# 또는 GitHub tag 로 고정
git clone --branch v4.6.0 https://github.com/johnfkoo951/cmds-system-files.git
# (tag 는 이 commit 에서 생성됨)

# 디자인 시스템 자산 (이번 릴리즈에 신설)
curl -O https://system.cmdspace.work/DESIGN.md
curl -O https://system.cmdspace.work/design-tokens.json
```

### Sequencing Rule 적용 결과

v4.5 에서 도입한 *deploy 후 변경은 반드시 재배포* 룰에 따라 이번 catch-up + DESIGN.md 추가도 모두 `vercel deploy --prod` 로 라이브 반영 완료. live label `v4.6.0 · 2026-05-13` 까지 동시 갱신.

---

## v4.5.3 — 2026-05-04 (Landing Page Version Label Sync)

**트리거**: 사용자 스크린샷 — system.cmdspace.work 랜딩 페이지에 *"CMDS v4.3 · 2026-04-19 업데이트"* 배지가 stale. 시스템 파일은 v4.5.2 까지 잘 따라왔으나, **랜딩 페이지 / 문서 페이지의 버전 라벨은 별개의 수동 갱신 대상** 이라 누락. 사고 패턴 #4 = "marketing surface drift".

### File Version Snapshot

| File | Version | Δ from v4.5.2 |
|------|:-------:|:-------------:|
| CLAUDE.md | 3.9 | — |
| AGENTS.md | 2.5 | — |
| ANTIGRAVITY.md | 2.0 | — |
| CMDS.md | 2.5 | — |
| 🏛 CMDS Guide.md | 2.5 | — |
| 🏛 CMDS Head Quarter.md | 1.4 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

(시스템 파일 무변경 — 랜딩/문서 페이지만 갱신)

### Changes

**`DEV/index.html`** (4 patches):
- 버전 배지 EN: `v4.3 · Updated 2026-04-19` → `v4.5.2 · Updated 2026-05-04`
- 버전 배지 KO: `v4.3 · 2026-04-19 업데이트` → `v4.5.2 · 2026-05-04 업데이트`
- "seven shared rules" → "eight shared rules" (4 occurrences in EN: meta description, og:description, twitter:description, hero lede)
- "일곱 개의 공유 규칙" → "여덟 개의 공유 규칙" (KO hero lede)

**`DEV/docs/index.html`** (7 patches):
- title / og:title / og:image:alt / twitter:title / twitter:image:alt / brand-version: `v4.3` → `v4.5.2`
- hero-eyebrow: `CMDS · 2026-04-19 · v4.3` → `CMDS · 2026-05-04 · v4.5.2`

### 사고 패턴 #4 명시 + 누락 방지

`SKILL.md` 의 Pre-Deploy Checklist 에 **"랜딩 페이지 버전 라벨" 항목 신설** (4-way sync 의 0번째 단계 격으로 격상). 매크로 version 바뀔 때마다 grep 로 `v4\.[0-9]` / `2026-` / `seven|eight|일곱|여덟` 패턴 sweep 의무화.

→ "5 destinations sync" 가 사실은 **6번째 surface (마케팅 랜딩) 까지 포함해야** 완전했음. v4.5.3 이후로는 marketing surface 까지 7-way 정렬.

---

## v4.5.2 — 2026-05-04 (2-Layer Version System Formalized)

**트리거**: 사용자 질문 — *"파일마다 버전 넘버가 다른 게 괜찮나? 전체 버전은 어디에서 관리해?"* — 정당한 지적이지만 답이 묵시적으로만 존재했음. 이번에 명시적 시스템화.

### File Version Snapshot

| File | Version | Δ from v4.5.1 |
|------|:-------:|:-------------:|
| **CLAUDE.md** | **3.9** | ⬆ 3.8 → 3.9 |
| AGENTS.md | 2.5 | — |
| ANTIGRAVITY.md | 2.0 | — |
| CMDS.md | 2.5 | — |
| 🏛 CMDS Guide.md | 2.5 | — |
| 🏛 CMDS Head Quarter.md | 1.4 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

### Changes

- **CHANGELOG.md** 상단에 "📐 2-Layer Version System" 섹션 추가 — 매크로(이 changelog) vs 마이크로(파일별 frontmatter `version:`) 구분 명시
- **모든 매크로 entry 에 File Version Snapshot matrix 의무화** — v4.5.2/v4.5.1/v4.5/v4.4 까지 backfill 완료 (이전은 추정값으로 표기)
- **SKILL.md** (system-docs-updater) 에 매트릭스 템플릿 + 버전 번호 규칙 (매크로 = `v{maj}.{min}.{patch}`, 마이크로 = `{maj}.{min}`) 추가
- **CLAUDE.md v3.9**: "📦 System Files Deployment" 섹션에 2-Layer Version System 표 명시. 다음 LLM 세션이 자동으로 매크로/마이크로 구분 인지

### Why 2 Layers (정당화)

| Layer | 답하는 질문 | 비유 |
|-------|------------|------|
| 🌐 매크로 (CHANGELOG) | "외부 사용자가 다운받는 ZIP 의 스냅샷 버전?" | `package.json` 의 `"version"` |
| 🔬 마이크로 (frontmatter) | "이 파일이 얼마나 진화했나?" | `node_modules/<lib>/package.json` 의 각 lib version |

둘 다 의미 있고 보완적. 단점은 매핑 추적 — 그래서 매크로 entry 마다 matrix 의무화로 보완.

---

## v4.5.1 — 2026-05-04 (Frontmatter Cleanup)

**트리거**: CLAUDE.md 의 `tags: [CMDS, system, 1, 2]` 에 stray numeric `1, 2` 가 어떤 자동 편집으로 leak. 본문은 무변경, frontmatter만 정상화.

### File Version Snapshot

| File | Version | Δ from v4.5 |
|------|:-------:|:-----------:|
| **CLAUDE.md** | **3.8** | ⬆ 3.7 → 3.8 |
| AGENTS.md | 2.5 | — |
| ANTIGRAVITY.md | 2.0 | — |
| CMDS.md | 2.5 | — |
| 🏛 CMDS Guide.md | 2.5 | — |
| 🏛 CMDS Head Quarter.md | 1.4 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

### Changes

- CLAUDE.md frontmatter: `tags: [CMDS, system, 1, 2]` → `tags: [- CMDS, - system]` (proper YAML array)
- `1, 2` 는 precedence/audience leak 으로 추정 (이전 자동 편집의 artifact)
- 본문 0 byte 변경, ZIP 74,639 bytes (74,542 에서 +97 bytes — frontmatter 차이만)

---

## v4.5 — 2026-05-04 (4-Way Sync Workflow + Share Folder Restored + Sequencing Rule)

### File Version Snapshot

| File | Version | Δ from v4.4 |
|------|:-------:|:-----------:|
| **CLAUDE.md** | **3.7** | ⬆ 3.5 → 3.7 (3.6 + 3.7 in same cycle) |
| AGENTS.md | 2.5 | — |
| ANTIGRAVITY.md | 2.0 | — |
| CMDS.md | 2.5 | — |
| 🏛 CMDS Guide.md | 2.5 | — |
| 🏛 CMDS Head Quarter.md | 1.4 | — |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

**트리거 #1 (share folder)**: v4.4 배포 직후 사용자 지적 — `40. Docs/47. CMDS Docs/cmds-system-files-share/` (sanitized 외부 공유본) 가 4월 18일 이후 16일간 stale 상태로 방치됨. 원인은 `system-docs-updater` 스킬의 옛 "Quick Update Command" 가 backup 만 다루고 share 는 별도 섹션으로 분리되어 있어 매번 누락됨. 운영 워크플로 자체를 4-way fan-out 으로 재설계.

**트리거 #2 (sequencing)**: v4.5 첫 배포 후 CHANGELOG.md 에 v4.5 entry 추가 → git push → 사용자 지적 "GitHub 은 했으면서 왜 라이브는 안 해?". 원인은 ④ Vercel deploy 가 그 순간의 DEV 폴더 *스냅샷* 을 배포하는데, 그 이후 추가된 콘텐츠는 라이브에 반영 안 됨. GitHub repo 와 Vercel 자동배포 미연결 (수동 CLI 만) 이라 git push 로는 라이브 갱신 불가. → **Sequencing Rule** 명시.

### CLAUDE.md v3.5 → v3.7 (precedence 1)

"📦 System Files Deployment" 섹션 재작성:
- 단순 flow 다이어그램 → **4-way fan-out 다이어그램** (① 백업 → ② 공유 → ③ DEV → ④ Vercel 시각화)
- 단순 `vercel deploy` 명령 → **All-in-One bash 스크립트** (4 destinations 모두 처리, sed sanitize 포함)
- "⚠️ 누락 방지 룰" 박스 + 16일 stale 사고 사례 명시
- 자동화 흐름 설명도 4-way 명시로 갱신

### system-docs-updater 스킬 재구성

`~/.claude/skills/system-docs-updater/SKILL.md`:
- 기존 "Quick Update Command" (backup만) + 별도 "Quick Share Command" → **단일 "All-in-One Sync Command"** 통합
- "4-way Sync Pre-Deploy Checklist" 추가 (체크박스 4개 — 모두 ✅ 후에만 deploy)
- 누락 사고 패턴 #1, #2, #3 명시
- 자동 leak 검증 (`exit 1` if SANITIZE 룰 미커버 시 중단)
- Quick Verification Command 추가 (배포 후 즉시 실행 가능한 라이브 검증)

### Share 폴더 복구 + sanitization 강화

7개 share 파일 (5 system + SKILL_share + system-docs-map_share) 모두 즉시 재생성:
- SANITIZE 룰 확장 — 기존 5개 (`vault-path` · `구요한` · `바람빛교회` · ...) 에 5개 추가 (`Yohan Koo` · `johnfkoo951` · `Cmdspace.contact@gmail.com` · `dev-path` · `home`)
- 자동 leak 검증 통과 (실제 개인정보 0건)

### 영속화 (다음 세션부터 자동 적용)

3중 안전망:
1. **CLAUDE.md** (precedence 1, 항상 LLM 컨텍스트 로드) — 4-way 명시
2. **SKILL.md** — All-in-One Sync Command (구조적으로 누락 불가)
3. **메모리** (`feedback_system_files_4way_sync.md`) — MEMORY.md 인덱스에 추가, 모든 새 세션에서 자동 로드

### 검증 결과 (4 destinations 동시 갱신)

| Destination | Files | mtime | 상태 |
|-------------|:---:|:---:|:---:|
| ① 백업 | 6 | 00:06 | ✅ |
| ② 공유 | 7 | 00:06 | ✅ leak 0건 |
| ③ DEV | 5 + 8 rules + ZIP | 00:06 | ✅ |
| ④ Vercel | system.cmdspace.work | 200 OK | ✅ |

---

## v4.4 — 2026-05-03 (8-File Scheme + Codex/Antigravity Lanes)

### File Version Snapshot

| File | Version | Δ from v4.3 |
|------|:-------:|:-----------:|
| CLAUDE.md | 3.5 | ⬆ ~3.3 → 3.5 |
| AGENTS.md | 2.5 | ⬆ ~2.3 → 2.5 |
| **ANTIGRAVITY.md** | **2.0** | ⬆ bare → 2.0 (full rewrite) |
| CMDS.md | 2.5 | ⬆ ~2.3 → 2.5 |
| 🏛 CMDS Guide.md | 2.5 | ⬆ ~2.3 → 2.5 |
| 🏛 CMDS Head Quarter.md | 1.4 | ⬆ 1.2 → 1.4 |
| BRAIN.md *(internal)* | (Gobi-managed) | — |
| BRAIN_PROMPT.md *(internal)* | (Gobi-managed) | — |

**트리거**: 다중 AI agent 운영 정착 — Codex 일상 사용 본격화 + Antigravity (Google Gemini) 시스템 파일 모더나이즈 + 8개 system file 의 precedence 정합성 확보.

### 8-File System Scheme 확립

볼트 내 시스템 파일을 4 그룹 8 파일로 정렬 (precedence 1-8):

| Group | Files | Precedence |
|-------|-------|:---:|
| 🤖 LLM Coding Agents | CLAUDE.md · AGENTS.md | 1, 2 |
| 🧪 Vendor-Specific | ANTIGRAVITY.md (Gemini) | 3 |
| 📚 Context & Standards | CMDS.md · 🏛 Guide · 🏛 HQ | 4, 5, 6 |
| 🧠 Gobi Persona | BRAIN.md · BRAIN_PROMPT.md | 7, 8 |

**공개 배포 (이 사이트)**: precedence 1, 2, 4, 5, 6 — 즉 5개 파일. ANTIGRAVITY/BRAIN/BRAIN_PROMPT 는 vendor/product 전용이라 미배포.

### AI Agent Output Lanes — 6 → 8 lane

`00. Inbox/03. AI Agent/` 산출물 분리 lane 확장:

```
03-1/03-2: Claude Code (MBP / Studio)
03-3/03-4: OpenClaw (MBP / Studio)
03-5/03-6: Codex (MBP / Studio)        ← v4.3에서 추가
03-7/03-8: Antigravity (MBP / Studio)  ← v4.4에서 추가
```

odd = MBP, even = Studio 컨벤션.

### 파일별 변경 요약

- **CLAUDE.md** v3.4 → **3.5**: Antigravity 03-7/03-8 lane 반영, 배포 flow rules count 7→8 (blank-line-rules.md 포함), "8 system files 중 5개 공개" 명시
- **AGENTS.md** v2.4 → **2.5**: Antigravity 03-7/03-8 lane 추가, ANTIGRAVITY 가 별도 system file 임을 명시
- **CMDS.md** v2.4 → **2.5**: precedence 3→4 정렬 (ANTIGRAVITY 가 3 차지), Antigravity lane 본문 반영, stray numeric tag (`3`) 제거
- **🏛 CMDS Guide** v2.4 → **2.5**: precedence 4→5 정렬, Antigravity lane 추가, `94. System Prompts/` → `94. Agent Settings/claude/` 폴더 rename 반영, `99. Format/` 중복 entry 제거, Sync Settings lane 표기 갱신, Version History 백필 (v2.3/v2.4/v2.5)
- **🏛 CMDS Head Quarter** v1.3 → **1.4**: precedence 5→6 정렬, Antigravity 03-7/03-8 lane 추가
- **(비공개) ANTIGRAVITY.md** bare → **2.0**: 전체 modernization — 8-file scheme 의 precedence 3 vendor-specific 자리 부여, 죽은 `00. Inbox/03. Antigravity/` 경로를 03-7/03-8 lane 으로 교체, frontmatter 표준화 (description/audience/precedence/version/changelog 추가), Required Properties 5→7 (description 추가), 모든 룰 파일 `@` 참조 추가, file reference 3-way decision tree 반영

### 룰 (`.claude/rules/`)

- 8개 룰 파일 정렬 — `blank-line-rules.md` 신규 포함 (Obsidian-tight markdown 강제)
- `file-creation-rules.md`, `directory-structure.md` 모두 03-7/03-8 lane 반영
- `wikilink-rules.md` 대폭 확장 — 파일 참조 3종 결정 트리 (`[[wikilink]]` · `@import` · 백틱) + 외부 경로 / 코드 식별자 표기 가이드

### 정합성 검증

전수 스캔 결과:
- ✅ Precedence 1→2→3→4→5→6 완벽 정렬
- ✅ "5 Core Files" 잔존 0건 (전부 "8 system files"로 갱신)
- ✅ `03-1~03-4` outdated 표기 0건
- ✅ `03. Antigravity/` 죽은 경로 의도적 경고 2건만 잔존 (사용 금지 안내용)
- ✅ stray numeric tag artifact 제거 (CMDS `[..., 3]`, ANTIGRAVITY `[..., 1]`)

---

## v4.3 — 2026-04-19 (Visual Identity + Web Redesign)

**트리거**: 사용자 요청 — "시스템 파일 페이지를 새로운 웹 스타일로 리빌딩 하려 해" + 공식 CMDS 로고 에셋 6종 정식 등록 + OG 이미지 시스템 정비.

### 신규 페이지 · 구조 개편

- **랜딩 + 문서 분리**: `/` (마케팅 랜딩) · `/docs/` (기술 문서) · `/index-brutalist.html` (구버전 아카이브)
- **Editorial Documentation 스타일** 신규 구축 (Apple SF Pro × CMDS Green × Stripe docs 영감)
  - 3컬럼 레이아웃 (사이드바 · 본문 · TOC)
  - marked.js 로 MD 인라인 렌더 + YAML frontmatter 추출 표시
  - ⌘K Command Palette 전역 검색 (titles + file paths + fulltext + 하이라이팅)
  - 코드블록 progressive disclosure copy 버튼 (opacity 0.4 → pre:hover 0.85 → btn:hover 1)
  - KO/EN 토글 · Light/Dark 토글 · scroll spy · 자동 TOC · 더블클릭 스크롤 상/하단 토글

### 신규 에셋

- **공식 로고 6종 정식 등록** (`/assets/logos/`)
  - `cmds-logo-round.png` — 파비콘 · 헤더 brand mark (28px)
  - `cmds-logo-black.png` / `cmds-logo-white.png` — 아이콘 only
  - `cmds-logo-typo-black.png` / `cmds-logo-typo-white.png` — 로고 + 타이포 lockup
  - `cmds-typo-white.png` — 타이포 only
- **OG 이미지 시스템** (`/assets/og/`)
  - `og-landing.png` (1200×630, 라이트 녹색 그라디언트)
  - `og-docs.png` (1200×630, 다크 핑크 그라디언트)
  - `templates/*.html` 재생성용 HTML 템플릿
- **자동 빌드 스크립트** — `/scripts/build-og.sh` (Chrome headless 로 HTML → PNG 변환)

### CMDS Color System v2.0 → v2.5 대폭 확장

기존 v1.0 에서 2.5 로 5단계 진화 (볼트 `50. Assets/51. Brand/CMDS Color System.md`):

- **v2.0** — CI/BI 분리, 라이트/다크 토큰, Obsidian 그래프 팔레트, Apple 타이포 스택
- **v2.1** — Copy Button Progressive Disclosure, CSS Specificity 주의, Interaction Patterns (더블클릭 스크롤), Component Recipes
- **v2.2** — `.accent-word` 클래스 확정 (인라인 style 금지), Full-Bleed CTA 다크 핑크 그라디언트, Cross-Page Navigation
- **v2.3** — 공식 로고 에셋 6종 등록, Logo Usage Rules
- **v2.4** — 히어로 상단 로고 기본 사용 안 함 결정 (헤더 + 하단 lockup 으로 분산)
- **v2.5** — OG 이미지 시스템 정식 등록 (1200×630 규격, 메타 17종 체크리스트, 자동 생성 스크립트)

### CI/BI 디자인 결정 기록

- **Brand mark (로고)** — 테마 무관 `#134538` CMDS Dark Green 고정 (CI)
- **Primary CTA 버튼**:
  - 라이트: `#134538` + `#fff` 흰 글씨
  - 다크: **`#E985A2` CMDS Pink** + `#0b0f0d` 어두운 글씨
  - hover: `#1a5d4b` (green-hover) / `#D16C8A` (pink-dark)
- **Accent highlights** — 라이트=녹색 · 다크=핑크 자동 전환 (`.accent-word` 클래스)
- **Full-Bleed CTA 블록** — 라이트 녹색 그라디언트 / 다크 핑크 그라디언트

### 시스템 파일 업데이트

- **CLAUDE.md** — "📦 System Files Deployment" 섹션 신설 (Vercel · Cloudflare · DEV 폴더 · 배포 명령)
- **AGENTS.md** — "Public Deployment" 간결 요약 + CLAUDE.md 참조
- **CMDS.md** — "Public Deployment of System Files" 철학 수준 언급
- `date modified` 모두 2026-04-19

### 인프라 · 배포 명확화

- **Vercel 프로젝트 "cmds-system-files-v2"** 의 "v2" 는 인프라 세팅의 2차 시도 (v1 orphaned) — 시스템 파일 콘텐츠 버전 v4.x 와 **무관**
- DEV 폴더 `/Users/yohankoo/DEV/cmds-system-files/` 가 **배포 소스 폴더** 로 확정
- 배포 명령: `cd /DEV/cmds-system-files && vercel deploy --prod --yes`
- GitHub `johnfkoo951/cmds-system-files` 는 코드 히스토리 백업 (Vercel 자동 배포 연결 없음, 수동 배포)
- 도메인: Cloudflare DNS (`system.cmdspace.work` A record → `76.76.21.21` Vercel)

### 사용성 개선

- **Cross-Page Navigation** — docs 헤더에 "Home" + "GitHub" inline nav (랜딩 ↔ 문서 왕복)
- **더블클릭 빈 공간 → 스크롤 토글** — 상단 절반: 최하단 이동 · 하단 절반: 최상단 이동
- **KO/EN 토글 + Light/Dark 토글** — localStorage 저장, 시스템 다크모드 자동 감지
- **파비콘** — inline SVG `§` → 실제 라운드 로고 PNG 로 교체

### 공개 안내문

- 볼트 `70. Outputs/71. Published/2026-04-19-CMDS System Files 공개 안내문.md` 신설
- 6가지 버전: SNS 긴 (한/영) · 카카오톡 짧은 (한/영) · 카카오톡 3분할 (한/영)
- "Fork the architecture. Keep the philosophy." CMDSPACE 공식 tagline 확정

---

## v4.2 — 2026-04-15 (CMDS Process Command Suite)

**트리거**: 사용자 지시 — "cmds 프로세스에 맞게 connect merge develop share 로 하면 어떨까? inbox 명령어는 인박스 파악하는데 쓰고 c m d s 명령어들 통해서 각각 프로세스에 맞게 구조화하는 것이 중요할듯."

### 신규 파일 생성 (8개 슬래시 커맨드)

`90. Settings/94. Agent Settings/claude/commands/` 에 8개 커맨드 파일 신설:

1. `inbox.md` — 9개 inbox 서브폴더 스캔 + AskUserQuestion 라우팅 (router only)
2. `connect.md` — inbox → 📖 100 Themes, 자동 분류·중복제거·stub (low-friction)
3. `merge.md` — N개 노트 → 1개 📖 200 Literature, multi-dialog 합성 (heaviest)
4. `develop.md` — method 적용 + artifact 생성 (code/prompt/curriculum/specialty)
5. `share.md` — 기존 skills 자동 위임 오케스트레이션 (thebetter-writer, markdown-slides 등)
6. `lint.md` — 단계별 위생 점검 scope (inbox/connect/merge/develop/share/all)
7. `query.md` — 볼트 + LLM Wiki 검색, 결과는 해당 CMDS 카테고리에 file-back (별도 폴더 X)
8. `status.md` — 단계별 노트 수 + 추천 액션 one-screen snapshot

### 5개 시스템 파일 업데이트

1. **CLAUDE.md** — "CMDS Process Command Suite (2026-04-14+)" 섹션 신설 (Cross-Vault Query 다음)
	- 8 커맨드 역할 표, 결정 트리, 설계 결정 기록, 전형적 세션 패턴
2. **AGENTS.md** — "CMDS Process Command Suite" 섹션 신설 (Templates 다음)
	- 다른 AI 에이전트용 요약 + slash command 미지원 런타임에서의 대안 가이드
3. **CMDS.md** — "Command Suite: CMDS Process as Operational Verbs" 섹션 신설 (Working with CMDS System 안)
	- 커맨드를 CMDS Process 의 operational verb 로 격상, 철학/맥락 해설
4. **🏛 CMDS Guide.md** — "CMDS Process Command Fields (v2.2, 2026-04-14+)" 섹션 신설 (Properties 안)
	- 신규 v2 프로퍼티 10개 공식 등록 (mergePurpose, sourceNotes, mainVaultRelated, developSources, shareSourceNotes, shareFormat, sharePurpose, queryOrigin, querySources, sourceInbox)
5. **🏛 CMDS Head Quarter.md** — "CMDS Process Commands (2026-04-14+)" 섹션 신설 (CMDS Process 다음)
	- 네비게이션 허브에 8 커맨드 한 줄 요약 등재

### 주요 설계 결정 (사용자 승인)

1. **Vocabulary**: LLM Wiki 의 ingest/query/lint 대신 CMDS Process (Connect/Merge/Develop/Share) 어휘 채택. Satellite 와 mothership 의 workflow 언어 분리.
2. **Inbox = Router only**: `/inbox` 는 절대 write 안 함. `AskUserQuestion` 으로 multi-select 스코프 받고 stage 커맨드로 위임.
3. **Share = Orchestrator only**: `/share` 는 content 직접 작성 금지. 기존 13개 skills (thebetter-writer, markdown-slides, tone-writer, pptx-cmds, series-writer, social-media-content-adapter, course-designer, markdown-video, business-docs 등) 로 자동 라우팅.
4. **Query results ≠ separate folder**: 사용자 정책 "내 모든 노트가 쿼리의 소재이고 결과" — `/query` 결과는 적합한 CMDS 카테고리 (220 Personal Insights, 210 Literature Reviews 등) 로 분류. LLM Wiki 의 `30. Queries/` 같은 origin-based 폴더 구조 거부.
5. **Automation density**: `/connect` auto-pilot (dialog 0~1회), `/merge` 의도적 multi-dialog (synthesis = 정보 손실), `/develop`+`/share` 결정 지점 1~2회, `/lint`+`/status` zero-dialog.
6. **AskUserQuestion 표준화**: stage 커맨드 모두 MCP 도구 사용, `multiSelect` 가능한 경우 활용, max 4 options, "(Recommended)" 첫 번째.
7. **CMDS 카테고리 = 메타데이터**: 100/200 물리 폴더 없음. 모든 노트는 `30. Permanent Notes/`, `60. Collections/` 등 기존 구조에 저장되고 `CMDS:` + `index:` frontmatter 로 카테고리 등록.

### 메모리 파일 신규

`~/.claude/projects/.../memory/cmds-process-commands.md` — 커맨드 존재 + 사용 정책 reference 메모리 추가.

### 왜 v4.2인가

- v4.0/v4.1 이 frontmatter schema 확장이었다면, v4.2 는 **operational layer** 추가.
- 문서 구조나 프로퍼티 schema 는 v4.1 유지 — 새 프로퍼티 10개가 추가됐지만 기존 노트 호환성은 그대로 (backward compatible).
- 가장 큰 변화는 **파일이 아닌 워크플로** — CMDS Process 가 철학에서 실행 가능한 커맨드로 구현됨.

---

## v4.1 — 2026-04-07 (Description Field Standardization)

**트리거**: 사용자 지시 — "생성하는 문서에 항상 YAML에 description 필드를 만들고 영어로 LLM용 설명을 작성하자"

### 변경 사항

1. **필수 프로퍼티 6개 → 7개**
	- `description` 필드가 7번째 필수 프로퍼티로 승격
	- **반드시 영어로 1-2문장** 작성 — LLM의 관련성 판단용 기계 가독 힌트
	- Skill/tool description 스타일: "무엇을 담고 있는가 + 언제 참조해야 하는가"

2. **`.claude/rules/frontmatter-standard.md`** (공용 규칙 업데이트)
	- 필수 프로퍼티 블록에 `description:` 추가
	- Rule #6 신설: "description must be in English"
	- ✅ Good / ❌ Bad 예시 제공

3. **시스템 파일 5개 개별 버전 bump**
	- CLAUDE.md: 3.0 → **3.1**
	- AGENTS.md: 2.0 → **2.1**
	- CMDS.md: 2.1 → **2.2**
	- 🏛 CMDS Guide.md: 2.2 → **2.3**
	- 🏛 CMDS Head Quarter.md: 1.1 → **1.2**

4. **5개 파일 description 필드 영어 변환** (exemplar 역할)
	- 기존 한국어 설명 → 영어 1-2문장으로 재작성
	- 모든 파일이 "what + when to reference" 패턴 준수

5. **CLAUDE.md Pre-Flight Checklist 항목 추가**
	- `[ ] description field present and in English`

6. **CLAUDE.md / AGENTS.md / CMDS.md Essential (Post-Compact) 업데이트**
	- "필수 프로퍼티 6개" → "필수 프로퍼티 7개"

7. **Feedback 메모리 저장**
	- `~/.claude/projects/-Users-yohankoo/memory/feedback_yaml-description-english.md`

### 왜 v4.1인가

- v4.0(2026-04-01) Architecture Upgrade의 연장선 — frontmatter schema를 한 필드 확장
- 과거 v2.0 → v2.1(Frontmatter Standard) 패턴과 동일한 성격의 Minor bump
- 기존 6-프로퍼티 노트들과 호환됨 (추가일 뿐 breaking change 아님)

---

## v4.0 — 2026-04-01 (Architecture Upgrade)

**영감**: Claude Code 소스 코드 아키텍처 분석 → 9개 패턴 적용

### 신규 파일 생성
- `.claude/rules/indentation-rules.md` — YAML 2spaces / MD tab 공통 규칙
- `.claude/rules/frontmatter-standard.md` — 필수 6프로퍼티 + 포맷 규칙
- `.claude/rules/file-creation-rules.md` — 출력 경로, 네이밍, 프로젝트 폴더 규칙
- `.claude/rules/wikilink-rules.md` — 옵시디언 위키링크 문법 + YAML 인용 규칙
- `.claude/rules/directory-structure.md` — 볼트 폴더 구조 + CMDS 카테고리

### 전체 파일 공통 변경
1. **`precedence` 추가** — 파일 간 우선순위 명시 (1=CLAUDE → 5=HQ)
2. **`memory-type` 추가** — Claude Code memdir 타입 매핑 (feedback/user/reference)
3. **`required-for` / `optional-for` 추가** — 에이전트 스코핑 (어떤 작업에 이 파일이 필수/선택인지)
4. **`token-estimate` 추가** — 토큰 예산 의식 (AI가 어떤 파일을 우선 로드할지 판단)
5. **`changelog` 추가** — 각 파일 frontmatter에 버전 이력 내장
6. **`<!-- STATIC -->` / `<!-- DYNAMIC -->` 마커** — 캐시 가능 영역 vs 갱신 필요 영역 구분
7. **`## Essential (Post-Compact)` 섹션** — 컨텍스트 압축 후 복구용 핵심 규칙 요약

### 파일별 변경

#### CLAUDE.md (v2.1 → v3.0)
- 중복 규칙을 `@.claude/rules/` 로 분리 (@include 5개)
- Critical Rules 섹션: 인라인 규칙 → @include 참조로 전환
- Pre-Flight Checklist 유지 (빠른 확인용)
- Directory Structure: @include로 교체
- File Creation Rules: @include로 교체
- Note Types 통계 업데이트 (최신 수치 반영)
- Related System Files에 precedence 번호 추가
- `[[wikilink]]`는 옵시디언 탐색용으로 유지, `@include`는 AI 로딩용으로 분리
- 토큰 약 21KB → 예상 ~14KB (rules 포함 시 동일하나 공유 가능)

#### AGENTS.md (v1.0 → v2.0)
- 중복 규칙 60% 제거 → @include 4개로 교체
- Critical Rules 전체를 @include 기반으로 전환
- Directory Structure를 @include로 교체
- 고유 섹션만 유지: Note Types, Status Values, File Prefixes, Templates
- 토큰 약 9KB → 예상 ~5KB (rules 포함 시 동일하나 공유 가능)

#### CMDS.md (v2.0 → v2.1)
- frontmatter 강화: precedence(3), memory-type(user), required-for, token-estimate
- Essential (Post-Compact) 섹션 추가 — 5개 핵심 컨텍스트
- `<!-- STATIC -->` 마커 추가 (System Documentation Overview 이전)
- `<!-- DYNAMIC -->` 마커 추가 (Vault Statistics 이전)
- changelog 필드 추가

#### 🏛 CMDS Head Quarter (→ v1.1)
- frontmatter 강화: precedence(5), memory-type(reference), required-for, token-estimate
- version, changelog 필드 추가

#### 🏛 CMDS Guide (v2.1 → v2.2)
- frontmatter 강화: precedence(4), memory-type(reference), required-for, token-estimate
- tags 정리: 불필요한 태그 제거 (태그는자유로워야지, maps, example, service)
- changelog 필드 추가

### @include vs [[wikilink]] 사용 원칙

| 용도 | 문법 | 예시 |
|------|------|------|
| **AI가 내용을 인라인 로드** | `@path` | `@.claude/rules/indentation-rules.md` |
| **옵시디언 내부 탐색/링크** | `[[name]]` | `[[🏛 CMDS Guide]]` |
| **양쪽 모두 필요** | 둘 다 사용 | `@CMDS.md → [[CMDS.md]]` |

- `@include`: AI 에이전트가 파일 내용을 실제로 읽어야 할 때 (규칙, 구조 정의)
- `[[wikilink]]`: 사용자가 옵시디언에서 클릭하여 이동할 때 (탐색, 참조)
- Related System Files 같이 양쪽 다 필요한 경우: `@파일 → [[파일]]` 형태로 병기

---

## v2.1 — 2026-03-30 (Frontmatter Standard)

### 변경 사항
- 5개 파일 모두 frontmatter에 `description`, `audience`, `scope` 추가
- AI Documents: `type: documentation` 통일
- Human Documents: `type: CMDS` 유지
- 백업/공유 폴더를 `40. Docs/47. CMDS Docs/`로 이동
- system-docs-updater 스킬에 frontmatter 표준 섹션 추가

---

## v2.0 — 2026-03-15 (Full Review)

### 변경 사항
- 5개 파일 전면 리뷰 및 통계 갱신 (5,344+ → 10,000+)
- CLAUDE.md: 백업 경로 오타 수정, GenAI Chats 추가
- CMDS.md: PhD Candidate → PhD ABD, AI Tools 갱신, 50. Assets 섹션 추가
- 🏛 CMDS Head Quarter: CMDS Process 설명 추가, Vault Folders 섹션 추가
- 🏛 CMDS Guide: 폴더 구조 현행화, 새 type 추가
- AGENTS.md: 볼트 규모 갱신
- 백업/공유 파일 동기화
- 에세이 시리즈 9편 작성
- 웹페이지 v3 배포 (system.cmdspace.work)
- ChatGPT 시스템 프롬프트 생성

---

## v1.0 — 2025-09-27 (Initial)

### 생성
- CLAUDE.md 최초 작성
- 이후 AGENTS.md, CMDS.md, Guide, HQ 순차 추가

---

## 파일 위치 참조

| 구분 | 경로 |
|------|------|
| **정본 (5개)** | 볼트 루트: `/CLAUDE.md`, `/AGENTS.md`, `/CMDS.md`, `/🏛 CMDS Head Quarter.md`, `/🏛 CMDS Guide.md` |
| **공통 규칙 (5개)** | `.claude/rules/indentation-rules.md`, `frontmatter-standard.md`, `file-creation-rules.md`, `wikilink-rules.md`, `directory-structure.md` |
| **백업** | `40. Docs/47. CMDS Docs/cmds-system-files/` (`_backup.md`) |
| **공유본** | `40. Docs/47. CMDS Docs/cmds-system-files-share/` (`_share.md`) |
| **웹 배포** | [system.cmdspace.work](https://system.cmdspace.work) |
| **GitHub** | [johnfkoo951/cmds-system-files](https://github.com/johnfkoo951/cmds-system-files) |
| **변경 로그** | 이 파일 (`40. Docs/47. CMDS Docs/cmds-system-files/CHANGELOG.md`) |
