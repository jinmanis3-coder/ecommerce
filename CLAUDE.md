# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 볼트 개요

이 Obsidian 볼트는 **Zettelkasten + PARA** 하이브리드 지식 관리 시스템이다.

- **PARA** (Projects, Areas, Resources, Archive) — 실행과 관리를 위한 구조
- **Zettelkasten** (Inbox → Literature → Permanent) — 지식 축적을 위한 구조
- 두 시스템은 분리되어 있으며, PARA에서 Zettelkasten을 `[[링크]]`로 참조할 수 있다.

## 운영 철학

### 핵심 원칙

1. **ZK(지식 발전소) ↔ PARA(작업대) 명확 분리**
   - `Zettelkasten/`: 시간 독립적 영구 지식
   - `Projects/`, `Areas/`: 시간 제약적 실행 작업

2. **참조 우선 원칙**
   - 결과물 제작 시 **복사 금지**
   - 항상 `[[링크]]` / `![[임베드]]` / `[[블록참조#^id]]`로 참조
   - 원본은 단일 진실 공급원(Single Source of Truth)

3. **One Idea per Permanent Note**
   - 퍼머넌트 노트는 하나의 주장/개념만 담음
   - 제목은 명사구 또는 문장형
   - 원자적 지식 단위 유지

4. **연결 강제**
   - 새 퍼머넌트 노트는 **최소 2개 이상** 기존 노트와 연결
   - 원천(Literature)과 해석(Permanent) 분리
   - 고아 노트(orphan notes) 방지

5. **유기적 진화**
   - 단순하게 시작하고 점진적 확장
   - 최소 플러그인으로 시작
   - 사용 빈도 높은 도구만 유지

## 저장소 구조

```
├── 0. Docs/               # Claude Code 참고 문서
├── Projects/              # PARA: 기한 있는 프로젝트
├── Areas/                 # PARA: 지속적 관리 영역
├── Resources/             # PARA: 참고 자료 및 관심사
├── Archive/               # PARA: 완료/중단된 항목
├── Zettelkasten/          # ZK: 지식 관리 시스템
│   ├── 00. Inbox/         # 빠른 메모, 임시 노트
│   ├── 10. Literature/    # 문헌 노트 (원천 자료)
│   └── 20. Permanent/     # 영구 노트 (정제된 지식)
├── Templates/             # 템플릿 파일
├── Attachments/           # 이미지, PDF 등 첨부 파일
└── CLAUDE.md              # Claude Code 운영 가이드
```

### 폴더별 역할

각 폴더의 `claude.md`에 해당 폴더의 상세 규칙이 정의되어 있다. 작업 전 반드시 참고할 것.

#### PARA 시스템 (시간 기반 실행)
- **Projects/**: 명확한 목표와 마감일이 있는 프로젝트
- **Areas/**: 지속적으로 관리해야 하는 책임 영역
- **Resources/**: 관심 주제별 참고 자료
- **Archive/**: 완료되거나 더 이상 활성화되지 않은 항목

#### Zettelkasten 시스템 (지식 발전)
- **00. Inbox**: 아이디어 수집함, 빠른 캡처 (주 1회 정리)
- **10. Literature**: 책/글/영상에서 얻은 원천 노트 (저자의 생각)
- **20. Permanent**: 나만의 해석과 통찰 (내 언어로 재구성)

#### 지원 폴더
- **0. Docs/**: Claude Code로 Obsidian 사용 시 필요한 참고 문서
- **Templates/**: 일관성 있는 노트 작성을 위한 템플릿
- **Attachments/**: 이미지, PDF 등 바이너리 파일

## 설치된 플러그인

### 활성화된 코어 플러그인
- File explorer, Search, Graph view, Backlinks, Daily notes, Templates, Canvas, Outline

### 커뮤니티 플러그인
- **Templater** (v2.16.0): 고급 템플릿 시스템 (`<% tp.date.now() %>` 등)
- **Dataview**: 노트를 데이터베이스처럼 쿼리
- **Terminal**: Obsidian 내부 터미널 (cmd.exe)

## 공통 속성 스키마

### 필수 속성

```yaml
---
type: project | area | resource | literature | permanent | daily
status: active | archived | completed | in-progress | todo
created: 2025-10-13
updated: 2025-10-13
tags: []
---
```

### 선택적 속성

```yaml
---
project: "[[프로젝트명]]"    # 연결된 프로젝트
area: "[[영역명]]"           # 연결된 영역
due: 2025-12-31             # 마감일
source: "[[출처]]"          # 원천 자료 (Literature)
author: "저자명"            # 원저자
related: ["[[노트1]]", "[[노트2]]"]  # 관련 노트
---
```

## Obsidian 링크 문법

```markdown
[[노트 이름]]                  # 내부 링크
[[노트 이름|표시 텍스트]]      # 별칭이 있는 링크
[[노트 이름#제목]]             # 특정 제목으로 링크
![[이미지.png]]                # 이미지 임베드
```

## 워크플로우

### PARA 수명 주기
```
Projects (진행) → Archive (완료)
Areas (활성) → Archive (중단)
Resources (3개월 미사용) → Archive 고려
```

### Zettelkasten 흐름
```
읽기 → 00. Inbox (빠른 메모)
     → 10. Literature (원천 정리)
     → 20. Permanent (내 생각으로 재구성)
```

## 유지보수 주기

- **주 1회**: Inbox 비우기
- **월 1회**: 고아 노트(orphan notes) 확인 및 정리
- **분기 1회**: Archive로 이동할 프로젝트 검토, 시스템 회고

## 주의사항

- 마크다운 파일만 생성/수정한다.
- 이진 파일(이미지 등)은 `Attachments/`에 보관한다.
- 노트 생성 시 적절한 폴더에 배치한다. 확신이 없으면 `Zettelkasten/00. Inbox/`에 넣는다.
- 완료된 프로젝트나 비활성 항목은 삭제 대신 `Archive/`로 이동한다.
- `.obsidian/` 폴더는 직접 수정하지 않는다.
