
---

date: 2026-03-31
status: #status/seed
tags: [#project, #prd]

---

# Obsidian Typed Links PRD

한 줄 정의
이 플러그인은 Obsidian 사용자를 위해 노트 간 관계에 이름을 붙이고 기본 Graph View에서 연결명을 시각화하는 문제를 해결한다.

## 배경 및 목적
Obsidian의 기본 링크는 '있다/없다'만 표현한다. 기존 플러그인(Breadcrumbs, Graph Link Types 등)은 typed link 정의와 Graph View 시각화를 동시에 충족하지 못하거나 유지보수가 단절되어 있다. 기본 Graph View를 확장하면서 frontmatter와 인라인 문법을 모두 지원하는 플러그인이 필요하다.

## 목표
* 정성적 목표: 노트 작성 흐름을 끊지 않고 관계 타입을 정의하고, 기본 Graph View에서 연결명을 바로 확인할 수 있는 경험
* 정량적 목표 (OKR): frontmatter + 인라인 두 가지 방식으로 typed link 작성 가능, 기본 Graph View 엣지 위에 연결명 레이블 렌더링

## 사용자
* 주요 타겟: 제품 아이디어, 기술 지식, 철학적 사유를 하나의 Obsidian vault에서 관리하는 개인 개발자
* 페르소나: [[Obsidian-PKM-설계]] ← Thinking 파일 링크

## 범위

### In Scope
* frontmatter 기반 typed link 정의
* 본문 인라인 문법 typed link 정의
* 기본 Graph View 엣지 위 연결명 레이블 렌더링
* 연결 타입별 색상 커스터마이징

### Out of Scope
* backlink 패널 통합 (코어 API 미공개)
* 링크 자동완성 시 타입 제안
* 별도 Graph 뷰 제공

## 핵심 기능 요약
```asciidoc-table
[cols="3,5,2", options="header"]
|===
| 기능 | 설명 | 우선순위

| frontmatter typed link
| `inspires:: [[파일명]]` 형식으로 frontmatter에 선언
| P0

| 인라인 typed link
| 본문에서 `inspires::[[파일명]]` 형식으로 작성
| P0

| Graph View 연결명 표시
| 기본 Graph View 엣지 위에 타입 레이블 렌더링
| P0

| 타입별 색상 설정
| 연결 타입별 엣지 색상 커스터마이징
| P1

| 타입 목록 관리
| 플러그인 설정에서 사용할 타입 정의 및 관리
| P1
|===
```


## 제약 조건
* 기술적 제약: Obsidian Graph View 렌더링 레이어 API 범위 내에서만 확장 가능, backlink 패널 접근 불가
* 일정: 미정
* 리소스: 1인 개발

## 미결 사항
* Graph View API가 엣지 레이블 렌더링을 허용하는지 검증 필요
* 인라인 문법이 기존 Dataview 문법과 충돌 여부 확인 필요
* 타입 정의를 vault 전역으로 관리할지 노트별로 자유롭게 할지 결정 필요

## 의사결정 로그

```asciidoc-table
[cols="2,3,5", options="header"]
|===
| 날짜 | 결정 | 이유

| 2026-03-31
| 별도 Graph 뷰 제외
| 기본 Graph View 확장으로 범위 제한, 사용자 학습 비용 최소화

| 2026-03-31
| 두 가지 작성 방식 지원
| frontmatter는 구조적, 인라인은 흐름을 끊지 않는 장점
|===
```


#