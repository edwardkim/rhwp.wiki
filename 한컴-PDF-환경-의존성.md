# 한컴 PDF 환경 의존성 — 정답지로 사용 불가

## 핵심 결론

**한컴 PDF 출력은 정답지가 아닙니다.** 동일 HWP 파일도 한컴 도구 종류 (편집기 / Viewer) 와 출력 경로 (한컴 자체 PDF 출력 / OS 인쇄 시스템) 에 따라 페이지 분할이 다릅니다. PR/task 검증에서 "한컴 PDF 와 일치" 만으로 머지 결정할 수 없습니다.

이 페이지는 발견 정황과 후속 조치, 컨트리뷰터를 위한 안내를 정리합니다.

---

## 발견 정황 (PR #360, 2026-04-27)

`samples/2022년 국립국어원 업무계획.hwp` 의 한컴 PDF 출력을 세 환경에서 비교.

| 환경 | 도구 | OS | 출력 방법 | PDF 페이지 수 |
|------|------|----|---------|------------|
| 작업지시자 (메인테이너) | 한컴 **2010** + 한컴 **2022** (편집기) | Windows 11 | 한컴 자체 PDF 출력 | **35쪽** |
| 컨트리뷰터 (@planet6897) | 한컴 **2022** (편집기) | Windows 11 | 한컴 자체 "PDF로 저장하기" | **35쪽** |
| 컨트리뷰터 (@planet6897) | 한컴 한글 **Viewer** v1.31.7 | macOS Sequoia 15.7.4 | macOS 인쇄 다이얼로그 → PDF 저장 | **37쪽** |

같은 HWP, 같은 md5, 그러나 출력 경로별로 다른 PDF.

### 핵심 발견

- **한컴 편집기 (Windows) 는 일관**: 한컴 2010 + 한컴 2022 모두 35쪽 (작업지시자 + 컨트리뷰터 윈도우 환경 일치)
- **한글 Viewer (macOS) + macOS 인쇄 다이얼로그**: 다른 페이지 분할 (37쪽)
- → **차이의 origin 은 한컴 편집기 자체가 아니라 한글 Viewer / macOS 인쇄 출력 경로**

검증 자료 (저장소 내):
- 컨트리뷰터 macOS Viewer 출력 (37쪽): [samples/2022년 국립국어원 업무계획.pdf](https://github.com/edwardkim/rhwp/blob/devel/samples/2022%EB%85%84%20%EA%B5%AD%EB%A6%BD%EA%B5%AD%EC%96%B4%EC%9B%90%20%EC%97%85%EB%AC%B4%EA%B3%84%ED%9A%8D.pdf)
- 컨트리뷰터 Windows 한컴2022 출력 (35쪽): [saved/pr360-planet-win-hancom2022.pdf](https://github.com/edwardkim/rhwp/blob/devel/saved/pr360-planet-win-hancom2022.pdf)
- 작업지시자 Windows 한컴 출력 (35쪽): [saved/pr360-edward.pdf](https://github.com/edwardkim/rhwp/blob/devel/saved/pr360-edward.pdf)
- 입력 HWP (md5 일치): [saved/pr360-edward.hwp](https://github.com/edwardkim/rhwp/blob/devel/saved/pr360-edward.hwp)

---

## 발견 정황 II (PR #434 / 이슈 #430, 2026-04-29)

`samples/exam_kor.hwp` 1쪽 상단 헤더 이미지 (bin_id=27, 원본 JPEG 2320×354 에 "국어 영역(A 형)" 텍스트가 박혀 있음 — 2014년 A형/B형 수능 시절 잔재) 의 한컴 자동 크롭 처리를 세 한컴 환경에서 비교.

| 환경 | PDF 파일 | 크기 |
|------|---------|------|
| **한컴 2010** (Windows 편집기) | [samples/2010-exam_kor.pdf](https://github.com/edwardkim/rhwp/blob/devel/samples/2010-exam_kor.pdf) | 4,570,411 bytes |
| **한컴 2020** (Windows 편집기) | [samples/2020-exam_kor.pdf](https://github.com/edwardkim/rhwp/blob/devel/samples/2020-exam_kor.pdf) | 4,568,107 bytes |
| **한컴독스** (웹) | [samples/hancomdocs-exam_kor.pdf](https://github.com/edwardkim/rhwp/blob/devel/samples/hancomdocs-exam_kor.pdf) | 6,052,950 bytes |

같은 HWP, 그러나 **한컴 2010 ↔ 한컴 2020 ↔ 한컴독스 가 모두 다르게 조판**.

### 핵심 발견

1. **한컴 편집기 환경 사이에도 차이 존재**: 발견 정황 I (PR #360) 에서는 "한컴 2010 + 한컴 2022 편집기 = 일관 (35쪽)" 으로 정리됐으나, 본 정황에서는 한컴 2010 ↔ 한컴 2020 ↔ 한컴독스 모두 다른 조판 결과 — **단일 한컴 정답지 가정의 한계 재확인**
2. **rhwp 의 현재 출력이 시험지 조판자 의도에 더 부합 가능성**: 원본 JPEG 에 박힌 "(A 형)" 텍스트는 시험지 조판자가 의도적으로 포함한 정황 — 한컴이 표시 박스 비율에 맞춰 자동 크롭 (좌측 58.8% 만 표시 → "국어 영역" 만 보임) 하는 것이 정답이라는 단정의 근거 약함
3. **이미지 처리 영역까지 환경 의존성 확장**: 발견 정황 I 은 페이지 분할 (텍스트 흐름) 차이였으나, 본 정황은 **이미지 자동 크롭** 까지 환경별로 다름

### 작업지시자 코멘트 (2026-04-29)

> "이 예제 파일을 한컴의 2010 버전과 2020 버전 윈도우 프로그램에서 조차 다르게 조판한다는 사실. 심지어 우리가 조판하는 것이 오히려 더 이 시험지를 조판한 사람의 의도에 맞다는 생각이 들 정도입니다."

### 후속 조치

- 한컴 2010 / 2020 / 한컴독스 3종 PDF 를 `samples/` 에 commit (2026-04-29) — 모든 컨트리뷰터와 fork 한 사람들이 환경별 차이를 시각적으로 비교할 수 있게 정답지 자료 공유
- 본 위키 페이지에 발견 정황 II 추가
- README 에 위키 링크 포함 (작업지시자 지시)

---

## 발견 정황 III (이슈 #345, 2026-04-30)

`samples/exam_eng.hwp` 의 페이지 분할 결과를 한컴 2010 + 한컴 2020 두 버전에서 비교.

| 환경 | PDF 파일 | 페이지 수 |
|------|---------|----------|
| **한컴 2010** (Windows 편집기) | [samples/exam_eng-2010.pdf](https://github.com/edwardkim/rhwp/blob/devel/samples/exam_eng-2010.pdf) | **14 쪽** |
| **한컴 2020** (Windows 편집기) | [samples/exam_eng-2020.pdf](https://github.com/edwardkim/rhwp/blob/devel/samples/exam_eng-2020.pdf) | **8 쪽** |
| **rhwp v0.7.8** | (현재 출력) | **8 쪽** |

같은 HWP 파일에서 **한컴 2010 (14쪽) ↔ 한컴 2020 (8쪽) 가 6 페이지 차이**.

### 핵심 발견

1. **한컴 2010 자체가 일부 케이스에서 부정확**: 작업지시자 직접 검증 결과 — *"이 샘플에서 2010 버전은 부정확하게 에디터에서 조차 보여집니다"*. 즉 한컴 2010 의 14쪽이 정답지가 아니라 **한컴 2020 의 8쪽이 정답** 케이스.
2. **단일 버전 의존 위험 재확인**: 발견 정황 I (PR #360) 에서는 한컴 2010 + 한컴 2022 = 일관 (35쪽), 발견 정황 II (PR #434) 에서는 한컴 2010 ↔ 한컴 2020 ↔ 한컴독스 모두 다름. **본 정황은 한컴 2010 자체가 부정확** 한 케이스 — 단일 버전을 권위 기준으로 잡으면 위험.
3. **"회귀" 가 사실 정정 효과인 경우**: 본 이슈는 PR #343 (Task #321~#332) 후 rhwp 가 9쪽 → 8쪽으로 변화한 것을 "회귀" 로 등록했으나, 한컴 2020 (8쪽) 정답지와 비교하면 **정정 효과** 였음. 메인테이너의 자체 검증 시점에 한컴 2020 정답지를 점검하지 않은 정황.

### 작업지시자 코멘트 (2026-04-30)

> "이 샘플은 한컴 2020 부터 정상 렌더링이 가능한 것으로 판단합니다."

### 후속 조치

- 한컴 2010 / 2020 두 버전 PDF 를 `samples/` 에 commit (2026-04-30) — 컨트리뷰터들이 환경별 차이 비교 가능
- 이슈 [#345](https://github.com/edwardkim/rhwp/issues/345) close (회귀 아닌 정정 효과 확정)
- 메모리 `reference_authoritative_hancom.md` 갱신 — **샘플별로 한컴 2010 vs 2020 vs 2022 정답지 비교 후 정합 한쪽 채택** 룰 보강

### 회귀 의심 시 권장 절차

1. 한컴 2010 + 한컴 2020 (또는 한컴 2022) 두 버전 PDF 확보
2. **두 버전이 일치** 하면 정답지로 사용 가능
3. **두 버전이 다르면**:
   - 어느 버전이 정확한지 작업지시자 또는 한컴 사용자 직접 검증
   - rhwp 결과가 한 쪽과 정합하면 **정답지 일치** 판정 가능
   - 모두 다르면 복잡 케이스 — 케이스별 정밀 분석

---

## 발견 정황 IV (PR #478 Stage 1, 2026-04-30)

`samples/21_언어_기출_편집가능본.hwp` 의 한컴 2010 + 한컴 2020 두 버전 PDF 출력 비교.

| 환경 | PDF 파일 | 정합 |
|------|---------|------|
| **한컴 2010** (Windows 편집기) | [samples/21_언어_기출_편집가능본-2010.pdf](https://github.com/edwardkim/rhwp/blob/devel/samples/21_%EC%96%B8%EC%96%B4_%EA%B8%B0%EC%B6%9C_%ED%8E%B8%EC%A7%91%EA%B0%80%EB%8A%A5%EB%B3%B8-2010.pdf) | rhwp 와 **불일치** |
| **한컴 2020** (Windows 편집기) | [samples/21_언어_기출_편집가능본-2020.pdf](https://github.com/edwardkim/rhwp/blob/devel/samples/21_%EC%96%B8%EC%96%B4_%EA%B8%B0%EC%B6%9C_%ED%8E%B8%EC%A7%91%EA%B0%80%EB%8A%A5%EB%B3%B8-2020.pdf) | rhwp 와 **동일** |

본 샘플은 PR #478 Task #479 (paragraph trailing line_spacing 정합) 의 핵심 검증 자료. 작성자 보고: *"21_언어_기출 p12 23번 박스 y: 1166.0 → 1040.2 (-125.8)"* — Task #479 의 typeset 본질 정정으로 한컴 2020 정답지와 정합.

### 핵심 발견

1. **한컴 2020 = rhwp = 정답지 패턴 재확인**: 발견 정황 III (exam_eng) 와 동일 — 한컴 2020 이 정답, 2010 이 불일치. 본 정황으로 **세 번째 사례** 누적.
2. **단일 한컴 버전 정답지 의존 위험 누적**: 정황 II (exam_kor) 에서는 한컴 2010 ↔ 2020 ↔ 한컴독스 모두 달랐으나, 정황 III + IV 에서는 한컴 2020 이 정답. **샘플별로 한컴 2010 vs 2020 vs 한컴독스 비교 후 정합 한쪽 채택** 룰 재확인.
3. **rhwp 의 typeset 본질 정정 영역**: PR #478 의 Task #479 는 paragraph 누적에서 trailing line_spacing 제외 (HWP vpos 정합) — 한컴 2020 의 vpos 알고리즘과 정합. Task #479 의 본 정정이 **한컴 2010 의 부정확한 vpos 처리** 와 어떻게 분기되는지 후속 조사 영역.

### 작업지시자 코멘트 (2026-04-30)

> "타겟 샘플의 한컴 2010, 2020 PDF 내보내기 (역시 이번것도 2020이 rhwp 와 동일 페이지, 2010은 틀림)"

### 후속 조치

- 한컴 2010 / 2020 두 버전 PDF 를 `samples/` 에 commit (2026-04-30) — 본 PR #478 Stage 1 검증 자료로 활용
- 본 위키 페이지에 발견 정황 IV 추가
- PR #478 Stage 1 (★ Task 4건: #479 #488 #489 #490) cherry-pick 검증 게이트 통과 (1102 passed)

---

## 차이의 origin (확인된 가설)

**한컴 편집기 (Windows) ↔ 한글 Viewer (macOS) + macOS 인쇄 다이얼로그** 의 출력 경로 차이.

| 변수 | 영향 |
|------|------|
| 한컴 도구 종류 | **편집기 vs Viewer**: Viewer 는 편집 기능 없는 보기 전용. 페이지 분할 알고리즘이 편집기와 다를 수 있음 |
| 출력 시스템 | **한컴 자체 PDF 출력 vs OS 인쇄 시스템**: macOS 인쇄 다이얼로그는 OS 가 페이지 분할에 개입할 가능성 |
| OS 폰트 매칭 | **Windows ↔ macOS 폰트 가용성 / 메트릭** 차이로 줄 높이 변동 → 페이지 분할 변동 |

다른 잠재 원인 (미입증, 추후 검증 필요):
- 한컴 버전 (2010 / 2018 / 2022 / 2024 등) 간 차이
- 폰트 설치 상태 (함초롬바탕 등 한컴 번들 폰트)
- 한컴 설정 (페이지 분할 옵션, 빈 줄 감추기 등)

---

## v0.7.6 회귀와의 연관 가설

**v0.7.6 사이클의 페이지 레이아웃 회귀 다수의 진짜 origin 가설 (정정)**: 외부 컨트리뷰터가 **macOS 한글 Viewer + macOS 인쇄 다이얼로그** 출력의 PDF 를 정답지로 사용해 PR 검증 → 한컴 편집기 (Windows) 페이지 분할과 다른 기준에 맞춰 머지 → 한컴 편집기 환경에서 회귀로 보임.

| v0.7.6 머지 (외부 PR) | v0.7.7 정정 (메인테이너) |
|---|---|
| PR #320 (Task #313 TypesetEngine default 전환) | — (모든 회귀 진앙) |
| PR #327 (Task #324 compute_cell_line_ranges) | Task #362 (atomic 처리 결함) |
| PR #341 (Task #340 typeset 정합) | Task #359 (k-water-rfp 311px drift) |
| PR #343 (Task #321~#332 통합) | Task #359 + #361 |
| PR #351 (Task #347 좌표 정합) | Task #362 의 vpos 가드 (Task #347 부작용) |

→ 작업지시자가 v0.7.7 에서 정정한 회귀가 **컨트리뷰터의 macOS Viewer 환경에서는 결함으로 보이지 않았을 가능성** — 그 환경의 페이지 분할에 코드가 맞춰져 있음.

---

## 작업지시자 정답지 정책

**작업지시자 정답지**: 한컴 **2010** + 한컴 **2022** **편집기** (Windows) 의 PDF 출력만 정답지.

**정답지 아닌 경우**:
- 한글 Viewer (편집기와 다른 코드 경로 — macOS 의 Viewer 가 다른 페이지 분할 확인됨)
- 한컴 외부 변환 도구 (hwp2pdf 등)
- macOS 인쇄 다이얼로그를 통한 PDF 출력 (OS 인쇄 경로)
- 다른 한컴 버전 (2018 등) — 미확인

**Windows 한컴 편집기는 일관**: 한컴 2010, 한컴 2022 모두 35쪽 일치 확인됨 (PR #360 정황).

---

## 컨트리뷰터 안내 (PR 작성 시)

### 검증 환경 명시 의무

PR 본문에 PDF 검증 환경 명시:
1. 한컴 도구 + 버전 (예: 한컴오피스 2024 한글, 한글뷰어 1.31.7)
2. OS + 버전
3. 출력 방법 (한컴 자체 / macOS 인쇄 / 외부 변환 등)
4. 사용 폰트 (한컴 번들 / 사용자 설치 등)

### 신뢰할 수 있는 검증 기준 (우선순위)

1. **결정적 자동 검증** (필수):
   - `cargo test --lib` (회귀 0)
   - `cargo test --test svg_snapshot` (rhwp 자체 일관성)
   - `cargo clippy --lib -- -D warnings`

2. **시각 검증** (참고):
   - **Windows 한컴 편집기 (한컴 2010 또는 2022)** + rhwp SVG 비교 — 권장
   - macOS 한글 Viewer / macOS 인쇄 다이얼로그 출력은 정답지 아님 → 시각 비교 결과는 머지 보장 못함

3. **다른 렌더링 결과** (참고):
   - HTML / Canvas 등 다른 출력 경로와 일관성

### 페이지 분할 영향 PR

페이지 분할은 출력 경로 의존성이 가장 큰 영역입니다. 이 영역의 PR 은 다음 절차 권장:

1. PR 본문에 검증 환경 명시 (필수)
2. 메인테이너 환경 (Windows + 한컴 2010 / 2022 편집기) 재검증 후 머지 결정
3. 회귀 테스트 (`tests/page_number_propagation.rs` 같은 패턴) 포함 권장

---

## 메인테이너 정책 (PR 검토 시)

1. 컨트리뷰터의 "PDF 와 일치" 검증 결과는 **참고 자료**. 1차 기준 아님
2. **머지 전 작업지시자 직접 시각 검증** 을 게이트로 (특히 페이지 분할 영향 PR)
3. PR 댓글에서 명시: "PDF 검증은 결정적이지 않으니 시각 + cargo test 회귀 0 으로 판정"
4. 일반화 알고리즘 흡수 시 (PR #374 사례) 회귀 위험 강함 — 명시 가드 우선

---

## 이슈 #253 (한컴 PDF 기준 Visual Diff 파이프라인)

이슈 [#253](https://github.com/edwardkim/rhwp/issues/253) 의 핵심 가정 — **"한컴 PDF = 단일 권위 기준"** 이 본 정황으로 부분 무효 (한컴 도구 / 출력 경로별 차이). 파이프라인 구축 보류.

재개 조건:
1. 권위 출력 환경 결정 (Windows 한컴 편집기 = 신뢰 가능)
2. 시드 환경 명확화
3. 단일 권위 기준 결정 또는 다른 검증 전략

---

## 관련 문서 / 자료

### 트러블슈팅 / 검토 문서
- [트러블슈팅: 한컴 PDF 환경 의존성](https://github.com/edwardkim/rhwp/blob/devel/mydocs/troubleshootings/hancom_pdf_environment_dependency.md)
- [이슈 #253 영향 분석](https://github.com/edwardkim/rhwp/blob/devel/mydocs/feedback/issue_253_environment_dependency_review.md)
- [CONTRIBUTING.md 의 PDF 검증 안내](https://github.com/edwardkim/rhwp/blob/devel/CONTRIBUTING.md)

### 관련 PR / 이슈
- PR [#360](https://github.com/edwardkim/rhwp/pull/360) (CLOSED) — 정황 I 발견 + 컨트리뷰터의 윈도우 한컴2022 재검증 (35쪽 일치)
- PR [#434](https://github.com/edwardkim/rhwp/pull/434) / 이슈 [#430](https://github.com/edwardkim/rhwp/issues/430) — 정황 II (한컴 2010 / 2020 / 한컴독스 모두 다름)
- 이슈 [#345](https://github.com/edwardkim/rhwp/issues/345) (CLOSED) — 정황 III (한컴 2010 부정확, 한컴 2020 정답)
- PR [#478](https://github.com/edwardkim/rhwp/pull/478) — 정황 IV (21_언어_기출, 한컴 2020 = rhwp 정답, 2010 불일치)
- 이슈 [#253](https://github.com/edwardkim/rhwp/issues/253) (CLOSED) — Visual Diff 파이프라인 보류
- v0.7.7 정정 task: [#359](https://github.com/edwardkim/rhwp/issues/359), [#361](https://github.com/edwardkim/rhwp/issues/361), [#362](https://github.com/edwardkim/rhwp/issues/362)

### v0.7.7 릴리즈
[https://github.com/edwardkim/rhwp/releases/tag/v0.7.7](https://github.com/edwardkim/rhwp/releases/tag/v0.7.7) — TypesetEngine 회귀 정정 사이클 (메인테이너 환경 기준)
