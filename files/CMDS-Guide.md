---
type: CMDS
aliases:
  - CMDS Guide
  - guide
description: "Operational standards guide for the CMDS vault. Defines the 7 required Properties, standard note types, file naming conventions, folder structure, citation styles, and template examples. Reference when creating new notes or validating existing ones."
author:
  - "[[구요한]]"
date created: 2025-09-15T23:39
date modified: 2026-12-12
tags:
  - CMDS
  - system
audience: User + AI
scope: operational-standards
precedence: 5
memory-type: reference
required-for:
  - file-creation
  - standards-compliance
optional-for:
  - search
  - analysis
token-estimate: 8700
links: []
index: "[[🏛 CMDS Head Quarter]]"
version: "2.16"
status: completed
changelog:
  - "2.16 (2026-12-12): Directory 트리의 94. Agent Settings 갱신 (macro v4.18.0) — `codex/`(commands·hooks·agents·README), `agents/`(skills), `local-files/`, `setup-agent-links.sh` 를 더하고 점폴더 세 곳(.claude·.codex·.agents)의 링크 대상임을 적음."
  - "2.15 (2026-12-05): 공통 스키마 묶음 1.1.0 반영 (macro v4.17.0) — `schemaVersion` 현재값과 Directory 트리의 묶음 버전 표기를 1.1.0 으로 고침. 에이전트 레인 트리와 Sync 안내에 03-9 (Grok Bot, MBP 전용) 를 더함. 묶음 1.1.0 은 규칙에만 있던 선택 필드(published 계열·session-link·model/effort 형태·dailyStatus·timezone)를 프로필 선언으로 옮겼고, 필수 7필드와 프로필 선택 결과는 그대로다."
  - "2.14 (2026-10-31): 감사 후속 정리 반영 (macro v4.16.1) — 사용자 승인으로 빈 중복 번호 폴더 `20. Literature Notes/21. Web Articles`·`80. References/86. Omnivore`(89 의 부분집합)를 .trash 로 옮긴 뒤 Folder Structure 트리에서 두 줄 제거."
  - "2.13 (2026-10-30): 전수 감사 4회차 픽스 세트 (macro v4.16.0) — token-estimate 실측화, author·organization 예시 큰따옴표 wikilink, Optional Properties(published*·model/effort·wikiVaultRelated·artifactStatus·session-link) 절 추가, 헤딩 뒤 빈 줄 정리, Collections Index 목록 19종, Folder Structure 실측 정합(_Gobi_Captures 추가·01. Articles 삭제(생성된 적 없음)·23. Sermon 삭제(2026-08-02 폐기)·48. Finance·56. Design References·57. Visual Assets·94 schema/cmux/hooks/scripts·rules 9), 템플릿 예시 4종 tags 하이픈 배열, Sync Settings MBP 14인치, Version History 에 2.12·2.13 반영."
  - "2.12 (2026-10-29): tags 노이즈 세 번째 정리 — 2026-09-29 Linter `move-tags-to-yaml`(저장·파일 전환 때 실행)이 본문 예시 태그 7개(태그는자유로워야지·index·NoteClass·maps·example·operation·service)를 한 줄 배열로 frontmatter 에 올리고 date modified 를 바꾼 기록 없는 변경을 되돌림. 재발 방지로 본문 예시 태그를 백틱으로 감싸 Linter·Obsidian 이 태그로 읽지 않게 함 (Tags·Index·Wis' Rule 절). 배포본·공유본 보류 해제. Last Updated 배너를 다른 시스템 파일처럼 frontmatter 바로 아래(제목 위)로 옮기고 본문 Version 표기를 2.12로 (macro v4.15.1)."
  - "2.11 (2026-09-07): E07 교차 볼트 참조 방향 교정 — 마더십 wikiVaultRelated·위키 mainVaultRelated 구분, 실재 대상의 advanced-uri 예시, open 폴백·legacy 읽기 호환·반대 볼트 쓰기 권한 경계 명시."
  - "2.10 (2026-08-22): 데일리·위클리 로그 이관 반영 — 00. Inbox/01. Daily Notes (01-1. Planners·01-2. Weekly Notes 포함) 폐지, 10. CMDS Process/15. Periodic/ (Daily/·Weekly/) 신설. Folder Structure 트리 갱신 + Graph View 필터 예시 경로 교체."
  - "2.9 (2026-07-13): Inbox 폴더 구조 갱신 — 08. Unlisted(미사용) → 08. Transcripts 재구조화 (raw 전사본 착륙 레인 08-1. Plaud / 08-2. STT / 08-3. Manual). 06. Automation 에서 06-3. STT 를 08-2 로 이관. 인박스(대기열) vs 40. Docs/44. Transcripts(아카이브) 2계층 역할 분리."
  - "2.8 (2026-07-02): 전수 감사 픽스 세트 (macro v4.9.3) — (a) tags 노이즈 회귀 재제거 (v2.6 정리분이 재발했던 것 — 태그는자유로워야지·index·maps·example·service) + 리스트 포맷 복원, (b) merge 예시 frontmatter 의 CMDS:/index: 방향 오류 수정 (📖→📚, 📚→🏷 — direction rule 과 일치), (c) Properties Template Examples 5종에 description 필드 추가 + 누락된 date modified 4건 보완, (d) 날짜 형식 명세를 frontmatter-standard 와 통일 (초 단위 제거), (e) 표준 Type 목록 CMDS 중복 등재·프로퍼티 CMDS 이중 정의 제거, (f) index: 프로퍼티에 시스템 파일 예외 명문화, (g) Folder Structure 에 실존 폴더 6개 추가 (01. Articles·53·54·65·66·76), (h) Version History 에 v2.6/v2.7 백필."
  - "2.7 (2026-05-30): v4.9.0 pass — added 🔗 Related System Files section with DESIGN.md (precedence 9) visual-standards cross-link; banner/version synced to 2.7."
  - "2.6 (2026-05-20): Tags noise 정리 — `태그는자유로워야지`, `maps`, `example`, `service`, `index` 제거 (vault 일반 태그 시스템과 의미 충돌). Last Updated 헤더 동기화."
  - "2.5 (2026-05-03): Aligned precedence to 8-file scheme (4→5). Added Antigravity 03-7/03-8 output lanes. Fixed `90. Settings/94. Agent Settings/` → `94. Agent Settings/claude/` (folder rename was missed). Removed duplicate `90. Settings/98. Format/` entry. Updated Sync Settings lane reference (03-1~03-4 → 03-1~03-8). Backfilled Version History with v2.3/v2.4/v2.5 entries."
  - "2.4 (2026-05-03): Added Codex MBP/Studio AI Agent folders and clarified description double-quote examples."
  - "2.3 (2026-04-07): 필수 프로퍼티 7개로 확장 (description 추가, English required for LLMs)"
  - "2.2 (2026-04-01): precedence/memory-type/token-estimate 추가, tags 정리"
  - "2.1 (2026-03-15): 폴더 구조 현행화, 새 type 추가"
share: true
share_link: https://canny-buffalo-436.convex.site/note/bq2eal9k.html
share_expires: 2026-01-29T11:02:12.926Z
---
> **🔄 Last Updated: 2026-12-12** | Backup: `40. Docs/47. CMDS Docs/cmds-system-files/CMDS-Guide_backup.md`

# CMDS Guide

> 📌 **Version 2.16** - Properties 표준화 + 9-file scheme + 교차 볼트 참조 방향·URI 계약 교정 + 본문 예시 태그를 코드로 처리(frontmatter 태그 노이즈 재발 방지)

## Properties
### 필수 Properties (Required)
모든 노트는 다음 7개의 필수 properties를 포함해야 합니다:
```yaml
---
type:           # 노트 유형 (아래 표준 type 참조)
aliases: []     # 별칭 (배열 형식)
description: "" # 1-2 문장 영어 요약 (LLM용, 반드시 double quote)
author:
  - "[[구요한]]"  # 작성자 (wikilink 형식)
date created:   # 생성일 (YYYY-MM-DD 또는 YYYY-MM-DDTHH:mm)
date modified:  # 수정일 (YYYY-MM-DD 또는 YYYY-MM-DDTHH:mm)
tags: []        # 태그 (배열 형식)
---
```

> ⚠️ **`description` 작성 규칙** (2026-04-07 추가)
> - **반드시 영어로 작성**. LLM(Claude Code, Gemini CLI, ChatGPT 등)이 이 노트의 관련성을 판단할 때 사용하는 기계 가독 힌트입니다.
> - **1-2 문장**, skill/tool description처럼 구체적이고 action-oriented하게.
> - 노트의 내용 + 언제 참조해야 하는지를 함께 제공.
> - ✅ 좋음: `"Meeting minutes from 2026-04-07 LG AX camp retrospective. Contains CEO feedback and next-action items."`
> - ❌ 나쁨: `"회의록"` (한국어), `"This is a note"` (무정보)
### 표준 Properties 정의
#### 날짜 관련
- `date created` - 생성일 (YYYY-MM-DD 또는 YYYY-MM-DDTHH:mm)
- `date modified` - 수정일 (YYYY-MM-DD 또는 YYYY-MM-DDTHH:mm)
- `date` - 이벤트/미팅 날짜 (YYYY-MM-DD)
- `publish_date` - 발행일 (YYYY-MM-DD)
- `year` - 연도 (YYYY)
> ⚠️ **통일 규칙**: 모든 날짜는 ISO 8601 형식 (YYYY-MM-DD) 사용

#### 작성자 및 관계
- `author: ["[[구요한]]"]` - 항상 큰따옴표 wikilink 배열 형식 사용 (필수 템플릿과 동일)
- `attendees: []` - 참석자 목록 (wikilink 배열)
- `organization: [[조직명]]` - 조직 (wikilink)

#### 분류 및 상태
- `type` - 노트 유형 (아래 표준 type 목록 참조)
- `CMDS` - CMDS 카테고리 연결 (예: `[[📚 620 Generative AI]]`)
- `index` - 인덱스 참조 (예: `[[🏷 Meeting Notes]]`)
	- ⚠️ 예외: **9개 시스템 파일** 은 vault 최상위 navigation 문서이므로 `index:` 에 🏛 허브 노트 (`[[🏛 CMDS Head Quarter]]`, `[[🏛 CMDS Guide]]`) 사용을 허용. 일반 노트는 🏷 Index note 만.
- `status` - 상태값
	- ✅ 표준값: `unread` | `reading` | `inProgress` | `completed` | `archived`

#### 평가 및 측정
- `myRate` - 평점 (1-5 scale, 숫자)
- `totalPage` - 총 페이지 수 (camelCase)
- `views` - 조회수

#### 연결 및 참조
- `aliases: []` - 별칭 (배열 형식으로 통일)
- `tags: []` - 태그 (배열 형식으로 통일)
- `links` - 관련 링크
- `source` - 출처
- `source_url` - 출처 URL
- `bookends` - 북엔드 (기존 유지)
#### 선택 Properties (정본: `.claude/rules/frontmatter-standard.md` Optional Properties)
- `published` / `publishedUrl` / `publishedChannels` - 외부 발행 추적 (2026-08-26). 발행 시 `published: true` + 정본 URL + 채널 배열 (blog/threads/x/linkedin/kakao/newsletter)
- `model` / `effort` - 에이전트 작성 노트 표기 (2026-08-17). 예: `model: "claude-fable-5[1m]"` · `effort: "xhigh"`. 데일리 노트는 `timezone:`·`dailyStatus:` 추가
- `artifactStatus` / `artifactArchivePath` - 완료 JSON/PY 외부 보관 기록 (`planned` / `partial` / `archived`; 경로 값은 Hookmark `hook://file/…` URI)
- `schemaVersion` - I01 프로필 묶음에 맞춰 작성·검토한 노트만 opt-in (현재 `1.1.0`)
- `tags` 값은 숫자만으로 쓰지 않는다 (예: `2`, `22` — Properties 패널 깨짐). 본문의 `#22` 류 번호 참조는 백틱으로 감싼다

#### CMDS Process Command Fields (v2.2, 2026-04-14+)
CMDS Process 슬래시 커맨드 (`/connect`, `/merge`, `/develop`, `/share`, `/query`) 가 기록하는 프로퍼티. 복합 키는 **camelCase**다. 같은 볼트의 노트 참조 배열은 큰따옴표 wikilink(`"[[노트]]"`), 교차 볼트 참조 배열은 큰따옴표로 감싼 Markdown URI 링크를 사용한다. aliases·tags 등 일반 배열까지 wikilink로 바꾸지 않는다.

| 필드                     | 기록하는 커맨드           | 용도                                                                         |
| ---------------------- | ------------------ | -------------------------------------------------------------------------- |
| `sourceInbox: []`      | `/connect`         | Theme stub 이 어느 inbox 파일에서 캡처됐는지 배열로 기록                                    |
| `mergePurpose: ""`     | `/merge`           | 합성 목적 (7 재활용 축 중 하나 + 한 줄 맥락). 다운스트림 `/share` 의 format 자동 추천에 사용           |
| `sourceNotes: []`      | `/merge`           | 합성에 쓰인 후보 노트들의 wikilink 배열 (N→1 traceability)                              |
| `wikiVaultRelated: []` | `/merge`, `/query` | 마더십 노트 → 위키 페이지의 선택적 참조. 실재 대상의 Markdown URI 링크 배열 |
| `mainVaultRelated: []` | 위키 전용 (역방향) | 위키 페이지 → 마더십 노트의 참조. 마더십 merge 출력 필드가 아님 |
| `developSources: []`   | `/develop`         | artifact 가 참조한 method/data/specialty 노트들                                   |
| `shareSourceNotes: []` | `/share`           | 산출물이 어느 합성 노트에서 나왔는지                                                       |
| `shareFormat: ""`      | `/share`           | newsletter / slides / video / social / article / proposal 등                |
| `sharePurpose: ""`     | `/share`           | 왜 이 share 가 일어났는지 (예: "4월 LG CNS 강의용")                                     |
| `queryOrigin: ""`      | `/query`           | 원 질문 verbatim (file-back 된 답변 노트에 기록)                                      |
| `querySources: []`     | `/query`           | 답변 합성에 쓰인 노트 배열                                                            |

교차 볼트 참조 계약 (형식 정본: [[90. Settings/94. Agent Settings/claude/rules/wikilink-rules|wikilink-rules]] §6):
- 링크를 쓰기 전에 대상 볼트와 실제 파일 경로를 확인하고, 확인한 볼트 상대경로를 percent-encode한다. 이름·slug를 추측하지 않는다.
- 새 참조는 `obsidian://advanced-uri`의 `filepath=`에 `.md`를 포함한 전체 상대경로를 넣는다. 대상 Advanced URI 플러그인을 사용할 수 없거나 확인하지 못하면 `obsidian://open`의 `file=`에 `.md` 없는 상대경로를 넣는다.
- 기존 `obsidian://open` 링크는 대상 경로를 검증해 읽기 호환을 유지한다. 기존 `→ LLM Wiki: ...` 텍스트는 별도 미검증 legacy 참조이며, 키 이름만 바꾸어 유효한 링크로 간주하지 않는다.
- 위키의 정상 `mainVaultRelated`를 일괄 rename하지 않는다. 한쪽 링크를 작성하는 권한이 반대 볼트 수정까지 허용하지는 않으며, 반대편 쓰기는 해당 볼트의 승인 범위를 따른다.

사용 예시 (마더십에서 merge 된 Literature 노트):

```yaml
---
type: note
aliases: []
description: "Synthesized analysis comparing RAG and Compiled Wiki patterns for team research sharing workflows. Reference when deciding between retrieval-based vs pre-compiled knowledge architectures."
author:
  - "[[구요한]]"
date created: 2026-04-14
date modified: 2026-04-14
tags:
  - merged
  - rag
  - knowledge-management
  - literature-review
CMDS: "[[📚 210 Literature Reviews]]"
index: "[[🏷 Research Notes]]"
status: completed
mergePurpose: "강의·강연 — 주간 팀 리서치 공유 워크플로 재설계"
sourceNotes:
  - "[[RAG 한계 분석]]"
  - "[[Compiled Wiki 운영 경험]]"
  - "[[팀 지식 공유 패턴]]"
related:
  - "[[📚 601 Knowledge Management]]"
wikiVaultRelated:
  - "[LLM Wiki: RAG vs Compiled Wiki](obsidian://advanced-uri?vault=CMDS_LLM_Wiki&filepath=20.%20Wiki%2F21.%20Concepts%2FRAG%20vs%20Compiled%20Wiki.md)"
  - "[LLM Wiki: Shared State Pattern](obsidian://advanced-uri?vault=CMDS_LLM_Wiki&filepath=20.%20Wiki%2F21.%20Concepts%2FShared%20State%20Pattern.md)"
---
```

역방향 사용 예시 (위키 페이지의 frontmatter에만 기록):

```yaml
mainVaultRelated:
  - "[Mothership: 포맷은 사고를 강제한다](obsidian://advanced-uri?vault=CMDSPACE_Local_MBP&filepath=30.%20Permanent%20Notes%2F%ED%8F%AC%EB%A7%B7%EC%9D%80%20%EC%82%AC%EA%B3%A0%EB%A5%BC%20%EA%B0%95%EC%A0%9C%ED%95%9C%EB%8B%A4.md)"
```
이 예시는 참조 방향을 설명한다. 위키 페이지에 역방향 링크를 실제로 추가하는 작업은 별도 쓰기 범위다.

> **구현 위치**: 커맨드 정의는 `90. Settings/94. Agent Settings/claude/commands/` 폴더 참조. 전체 커맨드 사용법은 [[CLAUDE.md]] "CMDS Process Command Suite" 섹션 참조.

### 표준 Type 목록
#### 주요 노트 타입
- `note` - 일반 노트
- `terminology` - 용어 정의
- `meeting` - 회의록
- `people` - 인물 정보
- `curriculum` - 강의 커리큘럼
- `memo` - 메모
- `class` - 수업 관련
- `manuscript` - 원고/초안
- `daily-note` - 일일 노트
- `article` - 글/기사
- `sermon` - 설교
- `review` - 리뷰/연구평론
- `project` - 프로젝트
- `zettel` - 제텔카스텐 노트
#### 구조/조직 타입
- `CMDS` - CMDS 인덱스 페이지 (MOC 대체)
- `organization` - 조직/기관
- `portal` - 포털 페이지
- `documentation` - 문서화/가이드
- `index` - 색인
#### 콘텐츠 타입
- `books` - 도서
- `research-review` - 연구 리뷰
- `research-pipeline` - 연구 파이프라인
- `api` - API 문서
- `moc` - Map of Content
- `idea` - 아이디어
- `resource` - 리소스
- `product` - 제품/서비스
### Tags
- 태그는 자유롭게 `#태그는자유로워야지`
- Nested tags 예시:
	- `#Author/Koo`
	- `#가이드/태그작성법`
	- `#가이드/목차작성법`
## Collections
### CMDS
- [[🏛 CMDS Head Quarter]]
- [[🏛 CMDS Guide]]
### Index
`#index` `#NoteClass` `#maps`
- [[🏷 Guideline]]
- [[🏷 Daily Notes]]
- [[🏷 Research Notes]]
- [[🏷 Project Notes]]
- [[🏷 Lecture Notes]]
- [[🏷 Review Notes]]
- [[🏷 Draft Article]]
- [[🏷 Web Clips]]
- [[🏷 Waypoint]]
- [[🏷 Meeting Notes]]
- [[🏷 People]]
- [[🏷 Organization]]
- [[🏷 Prompts]]
- [[🏷 Syntax and Codes]]
- [[🏷 Recordings]]
- [[🏷 Books]]
- [[🏷 Outcomes]]
- [[🏷 References]]
- [[🏷 Bible Commentary]]
### Backlinks
- 백링크는 내 인지범위가 허락하는 선까지 [[]]
- 한 번에 다 할 필요는 없음
- Gen AI 사용하여 자동 연결 시킬 수 있음
	- Smart Composer - YAML, In-line
	- [[00. Inbox/GPT에게 용어정리 시키기|GPT에게 용어정리 시키기]]
	- Claude Code
## CMDS Levels
### 계층 구조
- 🏛 - Home, Guide (최상위)
- 📖 - 1st level CMDS (100-900 시리즈)
	- Space Collection
	- 1 digit (100-900)
- 📚 - 2nd level CMDS (N01-N99)
	- Spaces
	- 2 digit (N01-N99)
- (No Icon) - 3rd level CMDS
	- 상세 주제는 3rd level CMDS로 분류
### CMDS Level Example
```
📚 840 Lectures
├── 840.01 University Courses
│   ├── 840.01-A 차의과학대학교
│   │   ├── 840.01-A1 2024-1
│   │   │   └── [[생성형 AI 기초와 활용]]
│   │   └── 840.01-A2 2024-2
│   │       └── AI 융합 연구방법론
│   └── 840.01-B 한양대학교
```
## Filename Conventions
### 접두사(Prefix)
#### Wis' Rule
- `u.` - usecase `#example`
- `f.` - feature `#operation`
- `p.` - product `#service`
#### Input
- 📎 - Web Clips (W@)
- 🌿 - Readwise (WW@)
- 📘 - Books, Reference `#📚Book`
#### Process
- 🏷 - Index (E@)
- 📦 - Review (EE@)
- 📐 - Variables (EEEE@)
#### Output
- 🔖 - Output from YHN's Idea (R@)
- 📜 - Output from Other's Idea (RR@)
- 📈 - Code and Syntax (RRR@)
- 🎹 - Music (RRRR@)
- 🏙 - Canvas (F@)
#### References
- 📕 - Bible (EEE@)
### 접미사(Suffix)
#### Service에 따라
- `.obsidian`
- `.python`
- `.chatgpt`
- `.claude`
- `.midjourney`
#### Purpose에 따라
- `.meeting`
- `.portal`
## Folder Structure
```
00. Inbox/                      # 임시 저장 및 처리 공간
├── _Gobi_Captures/             # Gobi 캡처 인박스
├── 02. Clippings/              # 웹 클리핑 (02-1. Literature Notes)
├── 03. AI Agent/               # ⭐ AI 코드 작업 전용 (PRIMARY)
│   ├── 03-1. Claude Code (MBP)/    # Claude Code — MacBook Pro
│   ├── 03-2. Claude Code (Studio)/ # Claude Code — Mac Studio
│   ├── 03-3. OpenClaw (MBP)/       # OpenClaw — MacBook Pro
│   ├── 03-4. OpenClaw (Studio)/    # OpenClaw — Mac Studio
│   ├── 03-5. Codex (MBP)/          # Codex — MacBook Pro
│   ├── 03-6. Codex (Studio)/       # Codex — Mac Studio
│   ├── 03-7. Antigravity (MBP)/    # Antigravity (Google) — MacBook Pro
│   ├── 03-8. Antigravity (Studio)/ # Antigravity (Google) — Mac Studio
│   └── 03-9. Grok Bot (MBP)/       # Grok Bot — MacBook Pro 전용
├── 04. Excalidraw/             # 다이어그램
├── 05. Canvas/                 # Canvas 노트
├── 06. Automation/             # 자동화 (06-1. Make.com, 06-2. n8n Lecture)
├── 06. GenAI Chats/            # GenAI 대화 기록
├── 07. App Sync/               # 외부 앱 연동 (07-1. Claude, 07-2. Antigravity, 07-3. Bear Notes)
├── 08. Transcripts/            # Raw 전사본 착륙 레인 (08-1. Plaud, 08-2. STT, 08-3. Manual) — 처리 후 40. Docs/44. Transcripts 로 아카이브
└── 09. Legacy/                 # 레거시 컨텐츠

10. CMDS Process/               # CMDS 프로세스 워크플로우
├── 11. Connect/                # 배우고있는것들 #capture
├── 12. Merge/                  # 내주제와연결 #Areas #organize
├── 13. Develop/                # #distill
├── 14. Share/                  # 완성된산출물 #express
└── 15. Periodic/               # 시계열 로그 — Daily/ (YYYY-MM-DD.md) + Weekly/ (YYYY-Www.md), /daily·/weekly 에이전트 작성 (2026-08-22 Inbox에서 이관)

20. Literature Notes/           # 문헌 노트 및 리뷰
├── 21. Lit Notes (Zotero)/     # Zotero 연동 문헌
├── 22. Reviews/                # 리뷰 및 분석
├── 24. Web Articles/           # 웹 아티클
├── 28. Flashcards/             # 플래시카드
└── 29. Terminologies/          # 용어 정리

30. Permanent Notes/            # 영구 노트 (Evergreen)
├── 33. Essay/                  # 에세이
├── 34. Prompt and Syntax/      # 프롬프트 및 문법
└── 39. Guideline/              # 가이드라인

40. Docs/                       # 기술 문서 (Technical Documentation)
├── 41. Official Docs/          # 공식 문서, API 가이드, 제품 매뉴얼
├── 42. AI Generated/           # AI 생성 기술 문서
├── 43. Audio Files/            # 오디오 파일
├── 44. Transcripts/            # 트랜스크립트
├── 45. Partner Made/           # 파트너 제작 문서
├── 46. My Docs/                # 사용자 작성 기술 문서
├── 47. CMDS Docs/              # CMDS 시스템 관련 문서
├── 48. Finance/                # 재무 기록 (Monthly·Transactions)
└── 49. API Information/        # API 정보 및 레퍼런스

50. Assets/                     # 미디어 및 자산
├── 51. Brand/                  # 브랜드 자산
├── 52. Workflow/               # 워크플로우 자산
├── 53. Transcription Context/  # 전사(STT) 컨텍스트 자산
├── 54. Lecture Assets/         # 강의 재사용 자산
├── 55. Prompt/                 # 프롬프트 자산 (2026-07-18 재넘버링: 舊 51. Prompt — 51 번호 3중 충돌 해소, stale 사본 '51. Prompt and Syntax' 는 09. Legacy 격리)
├── 56. Design References/      # 디자인 참고 자료 (페이지·UI 레퍼런스)
├── 57. Visual Assets/          # 브랜드 비주얼 에셋 (커맨디·스페이시·아바타·장면·모션 — cmds-visual-gen 산출)
└── 59. Obsidian Web Clipper/   # 웹 클리퍼 템플릿

60. Collections/                # 엔티티 관리 컬렉션
├── 61. People/                 # 인물 데이터베이스
├── 62. Organization/           # 조직/기관
├── 63. Meetings/               # 회의록
├── 64. Spirituality/           # 영성 콘텐츠 (성경, 설교)
├── 65. Equipment/              # 장비 관리
├── 66. Naval Consultations/    # Naval 상담 로그
├── 67. Bases/                  # 데이터베이스 구조
├── 68. Kanban Board/           # 칸반 보드
├── 68-1. Portal/               # 포털 페이지
└── 69. Preferences/            # 개인 선호 (Alcohol, Sleep, Jazz)

70. Outputs/                    # 최종 산출물
├── 71. Published/              # 발행 콘텐츠
├── 72. Presentations/          # 발표 자료
├── 73. Courses/                # 교육 과정
├── 74. Projects/               # 프로젝트 문서
├── 75. Consulting/             # 컨설팅 산출물
├── 76. Promotions/             # 홍보물
└── 79. Portfolio/              # 포트폴리오

80. References/                 # 참고 자료 및 출처
├── 81. Attachment/             # 첨부 파일
├── 82. Web Articles/           # 웹 아티클
├── 83. References/             # 일반 참고자료
├── 84. References (Zotero)/    # Zotero 참고문헌
├── 85. References (Book)/      # 도서 참고자료
├── 86. References (Book, Yes24)/ # Yes24 도서
└── 89. Omnivore/               # Omnivore 추가

90. Settings/                   # 시스템 설정 및 관리
├── 91. Templates/              # 노트 템플릿
├── 92. Templates (archived)/   # 아카이브 템플릿
├── 93. Generated Text/         # AI 생성 텍스트
├── 94. Agent Settings/         # AI agent 원본 (.claude · .codex · .agents symlink target)
│   ├── setup-agent-links.sh    # 점폴더 링크 생성·점검 스크립트 (--check)
│   ├── local-files/            # 점폴더 안 실제 파일의 원본 (codex-config.toml · codex-hooks.json · gemini-settings.json)
│   ├── codex/                  # .codex/ 원본: commands · hooks · agents · README.md
│   ├── agents/                 # .agents/ 원본: skills (Codex · Antigravity · Gemini CLI 가 함께 읽는 스킬)
│   ├── schema/                 # 공통 필드·볼트 프로필 번들 I01 v1.1.0 (README·common-fields.json·main/wiki-profile.json·resolve-profile.rb)
│   ├── cmux/                   # cmux 세션 분배 원장
│   └── claude/
│       ├── agents/             # Claude subagent 정의
│       ├── commands/           # CMDS Process 슬래시 커맨드
│       ├── hooks/              # PostToolUse 훅 (validate-frontmatter·qmd-reindex·transcript-lane-detect)
│       ├── rules/              # 9개 공통 룰 .md
│       ├── scripts/            # 검사 스크립트 (check-system-dates.rb·lint-description.rb·vault-hygiene.rb — .claude/ symlink 대상 아님)
│       └── skills/             # Claude Code skills
├── 95. Fonts/                  # 폰트 파일
├── 96. Index/                  # 인덱스 파일
├── 97. File Class/             # 파일 분류
├── 98. Format/                 # 포맷 정의
└── 99. Others/                 # 기타 설정
```
## Properties Template Examples
### 기본 노트 템플릿
```yaml
---
type: note
aliases: []
description: "" # 1-2 문장 영어 요약 (double-quoted)
author:
  - "[[구요한]]"
date created: 2025-01-09T14:30
date modified: 2025-01-09T14:30
tags: []
CMDS: 
index: 
status: 
---
```
### 회의록 템플릿
```yaml
---
type: meeting
aliases: []
description: "" # 1-2 문장 영어 요약 (double-quoted)
author:
  - "[[구요한]]"
date created: 2025-01-09T09:00
date modified: 2025-01-09T09:00
date: 2025-01-09
attendees:
  - "[[참석자1]]"
  - "[[참석자2]]"
organization: "[[조직명]]"
CMDS: "[[📚 831 Consulting]]"
index: "[[🏷 Meeting Notes]]"
status: inProgress
tags:
  - meeting
---
```
### 연구 노트 템플릿
```yaml
---
type: research-review
aliases: []
description: "" # 1-2 문장 영어 요약 (double-quoted)
author:
  - "[[구요한]]"
date created: 2025-01-09T16:45
date modified: 2025-01-09T16:45
title: 
source: 
source_url: 
doi: 
keywords: []
CMDS: "[[📚 820 Research]]"
index: "[[🏷 Research Notes]]"
status: reading
tags:
  - research
---
```
### 도서 노트 템플릿
```yaml
---
type: books
aliases: []
description: "" # 1-2 문장 영어 요약 (double-quoted)
author:
  - "[[구요한]]"
date created: 2025-01-09T11:20
date modified: 2025-01-09T11:20
title: 
subtitle: 
isbn: 
publisher: 
publish_date: 
totalPage: 
myRate: 
status: unread
CMDS: "[[📚 240 Books]]"
index: "[[🏷 Books]]"
tags:
  - 📚Book
---
```
### 인물 노트 템플릿
```yaml
---
type: people
aliases: []
description: "" # 1-2 문장 영어 요약 (double-quoted)
author:
  - "[[구요한]]"
date created: 2025-01-09T10:15
date modified: 2025-01-09T10:15
email: 
mobile: 
organization: "[[조직명]]"
group: 
CMDS: 
index: "[[🏷 People]]"
status: 
tags:
  - people
---
```
## Property 네이밍 규칙 (Naming Convention)

CMDS 볼트에서 YAML 프로퍼티 이름을 지을 때 따르는 규칙입니다.

### camelCase (카멜케이스) — 복합 단어 프로퍼티의 기본 규칙

두 단어 이상을 조합할 때, **첫 단어는 소문자**, **이후 단어의 첫 글자만 대문자**로 쓰는 방식입니다. 낙타(camel)의 등처럼 중간이 올라가는 모양이라 카멜케이스라고 부릅니다.

```yaml
# ✅ camelCase (CMDS 표준)
myRate: 5
totalPage: 320
startReadDate: 2026-03-30
channelUrl: "https://youtube.com/@example"
updateFrequency: weekly

# ❌ 잘못된 예시
my_rate: 5        # snake_case — 사용 금지
my-rate: 5        # kebab-case — YAML에서 문제 가능
MyRate: 5         # PascalCase — 사용 금지
```

### snake_case (스네이크케이스) — 레거시 호환

단어 사이를 밑줄(`_`)로 연결하는 방식입니다. 뱀(snake)처럼 바닥에 붙어 있는 모양입니다. CMDS에서는 **기존에 이미 대량으로 사용 중인 프로퍼티**에 한해 유지합니다.

```yaml
# ⚠️ snake_case (레거시 유지 — 신규 사용 금지)
source_url: "https://example.com"   # 250+ 파일에서 사용 중
publish_date: 2026-01-15            # 138+ 파일에서 사용 중
recommended_by:                      # Book Base 생태계 호환
  - "[[이남정]]"
```

### 단일 단어 — 그대로 소문자

한 단어로 된 프로퍼티는 그냥 소문자입니다.

```yaml
type: note
platform: YouTube
language: Korean
status: completed
```

### Obsidian 기본값 — 공백 허용

Obsidian이 자동 생성하는 프로퍼티는 공백 형태를 유지합니다.

```yaml
date created: 2026-03-30
date modified: 2026-03-30
```

### 요약 표

| 패턴 | 사용 시점 | 예시 |
|------|----------|------|
| **camelCase** | 새로운 복합 단어 프로퍼티 (기본) | `myRate`, `totalPage`, `channelUrl` |
| **snake_case** | 기존 대량 사용 중인 레거시만 유지 | `source_url`, `publish_date`, `recommended_by` |
| **소문자** | 단일 단어 프로퍼티 | `type`, `platform`, `status` |
| **공백** | Obsidian 기본값 | `date created`, `date modified` |

> **원칙**: 새 프로퍼티를 만들 때는 반드시 **camelCase**를 사용하세요. `rating` 대신 `myRate`, `channel_url` 대신 `channelUrl`입니다.

---

## Note-taking Guidelines
### Citation Style
#### 책 인용
> [!TIP] _Knowledge Management for the Future_
> 책의 내용 원본^[Koo, Y. (2021). _Knowledge Management for the Future._ New York: Oxford University Press. p.25.]
#### 논문 인용
> [!ABSTRACT] Knowledge Management in Organizations
> 조직 내 지식 관리의 중요성^[Kim, S., & Lee, H. (2023). The impact of knowledge management. _Journal of Knowledge Management_, 27(4), 1012-1035.]
#### 명언
> [!QUOTE]
> "2주 뒤에 뵙겠습니다."
> — 구요한(Yohan Koo)
## Sync Settings
### Obsidian Sync (공식 클라우드)
두 대의 Mac이 **Obsidian Sync**(공식 Obsidian 클라우드 서버)로 동기화됩니다.

| 환경 | 기기 | Base Path |
|------|------|-----------|
| Primary | MacBook Pro (14-inch) | `/Users/yohankoo/Local Obsidian_MBP/CMDSPACE_Local_MBP` |
| Secondary | Mac Studio | `/Users/yohankoo/Obsidian_Local/CMDSPACE_Studio_Local_Org` |

- 모든 하위 경로와 파일이 동일하게 유지됩니다
- AI 코드 출력은 환경별 하위 폴더(`03-1` ~ `03-9`)로 구분하여 출처를 추적합니다 (Claude Code · OpenClaw · Codex · Antigravity × MBP/Studio, `03-9` 는 Grok Bot 의 MBP 전용 레인)

### Sync Config 경로
- `.obsidian` - macOS, Windows, Android
- `.obsidian_mobile` - iOS, iPadOS
## Version History
- **v2.16** (2026-12-12): Directory 트리의 94. Agent Settings 에 `codex/`·`agents/`·`local-files/`·`setup-agent-links.sh` 추가 (macro v4.18.0)
- **v2.15** (2026-12-05): 공통 스키마 묶음 1.1.0 반영 — `schemaVersion` 현재값과 Directory 트리의 묶음 버전 표기, 에이전트 레인 03-9 (macro v4.17.0)
- **v2.14** (2026-10-31): 감사 후속 정리 — 21. Web Articles·86. Omnivore 폴더 제거 반영
- **v2.13** (2026-10-30): 전수 감사 4회차 픽스 세트 (macro v4.16.0) — Optional Properties 절 추가, 예시 frontmatter 인용·배열 형식 정정, Folder Structure 실측 정합(01. Articles·23. Sermon 제거, _Gobi_Captures·48. Finance·56/57 Assets·94 schema/cmux/hooks/scripts, rules 9), Index 목록 19종, Sync Settings 14인치, token-estimate 재산정
- **v2.12** (2026-10-29): tags 노이즈 세 번째 정리 (Linter `move-tags-to-yaml` 원인) — 본문 예시 태그를 백틱 처리해 재발 방지, Last Updated 배너를 frontmatter 바로 아래로 이동, Version 표기 2.12 (macro v4.15.1)
- **v2.11** (2026-09-07): E07 — 마더십 wikiVaultRelated와 위키 mainVaultRelated의 방향·배열 값 형식 교정, 실재 대상 URI 예시 및 open/legacy 읽기 호환·반대 볼트 쓰기 경계 명시
- **v2.10** (2026-08-22): 데일리·위클리 로그 이관 반영 — 00. Inbox/01. Daily Notes 폐지, 10. CMDS Process/15. Periodic/ (Daily/·Weekly/) 신설, Folder Structure 트리·Graph View 필터 예시 경로 갱신
- **v2.9** (2026-07-13): Inbox 08. Unlisted → 08. Transcripts 재구조화 (Plaud/STT/Manual 착륙 레인), 06-3. STT 이관, 인박스 대기열 vs 44. Transcripts 아카이브 2계층 분리
- **v2.8** (2026-07-02): 전수 감사 픽스 — tags 노이즈 회귀 재제거, merge 예시 CMDS:/index: 방향 오류 수정, 템플릿 예시 5종 description·date modified 보완, 날짜 형식 통일 (초 단위 제거), CMDS 타입/프로퍼티 중복 제거, index: 시스템 파일 예외 명문화, Folder Structure 실존 폴더 6개 추가
- **v2.7** (2026-05-30): 🔗 Related System Files 섹션 추가 (DESIGN.md precedence 9 cross-link), 배너·버전 동기화
- **v2.6** (2026-05-20): Tags 노이즈 정리 (`태그는자유로워야지`·`maps`·`example`·`service`·`index` 제거), Last Updated 헤더 동기화
- **v2.5** (2026-05-03): 8-file precedence 정렬 (4→5), Antigravity 03-7/03-8 lane 추가, `90. Settings/94. Agent Settings/` → `94. Agent Settings/claude/` 폴더 이름 갱신, `90. Settings/98. Format/` 중복 제거, Sync Settings lane 표기 갱신 (`03-1~03-8`)
- **v2.4** (2026-05-03): Codex MBP/Studio AI Agent 폴더 추가, description double-quote 예시 명확화
- **v2.3** (2026-04-07): 필수 프로퍼티 7개로 확장 (description 추가, English required for LLMs)
- **v2.2** (2026-03-30): Property 네이밍 규칙 섹션 추가, `channel` 노트 타입 도입
	- camelCase/snake_case/Obsidian 기본값 규칙 명시 및 교육용 예시 추가
	- `myRate` 표준 강화 (`rating` 사용 금지)
	- `channel` 타입 전용 Properties 스키마 정의
- **v2.1** (2025-10-23): 내용 오류 및 일관성 수정
- **v2.0** (2025-09-15): Properties 표준화 및 체계 개선
	- 날짜 형식 ISO 8601 통일
	- author 필드 wikilink 형식 통일
	- status 표준값 정의
	- myRate로 평점 통일
	- totalPage로 camelCase 통일
	- tags/aliases 배열 형식 통일
	- bookends 유지
- **v1.0** (2022-05-25): 초기 버전

## 추가 참고사항
### Portal 페이지
- [[Omni-Agency.portal]]
- [[Second Brain Experts.portal]]

### Graph View 활용
- [[Obsidian Graph View를 활용하는 법.obsidain]]
#### Filters 예시
- `-tag:Waypoint`
- `-path:"15. Periodic"`
- `-path:"study" -path:"reading"`
- `-file:"00. Inbox" -tag:waypoint`
- `["type":curriculum]`

### 플러그인 참고
#### Supercharged
- People
- Organization
- Curriculum

### Migration 태그
노트 출처 표시용:
- `notion`
- `applenote`
- `bear`
- `pages`
- `hwp`
- `docx`

### Citation Callout 추가 예시
#### 웹 아티클
> [!LINK] How to Take Smart Notes
> Zettelkasten 방법론에 대한 상세 가이드^[Ahrens, S. (2022, March 15). _The Complete Guide to the Zettelkasten Method._ Retrieved from https://zettelkasten.de/posts/overview/]
> - **핵심**: 영구 노트(Permanent Notes) 작성법
> - **팁**: 하나의 노트에는 하나의 아이디어만

#### INFO/EXAMPLE Callout
> [!INFO] _Deep Work_
> 몰입의 기술에 대한 칼 뉴포트의 통찰^[Newport, C. (2016). _Deep Work: Rules for Focused Success in a Distracted World._ Grand Central Publishing. pp.14-15.]

> [!EXAMPLE] _Atomic Habits_
> "You do not rise to the level of your goals. You fall to the level of your systems."^[Clear, J. (2018). _Atomic Habits._ Avery. p.27.]

---
## 🔗 Related System Files
- 기술 규약 → [[CLAUDE.md]] (precedence 1) · [[AGENTS.md]] (2) · [[ANTIGRAVITY.md]] (3)
- 시스템 철학 → [[CMDS.md]] (4) · 네비게이션 → [[🏛 CMDS Head Quarter]] (6)
- **시각 산출물 표준** (컬러 토큰·타이포·Anti-Slop·템플릿 카탈로그) → [[DESIGN.md]] (precedence 9). 이 Guide 가 metadata·text 규약을 다룬다면 DESIGN.md 는 visual 규약을 다룬다.

---
*이 가이드는 CMDSPACE 볼트의 표준 Properties 체계를 정의합니다. 모든 새로운 노트는 이 규칙을 따라 작성되어야 합니다.*
