# 한컴 PDF 환경 의존성 — 정답지로 사용 불가

## 핵심 결론

**한컴 PDF 출력은 정답지가 아닙니다.** 동일 HWP 파일도 한컴 환경 (한컴 버전, 한컴 도구 종류, 폰트, OS, 출력 방법) 에 따라 PDF 결과가 다르며, 페이지 분할까지 환경별로 달라집니다. PR/task 검증에서 "한컴 PDF 와 일치" 만으로 머지 결정할 수 없습니다.

이 페이지는 발견 정황과 후속 조치, 컨트리뷰터를 위한 안내를 정리합니다.

---

## 발견 정황 (PR #360, 2026-04-27)

`samples/2022년 국립국어원 업무계획.hwp` 의 한컴 PDF 출력을 두 환경에서 비교했더니 페이지 수가 다릅니다.

| 환경 | 도구 | OS | 출력 방법 | PDF 페이지 수 |
|------|------|----|---------|------------|
| 컨트리뷰터 (@planet6897) | 한컴 한글 **Viewer** v1.31.7 | macOS Sequoia 15.7.4 | macOS 인쇄 다이얼로그 → PDF 저장 | **37쪽** |
| 작업지시자 (메인테이너) | 한컴 **2010** + 한컴 **2022** (편집기) | (Windows) | 한컴 자체 PDF 출력 | **35쪽** |

같은 HWP, 같은 md5, 다른 PDF.

검증 자료 (저장소 내):
- 컨트리뷰터 PDF: [samples/2022년 국립국어원 업무계획.pdf](https://github.com/edwardkim/rhwp/blob/devel/samples/2022%EB%85%84%20%EA%B5%AD%EB%A6%BD%EA%B5%AD%EC%96%B4%EC%9B%90%20%EC%97%85%EB%AC%B4%EA%B3%84%ED%9A%8D.pdf)
- 작업지시자 PDF: [saved/pr360-edward.pdf](https://github.com/edwardkim/rhwp/blob/devel/saved/pr360-edward.pdf)
- 입력 HWP (md5 일치): [saved/pr360-edward.hwp](https://github.com/edwardkim/rhwp/blob/devel/saved/pr360-edward.hwp)

---

## 잠재 원인 (가설)

| 원인 | 설명 |
|------|------|
| 한컴 도구 종류 | 한컴 편집기 (한글) vs 한글 Viewer (편집 불가, 페이지 분할 알고리즘 다를 수 있음) |
| 한컴 버전 | 한컴 2010 / 2018 / 2020 / 2022 / 2024 등 |
| 폰트 설치 상태 | 함초롬바탕 등 한컴 번들 폰트 가용성. 폰트 메트릭이 다르면 페이지 분할 변동 |
| OS / 프린터 드라이버 | Windows / macOS 의 PDF 출력 경로 |
| 출력 방법 | 한컴 자체 "PDF로 저장" / "인쇄 → PDF 프린터" / macOS 인쇄 다이얼로그 / 외부 변환 도구 |
| 한컴 설정 | 페이지 분할 옵션, 빈 줄 감추기, 자동 줄바꿈 등 |

---

## v0.7.6 회귀와의 연관 가설

**v0.7.6 사이클의 페이지 레이아웃 회귀 다수의 진짜 origin 가설**: 외부 컨트리뷰터들이 자기 환경의 PDF 를 정답지로 사용해 PR 검증 → 작업지시자 환경 (한컴 2010 + 2022 편집기) 과 다른 페이지 분할에 맞춰 머지 → 작업지시자 환경에서 회귀로 보임.

| v0.7.6 머지 (외부 PR) | v0.7.7 정정 (메인테이너) |
|---|---|
| PR #320 (Task #313 TypesetEngine default 전환) | — (모든 회귀 진앙) |
| PR #327 (Task #324 compute_cell_line_ranges) | Task #362 (atomic 처리 결함) |
| PR #341 (Task #340 typeset 정합) | Task #359 (k-water-rfp 311px drift) |
| PR #343 (Task #321~#332 통합) | Task #359 + #361 |
| PR #351 (Task #347 좌표 정합) | Task #362 의 vpos 가드 (Task #347 부작용) |

→ 작업지시자가 v0.7.7 에서 정정한 회귀가 **컨트리뷰터 환경에서는 결함으로 보이지 않았을 가능성**.

---

## 작업지시자 정답지 정책

**작업지시자 정답지**: 한컴 **2010** + 한컴 **2022** 편집기의 PDF 출력만 정답지.

**정답지 아닌 경우**:
- 한글 Viewer (편집기와 다른 코드 경로)
- 외부 변환 도구 (hwp2pdf 등)
- macOS 인쇄 다이얼로그를 통한 PDF 출력 (한컴 외부 경로)
- 다른 한컴 버전 (2018 등) — 미확인

---

## 컨트리뷰터 안내 (PR 작성 시)

### 검증 환경 명시 의무

PR 본문에 PDF 검증 환경 명시:
1. 한컴 도구 + 버전 (예: 한컴오피스 2024, 한글뷰어 1.31.7)
2. OS + 버전
3. 출력 방법 (한컴 자체 / macOS 인쇄 / 외부 변환 등)
4. 사용 폰트 (한컴 번들 / 사용자 설치 등)

### 신뢰할 수 있는 검증 기준 (우선순위)

1. **결정적 자동 검증** (필수):
   - `cargo test --lib` (회귀 0)
   - `cargo test --test svg_snapshot` (rhwp 자체 일관성)
   - `cargo clippy --lib -- -D warnings`

2. **시각 검증** (참고):
   - 한컴 출력 + rhwp SVG 비교 — 환경 명시 필수
   - 한컴 2010 / 2022 편집기 미보유 시 시각 비교 결과는 머지 보장 못함

3. **다른 렌더링 결과** (참고):
   - HTML / Canvas 등 다른 출력 경로와 일관성

### 페이지 분할 영향 PR

페이지 분할은 환경 의존성이 가장 큰 영역입니다. 이 영역의 PR 은 다음 절차 권장:

1. PR 본문에 검증 환경 명시 (필수)
2. 메인테이너 환경 (한컴 2010 / 2022 편집기) 재검증 후 머지 결정
3. 회귀 테스트 (`tests/page_number_propagation.rs` 같은 패턴) 포함 권장

---

## 메인테이너 정책 (PR 검토 시)

1. 컨트리뷰터의 "PDF 와 일치" 검증 결과는 **참고 자료**. 1차 기준 아님
2. **머지 전 작업지시자 직접 시각 검증** 을 게이트로 (특히 페이지 분할 영향 PR)
3. PR 댓글에서 명시: "PDF 검증은 결정적이지 않으니 시각 + cargo test 회귀 0 으로 판정"
4. 일반화 알고리즘 흡수 시 (PR #374 사례) 회귀 위험 강함 — 명시 가드 우선

---

## 이슈 #253 (한컴 PDF 기준 Visual Diff 파이프라인)

이슈 [#253](https://github.com/edwardkim/rhwp/issues/253) 의 핵심 가정 — **"한컴 PDF = 단일 권위 기준"** 이 본 정황으로 **부분 무효**. 파이프라인 구축 보류.

재개 조건:
1. 환경별 PDF 차이 정량 측정 완료
2. 차이 패턴 분석 (어느 환경이 권위 기준으로 적합한지)
3. 단일 권위 기준 결정 또는 다른 검증 전략

---

## 관련 문서 / 자료

### 트러블슈팅 / 검토 문서
- [트러블슈팅: 한컴 PDF 환경 의존성](https://github.com/edwardkim/rhwp/blob/devel/mydocs/troubleshootings/hancom_pdf_environment_dependency.md)
- [이슈 #253 영향 분석](https://github.com/edwardkim/rhwp/blob/devel/mydocs/feedback/issue_253_environment_dependency_review.md)
- [CONTRIBUTING.md 의 PDF 검증 안내](https://github.com/edwardkim/rhwp/blob/devel/CONTRIBUTING.md)

### 관련 PR / 이슈
- PR [#360](https://github.com/edwardkim/rhwp/pull/360) — 정황 발견
- 이슈 [#253](https://github.com/edwardkim/rhwp/issues/253) — Visual Diff 파이프라인 보류
- v0.7.7 정정 task: [#359](https://github.com/edwardkim/rhwp/issues/359), [#361](https://github.com/edwardkim/rhwp/issues/361), [#362](https://github.com/edwardkim/rhwp/issues/362)

### v0.7.7 릴리즈
[https://github.com/edwardkim/rhwp/releases/tag/v0.7.7](https://github.com/edwardkim/rhwp/releases/tag/v0.7.7) — TypesetEngine 회귀 정정 사이클 (메인테이너 환경 기준)
