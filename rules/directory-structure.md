# Vault Directory Structure

```
00. Inbox/                      # Temporary storage and processing
├── _Gobi_Captures/             # Gobi capture inbox
├── 02. Clippings/              # Web clippings (02-1. Literature Notes)
├── 03. AI Agent/               # Code outputs (PRIMARY)
│   ├── 03-1. Claude Code (MBP)/
│   ├── 03-2. Claude Code (Studio)/
│   ├── 03-3. OpenClaw (MBP)/
│   ├── 03-4. OpenClaw (Studio)/
│   ├── 03-5. Codex (MBP)/
│   ├── 03-6. Codex (Studio)/
│   ├── 03-7. Antigravity (MBP)/
│   ├── 03-8. Antigravity (Studio)/
│   └── 03-9. Grok Bot (MBP)/
├── 04. Excalidraw/             # Visual diagrams
├── 05. Canvas/                 # Canvas notes
├── 06. Automation/             # Automation (Make.com, n8n)
├── 06. GenAI Chats/            # GenAI conversation logs
├── 07. App Sync/               # External apps (Claude, Antigravity, Bear Notes)
├── 08. Transcripts/            # Raw transcript landing lanes (08-1. Plaud, 08-2. STT, 08-3. Manual) — processed originals archive to 40. Docs/44. Transcripts
└── 09. Legacy/                 # Legacy content

10. CMDS Process/               # Connect→Merge→Develop→Share
├── 15. Periodic/               # 시계열 로그 (에이전트 작성 — /daily·/weekly 산출, 2026-08-22 Inbox에서 이관)
│   ├── Daily/                  # YYYY-MM-DD.md 데일리 로그 (2022~)
│   └── Weekly/                 # YYYY-Www.md 위클리 회고
20. Literature Notes/           # Reading notes (외부 지식 내재화)
30. Permanent Notes/            # Evergreen content (정제된 개인 지식)
40. Docs/                       # Technical documentation (업무 문서/기록)
├── 42. AI Generated/           # 에이전트 산출 1차 축적층 (Agent Worklog — file-creation-rules.md 참조)
│   └── {Modules,Research,Troubleshooting,Specs,Reviews}/  # cmux-voice worklog가 생성·worklog-daily 잡이 보충
50. Assets/                     # Reusable resources (재사용 자원)
60. Collections/                # Entity management (People, Meetings, Spirituality, Bases, Preferences)
70. Outputs/                    # Final deliverables (최종 산출물)
80. References/                 # Reference materials (참조 자료)
90. Settings/                   # System settings and templates
├── 94. Agent Settings/         # AI agent configs (원본, Obsidian Sync 동기화)
│   ├── claude/                 # .claude/ 원본 → symlink로 연결
│   │   ├── agents/
│   │   ├── commands/
│   │   ├── hooks/
│   │   ├── rules/
│   │   ├── skills/
│   │   ├── reference/          # 필요할 때 읽는 상세 절차 (자동 로드 안 됨 · symlink 대상 아님, 2026-12-17)
│   │   └── scripts/            # check-system-dates.rb · lint-description.rb · vault-hygiene.rb (symlink 대상 아님)
│   ├── codex/                  # .codex/ 원본 (commands · hooks · agents · README.md) → symlink로 연결 (2026-12-12)
│   ├── agents/                 # .agents/ 원본 (skills) → symlink로 연결 (2026-12-12)
│   ├── local-files/            # 점폴더 안 실제 파일의 원본 (codex-config.toml · codex-hooks.json · gemini-settings.json)
│   ├── setup-agent-links.sh    # 점폴더 링크 생성·점검 스크립트
│   ├── cmux/
│   └── schema/                 # 공통 필드·볼트 프로필 번들 (frontmatter-standard 참조)
└── 96. Index/                  # 🏷 Index notes — frontmatter index: 의 대상
```

> **문서화 대상 외 루트 폴더**: `_Settings_/`, `프로젝트/`, `context/`, `copilot-custom-prompts/` (Obsidian Copilot 플러그인 자동 생성), `Smart Composer/` (Smart Composer 플러그인 생성 이미지), `_starter-kit/` 계열은 canonical CMDS 구조 밖의 시스템·legacy 폴더 — 위 트리에 넣지 않고 여기서만 명시한다.

> **설교 노트 단일 홈 (2026-08-02 확정)**: 모든 `type: sermon` 노트의 물리적 홈은 `60. Collections/64. Spirituality/` **하나**다. 과거 실험 폴더 `20. Literature Notes/23. Sermon/` 은 stale 중복 2건만 남긴 채 방치되어 있어 2026-08-02 폐기(중복 삭제 + 폴더 제거)했다 — **재생성 금지**. "설교문을 문헌으로 분석"하는 경우도 물리 폴더는 64, 분류는 frontmatter `CMDS:` 메타데이터로 한다 (CMDS categorization is metadata, not folders). 녹음 전사 원문은 `00. Inbox/08. Transcripts/` 레인 담당.

## Symbolic Link: .claude/ ↔ 94. Agent Settings/
점폴더(`.claude`·`.codex`·`.agents`)는 Obsidian Sync 대상이 아니므로, 공유할 에이전트 설정의 정본은 `90. Settings/94. Agent Settings/{claude,codex,agents}/` 에 두고 각 머신에서 상대경로 symlink 로 잇는다.
- 링크: `.claude/{agents,commands,hooks,rules,skills}` · `.codex/{commands,hooks,agents}`·`.codex/README.md` · `.agents/skills`. user-scope `~/.claude/agents` 도 같은 볼트 폴더를 가리킨다(절대경로).
- 머신 전용(링크·동기화 안 함): `settings.json`·`settings.local.json`·`sessions/`·`.codex/config.toml`·`.codex/hooks.json`·`.gemini/settings.json`(뒤 셋의 원본은 `local-files/`). `.git` 은 git 으로만 옮긴다.
- 새 Mac: 볼트 루트에서 `bash "90. Settings/94. Agent Settings/setup-agent-links.sh"` (`--check` 는 점검만, 아무것도 지우지 않는다).
- **`.claude/rules/` 아래 .md 는 import 와 상관없이 전부 자동 로드된다.** 매 세션 필요한 규칙만 두고, 상세 절차는 `claude/reference/` 에 둔다 (2026-12-17).
- 정책 근거·scope 구분·손으로 거는 법·LLM Wiki 위성 구조는 [[90. Settings/94. Agent Settings/claude/reference/agent-settings-links|agent-settings-links]].

## CMDS Categories (100-900)

| Category | Name | Purpose |
|----------|------|---------|
| 📖 100 | Themes | Interests, topics, variables, terminologies |
| 📖 200 | Literature | Concepts, frameworks, theories, reviews |
| 📖 300 | Data | Data management, surveys, databases |
| 📖 400 | Methodologies | Research methods, statistics, ML, codes |
| 📖 500 | Products | Tools (Obsidian, ChatGPT, Claude, etc.) |
| 📖 600 | Specialties | KM, Second Brain, Gen AI, productivity |
| 📖 700 | Creatives | YouTube, SNS, music, digital art |
| 📖 800 | Outputs | PhD, articles, lectures, consulting |
| 📖 900 | Divisions | 9 operational divisions |

## Hierarchy System

- 🏛 — Home/Guide (top level)
- 📖 — 1st level CMDS (100-900 series)
- 📚 — 2nd level CMDS (N01-N99)
- (No icon) — 3rd level (detailed topics)
