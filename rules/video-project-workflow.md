# Video Project Workflow (Remotion & similar)

**영상 제작 프로젝트(Remotion, ffmpeg 기반 등)는 볼트 밖(`/DEV/video-projects/`)에서 작업하고, 볼트에는 컨텍스트/추적 MD만 남긴다.**

## Why

- `node_modules` 가 프로젝트당 100~200MB, 10,000+ 파일 → Obsidian 인덱싱/그래프뷰/검색 성능 저하
- 렌더 산출물(`out/*.mp4`)도 볼트 동기화 부담
- 2026-04-14 정리 시점에 영상 프로젝트 3개로 node_modules 합계 **519MB / 30,000+ 파일** 확인

## Rule

### 사용자가 볼트 내에서 Remotion 또는 영상 제작 작업을 지시하면

1. **프로젝트 코드 위치**: `/Users/yohankoo/DEV/video-projects/<descriptive-name>/` 에 생성
	- 폴더명: 영문, 케밥 케이스, 날짜 프리픽스 없음 (예: `lg-ceo-value-video`)
	- 이곳에 `package.json`, `src/`, `public/`, `out/`, `node_modules/` 모두 위치
2. **볼트 내 추적 MD 위치**: `00. Inbox/03. AI Agent/{current agent lane}/YYYY-MM-DD-<descriptive-name>.md` (Codex MBP: `03-5. Codex (MBP)/`)
	- 기획, 나레이션 초안, 진행 로그, 결정사항, 이슈, 컨텍스트만 담는다
	- 상단에 **DEV 절대경로** 명시 필수
3. **인덱스 업데이트**: [[2026-04-14-video-projects-index|🏷 Video Projects]] (경로: `00. Inbox/03. AI Agent/03-1. Claude Code (MBP)/2026-04-14-video-projects-index.md`) 에 새 항목 추가 — bare `[[🏷 Video Projects]]` 는 alias 라 resolve 안 됨, 반드시 aliased 링크로
4. **DEV 프로젝트 루트 README**: 각 프로젝트 폴더에 `README.md` 생성, 볼트 추적 MD로 역참조

### 볼트 내 추적 MD 필수 섹션

````markdown
## 📍 Project Location
- **DEV path**: `/Users/yohankoo/DEV/video-projects/<name>/`
- **Stack**: Remotion X.Y.Z, React N
- **Render output**: `out/<file>.mp4` — status

## 🎯 Purpose
(왜 만드는지)

## 📦 Components
(소스 구조 요약)

## 📜 Narration / Audio
(나레이션 파일 절대경로)

## ✅ Progress
- [ ] 체크리스트

## 🔧 Resume work
```bash
cd /Users/yohankoo/DEV/video-projects/<name>
npm install
npm run build
```

## 📝 History
- YYYY-MM-DD: 무엇을 했는지
````

### Frontmatter 필수

```yaml
---
type: note
aliases:
  - Project Name
description: "Tracking note for the <project>. Project source lives at /Users/yohankoo/DEV/video-projects/<name>/. Reference when <situation>."
author:
  - "[[구요한]]"
date created: YYYY-MM-DD
date modified: YYYY-MM-DD
tags:
  - video
  - remotion
CMDS: "[[📚 630 Development]]"
status: inProgress | completed
---
```

## 제작 볼트 연동 (CMDS_Production, 2026-12-11)

영상·이미지 **작품의 제작 기록**(기획·대본 판·씬·샷·캐릭터와 상태·등장·레퍼런스·권리·납품)은 제작 볼트 `CMDS_Production`(`/Users/yohankoo/Local Obsidian_MBP/CMDS_Production`, 터미널 `prod`)이 맡는다. 위의 DEV 폴더·추적 MD·인덱스 규칙은 그대로 지킨다.
1. **새 작품은 제작 볼트에서 시작한다** (2026-12-11 사용자 결정). 제작 볼트 `40. Works/<Work ID> <제목>/`에 Work 노트를 만든다. 작품 ID 발급·예약과 필드는 제작 볼트 `CLAUDE.md`를 따른다. 모선에는 지금처럼 추적 MD(빌드·렌더·재개 상태)와 인덱스 행만 두고, 추적 MD 상단에 Work 노트 링크를 적는다: `[제작 볼트: <Work ID> <제목>](obsidian://advanced-uri?vault=CMDS_Production&filepath=<URL 인코딩 경로>.md)`
2. **영상·이미지 작업을 시작하기 전에** 제작 볼트에 그 작품이 있는지 본다(추적 MD·허브 상단의 「제작 볼트 이식본」 콜아웃, 제작 볼트 `40. Works/`). 있으면 Work·씬·샷·캐릭터 노트를 먼저 읽는다.
3. **이식했지만 인계 전인 작품**은 모선 노트가 작업 정본이다(2026-12-11 기준: STEPI 「삼대의 하루」 STP-W01, 아이들을 위한 설교 풀이, CIF P1, 커맨디·스페이시 스티커, 지식의 지형학). 모선 노트를 고친 뒤에는 제작 볼트 스냅샷을 갱신한다: `python3 "/Users/yohankoo/Local Obsidian_MBP/CMDS_Production/90. Settings/93. Scripts/sync-snapshot.py" "<스냅샷 이름>"`(미리보기) → `--apply` → 제작 볼트에서 커밋·`git push`(NAS). 스크립트가 알려 주는 「영향받는 구조 노트」(씬·샷 등)는 보고에 적는다.
4. 제작 볼트 git 원격은 사무실 NAS다. 대외유의 자료(STEPI)가 있어 GitHub에 push하지 않는다.
5. 모선 → 제작 볼트 frontmatter 키는 아직 없다(`productionVaultRelated` 미정). 본문 advanced-uri 링크만 쓴다.
6. **새 작품은 `cmds-production` 스킬로 연다** (2026-12-17). `prod.py new-work`가 제작 볼트 Work·ID, DEV ch 프로젝트, 이 볼트의 추적 노트와 🏷 Video Projects 행을 한 번에 만든다. 이후 판·콘티·테이크·게이트·검토 기록도 그 스킬의 명령으로 한다. 사람용 안내는 제작 볼트 `90. Settings/96. Guides/새 작품 제작 흐름.md`.
7. **기획과 제작 때 모선과 위키를 함께 본다** (2026-12-17). 제작 볼트에서 일해도 모선(브랜드, 인물·목소리, 지난 작품과 결정, 작품 소재)과 위키(연출 개념, 모델 비교, 생성물 표시 규정)를 단계마다 qmd로 찾아 쓰고, 근거로 쓴 노트는 `prod.py ref`로 Work·판·샷에 단다. 단계별 지도는 제작 볼트 `90. Settings/96. Guides/모선·위키 참고 지도.md`. 제작 볼트는 qmd에 색인하지 않는다(위키 세션 검색에 미공개 작품이 섞이지 않게).

## Existing Projects

프로젝트 목록 정본은 인덱스 노트 [[2026-04-14-video-projects-index|🏷 Video Projects]] 에서 관리한다 (이 룰 파일에 하드코딩된 표를 두지 않음 — 과거 3개 프로젝트 시점의 표가 14개 시점까지 방치됐던 drift 방지). 새 프로젝트 생성 시 인덱스 노트에 행 추가가 필수 절차.

## Anti-pattern

❌ `node_modules` 가 볼트 안에 있는 상태로 방치
❌ 볼트 내에 Remotion `src/` 와 렌더 결과(`out/*.mp4`) 를 두는 상태
❌ 볼트의 프로젝트 폴더에 `.tsx`, `package.json` 같은 소스만 있고 DEV 쪽에는 없음 (중복/분리)
❌ 추적 MD에 절대경로 누락

## Applies to

- Remotion (React 기반 비디오)
- `markdown-video` 스킬 산출물 (최종 mp4 제외하고 중간 이미지/오디오 파일도 /DEV/ 권장)
- ffmpeg/moviepy 기반 파이썬 영상 프로젝트 — 산출물이 크거나 의존성이 무거운 경우
- HeyGen, 기타 AI 비디오 도구로 생성한 중간 파일이 많은 경우

## Exception

- **단일 MP4 파일** (렌더 결과만)은 볼트의 `80. References/81. Attachment/` 또는 관련 노트 폴더에 두어도 무방
- **짧은 셸 스크립트 + 소량 텍스트**로 끝나는 경량 영상 작업은 볼트 inbox 유지 가능
