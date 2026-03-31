
---

date: 2026-03-31
status: #status/seed
tags: [#project]

---


# 깜짝편지 (Dear Surprise) — 서비스 플로우

> 깜짝편지 (Dear Surprise) · 전체 플로우 문서

---

## Phase 1 — 편지 전달 핵심 기능

### 발신자 플로우

```d2
direction: down

진입: 서비스 진입 {
  style.fill: "#F1EFE8"
  style.stroke: "#5F5E5A"
}

작성: 편지 작성 {
  style.fill: "#EEEDFE"
  style.stroke: "#534AB7"
}

채널: 수신 채널 선택 {
  style.fill: "#EEEDFE"
  style.stroke: "#534AB7"
}

시기: 전달 시기 선택 {
  style.fill: "#EEEDFE"
  style.stroke: "#534AB7"
}

발송: 발송 완료 {
  style.fill: "#E1F5EE"
  style.stroke: "#0F6E56"
}

분기: 가입자 여부 {
  shape: diamond
  style.fill: "#F1EFE8"
  style.stroke: "#5F5E5A"
}

마이페이지: "마이페이지\n수신 예정 N개 표시" {
  style.fill: "#E1F5EE"
  style.stroke: "#0F6E56"
}

종료: "발송 종료\n현황 확인 불가" {
  style.fill: "#F1EFE8"
  style.stroke: "#5F5E5A"
}

진입 -> 작성
작성 -> 채널: "텍스트 입력 · 수신자 지정"
채널 -> 시기: "이메일 · 카카오톡 · SMS"
시기 -> 발송: "1주 · 2주 · 1달 · 3달 · 6달 · 1년"
발송 -> 분기: "도착일 미공개"
분기 -> 마이페이지: 가입자
분기 -> 종료: 비가입자
```

#### 단계별 상세

**1. 서비스 진입**

|항목|내용|
|---|---|
|가입 필수 여부|비가입자도 발송 가능|
|비가입자 최소 수집 정보|미정 (이메일 or 연락처 검토)|
|가입 방식|소셜 로그인 (카카오 · 구글) · 이메일 가입|

**2. 편지 작성**

|항목|내용|
|---|---|
|입력 형태|텍스트|
|최대 글자수|미정|
|임시저장|가입자 한정 검토|

**3. 수신 채널 선택**

|채널|수신자 정보|비고|
|---|---|---|
|이메일|이메일 주소 직접 입력|별도 연동 불필요|
|카카오톡|카카오 친구 선택|발신자 카카오 연동 필요|
|SMS|휴대폰 번호 직접 입력|URL 단축 필요 (90byte 제한)|

**4. 전달 시기 선택**

|옵션|랜덤 배달 범위|
|---|---|
|1주|발송일 +1일 ~ +7일|
|2주|발송일 +1일 ~ +14일|
|1달|발송일 +1일 ~ +30일|
|3달|발송일 +1일 ~ +90일|
|6달|발송일 +1일 ~ +180일|
|1년|발송일 +1일 ~ +365일|

> 발신자·수신자 모두 정확한 도착일 확인 불가

**5. 발송 완료**

|항목|내용|
|---|---|
|발신자 표시|"편지가 떠났어요"|
|도착일 공개|미공개|
|발송 취소|불가|

---

### 수신자 플로우

```d2
direction: down

대기: "시스템 대기\n(랜덤 시점까지)" {
  style.fill: "#F1EFE8"
  style.stroke: "#5F5E5A"
  style.stroke-dash: 3
}

랜덤: 랜덤 배달 시점 결정 {
  style.fill: "#E1F5EE"
  style.stroke: "#0F6E56"
}

발송처리: 채널별 디지털 편지 발송 {
  style.fill: "#E1F5EE"
  style.stroke: "#0F6E56"
}

알림: 편지 도착 알림 수신 {
  style.fill: "#FAECE7"
  style.stroke: "#993C1D"
}

분기: 가입자 여부 {
  shape: diamond
  style.fill: "#F1EFE8"
  style.stroke: "#5F5E5A"
}

편지함: "편지함에서 열람\n(가입자)" {
  style.fill: "#FAECE7"
  style.stroke: "#993C1D"
}

링크: "링크로 열람\n(비가입자)" {
  style.fill: "#FAECE7"
  style.stroke: "#993C1D"
}

가입유도: 가입 유도 CTA {
  style.fill: "#F1EFE8"
  style.stroke: "#5F5E5A"
}

대기 -> 랜덤
랜덤 -> 발송처리: "균등 or 후반 가중 분포"
발송처리 -> 알림: "이메일 · 카카오 · SMS"
알림 -> 분기
분기 -> 편지함: 가입자
분기 -> 링크: 비가입자
링크 -> 가입유도
```

#### 단계별 상세

**1. 랜덤 배달 시점 결정**

|항목|내용|
|---|---|
|분포 방식|균등 분포 vs 후반 가중 분포 (미정)|
|발송 시간대|수신자 기준 08:00 ~ 22:00 권장 (미정)|

**2. 수신자 열람 분기**

|유형|열람 방식|편지 보관|
|---|---|---|
|가입자|편지함에서 열람|가능|
|비가입자|링크 클릭 후 열람|불가|

> 수신자에게 발신자명 · 발송일 · 채널 정보 비공개

---

## Phase 2 — 수익 모델 연동

### 발신자 플로우 (선물 연동 추가)

```d2
direction: down

작성: "편지 작성 · 채널 · 시기 선택" {
  style.fill: "#F1EFE8"
  style.stroke: "#5F5E5A"
}

선물분기: 선물 동봉 여부 {
  shape: diamond
  style.fill: "#F1EFE8"
  style.stroke: "#5F5E5A"
}

free발송: "Free 발송\n(Phase 1과 동일)" {
  style.fill: "#F1EFE8"
  style.stroke: "#5F5E5A"
}

선물유형: 선물 유형 선택 {
  style.fill: "#FAEEDA"
  style.stroke: "#854F0B"
}

티어: 티어 선택 {
  style.fill: "#FAEEDA"
  style.stroke: "#854F0B"
}

배송처리: "시스템: 배송 처리" {
  style.fill: "#E1F5EE"
  style.stroke: "#0F6E56"
}

작성 -> 선물분기
선물분기 -> free발송: 건너뜀
선물분기 -> 선물유형: 선물 선택
선물유형 -> 티어: "디지털 쿠폰 · 지역 특산물"
티어 -> 배송처리: "Standard · Premium"
free발송 -> 배송처리
```

#### 티어 구조

|티어|내용|수익 구조|
|---|---|---|
|Free|디지털 편지 발송만|무료|
|Standard|편지 + 디지털 쿠폰 or 지역 특산물|선물 금액 + 수수료|
|Premium|Standard + 실물 편지 인쇄 · 소인 · 패키지 박스|선물 금액 + 프리미엄 요금|

---

### 수신자 플로우 (설렘 3단계)

```d2
direction: down

배송알림: "배송 중 알림 수신\n설렘 1" {
  style.fill: "#FAECE7"
  style.stroke: "#993C1D"
}

박스수령: "박스 수령 · 실물 편지 확인\n설렘 2 (Premium)" {
  style.fill: "#FAECE7"
  style.stroke: "#993C1D"
}

디지털도착: "디지털 편지 도착\n설렘 3" {
  style.fill: "#FAECE7"
  style.stroke: "#993C1D"
}

가입유도: 가입 유도 CTA {
  style.fill: "#F1EFE8"
  style.stroke: "#5F5E5A"
}

배송알림 -> 박스수령: "발신자 미공개"
박스수령 -> 디지털도착: "특산물 + 소인 편지 동봉"
디지털도착 -> 가입유도
```

#### 수신자 경험 상세

|단계|내용|적용 티어|
|---|---|---|
|설렘 1|"선물이 오고 있어요" 배송 알림 · 발신자 미공개|Standard↑|
|설렘 2|박스 수령 · 소인 찍힌 실물 편지 + 특산물 확인|Premium|
|설렘 3|디지털 편지 도착 알림 · 링크 열람|전체|

---

## 미결 정책 항목

### Phase 1

- [ ] 비가입 발신자 최소 수집 정보 확정
- [ ] 편지 최대 글자수 확정
- [ ] 랜덤 배달 분포 방식 (균등 vs 후반 가중) 확정
- [ ] 배달 시간대 정책 확정
- [ ] 카카오 알림톡 vs 친구톡 방식 확정
- [ ] SMS 국제 번호 지원 여부
- [ ] 임시저장 기능 범위 확정
- [ ] 수신자 편지함 발신자명 공개 여부

### Phase 2

- [ ] 선물 연동 파트너사 확보 전략
- [ ] 지역 특산물 입점 판매자 네트워크 구축
- [ ] 실물 편지 인쇄 · 포장 · 배송 운영 방식
- [ ] Standard · Premium 가격 정책 확정
- [ ] 배송 타이밍 — 디지털 편지와 실물 배송 동기화 방식