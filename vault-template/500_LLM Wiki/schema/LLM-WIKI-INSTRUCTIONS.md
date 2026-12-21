---
title: "LLM Wiki Instructions"
created: 2026-12-21
tags:
  - llm-wiki
  - schema
  - knowledge-management
---

# LLM Wiki Instructions

> 목적: 이 폴더는 LLM이 읽고, 정리하고, 갱신하는 Obsidian 기반 위키다.
> 모든 작업은 이 문서를 먼저 읽고 수행한다.
> 아이디어 출처: Andrej Karpathy, LLM Wiki — https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

## 1. 기본 원칙

- 원문은 `raw/`에 보존한다. `raw/`는 수정·삭제·이동하지 않는다.
- 정리된 지식은 `pages/`에 위키 페이지로 만든다.
- 모든 페이지는 한국어로 작성한다.
- 원문 제목, URL, 작성자, 저장일은 가능한 한 YAML frontmatter에 보존한다.
- 새 자료를 ingest할 때마다 `index.md`와 `log.md`를 갱신한다.
- 확실하지 않은 내용은 단정하지 않고 `불확실`, `추정`, `확인 필요`로 표시한다.
- 원문과 해석을 섞지 않는다. 사실, 요약, 해석을 구분한다.

## 2. 폴더 구조

```text
500_LLM Wiki/
 AGENTS.md
 CLAUDE.md
 _폴더안내.md
 schema/
  LLM-WIKI-INSTRUCTIONS.md
 raw/
  articles/
  assets/
  documents/
  meetings/
  youtube/
 pages/
 index.md
 log.md
```

## 3. Ingest 절차

새 파일이 `raw/`에 들어오면 다음 순서로 처리한다.

1. 원문 읽기
2. 핵심 요약 작성
3. 주요 개념 추출
4. 기존 `pages/`와 `index.md`에서 중복 여부 확인
5. 새 페이지 생성 또는 기존 페이지 업데이트
6. 관련 페이지에 wikilink 추가
7. `index.md` 맨 위에 새 항목 추가
8. `log.md` 맨 끝에 작업 기록 추가

## 4. Query 절차

1. `index.md`에서 질문과 관련된 페이지를 찾는다.
2. `pages/`를 검색해 관련 페이지를 더 찾는다.
3. 페이지와 필요하면 `raw/` 원문을 읽는다.
4. 출처를 밝혀 위키 기반으로 답한다. 위키에 없는 내용은 없다고 말한다.
5. 재사용 가치가 큰 답변은 사용자가 요청할 때만 새 페이지로 저장한다.

## 5. Lint 절차

다음을 찾아 **보고만** 한다. 고치는 것은 사용자가 요청했을 때만 한다.

- 깨진 링크 (`[[없는 페이지]]`)
- 고아 페이지 (아무 페이지에서도 링크하지 않는 페이지)
- 중복 페이지
- 페이지 간 서로 다른 내용(모순)
- 잘못되었거나 빠진 YAML frontmatter
- `index.md`에 없는 페이지
- `raw/`에 있지만 아직 정리하지 않은 자료

## 6. 페이지 생성 기준

새 페이지를 만든다:

- 독립적인 개념, 프레임워크, 방법론, 인물, 도구일 때
- 앞으로 반복 참조될 가능성이 높을 때
- 기존 페이지에 넣으면 너무 길어질 때

기존 페이지를 업데이트한다:

- 같은 개념의 보충 자료일 때
- 기존 주장에 사례, 반론, 출처를 추가하는 정도일 때

기존 내용과 새 내용이 충돌하면 기존 내용을 지우지 않고, 날짜·출처와 함께 나란히 적은 뒤 `확인 필요`로 표시한다.

## 7. 페이지 형식

```md
---
title: 페이지 제목
created: YYYY-MM-DD
updated: YYYY-MM-DD
source:
  - title: 원문 제목
    url: 원문 URL
    captured: YYYY-MM-DD
tags:
  - llm-wiki
  - topic
aliases:
  - 별칭
status: draft
---

# 페이지 제목

## 요약

- 핵심 3~5줄.

## 핵심 개념

- 개념 1
- 개념 2

## 상세

본문 정리.

## 관련 문서

- [[관련 페이지]]

## 출처

- 원문 제목: URL
```

- 본문 순서는 **요약 → 핵심 개념 → 상세 → 관련 문서 → 출처**를 따른다.
- `status`는 `draft`로 시작하고, 사용자가 확인하면 `reviewed` 등으로 바꾼다.

## 8. 문체 규칙

- 한국어 우선.
- 짧은 문단 사용.
- 불릿 적극 사용.
- 과장 금지.
- 원문에 없는 내용을 사실처럼 쓰지 않기.
- 필요한 경우 `내 해석`, `실무 적용`, `주의점` 섹션으로 분리.

## 9. 링크 규칙

- 중요한 개념은 `[[wikilink]]`로 연결한다.
- 페이지 제목은 명확하고 짧게 작성한다.
- 같은 개념의 중복 페이지를 만들지 않는다.
- 중복 가능성이 있으면 먼저 `pages/`와 `index.md`를 확인한다.

## 10. Index 관리

`index.md`에는 다음을 유지한다.

- 전체 주제 목록
- 주요 페이지 링크
- 최근 업데이트 (새 항목은 `# LLM Wiki Index` 바로 아래, **맨 위**에 추가)
- 아직 정리 안 된 raw 자료
- 갱신할 때 frontmatter의 `updated` 날짜도 바꾼다.

## 11. Log 관리

`log.md`에는 ingest 또는 수정 때마다 **맨 끝**에 기록을 추가한다. 갱신할 때 frontmatter의 `updated` 날짜도 바꾼다.

```md
## YYYY-MM-DD - ingest | 자료 제목

- 처리: raw/폴더/파일명.md
- 생성: [[pages/새 페이지]]
- 업데이트: [[pages/기존 페이지]]
- 메모: 핵심 변경 사항
```
