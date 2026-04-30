# HWP 그림 Crop Scale 룰 — 표준 75 HU/px (DPI 96)

> HWP 의 `pic.crop` 좌표 (HWPUNIT) 와 BinData 의 PNG/JPEG 픽셀 사이 변환에 적용해야 할 명세 룰. 이 룰을 벗어난 계산식은 시각 회귀를 유발한다.

## 한 줄 룰

**HWP 표준: 1 inch = 7200 HU = 96 px → 75 HU/px**.

`pic.crop` (HU) 와 image bin (px) 의 변환은 **항상 75 HU/px scale** 로 정합한다.

## 왜 룰인가 (휴리스틱이 아니라)

HWP 명세상 좌표계는 HWPUNIT (1 inch = 7200) 기준이며, 한컴이 BinData 에 저장하는 image 는 표준 DPI 96 으로 작성된다. 이는 **명세에 근거한 룰**이며 케이스별 추정이 아니다.

```rust
const HU_PER_PX: f64 = 75.0;
let scale_x = HU_PER_PX;
let scale_y = HU_PER_PX;
let src_x = cl as f64 / scale_x;
let src_y = ct as f64 / scale_y;
let src_w = (cr - cl) as f64 / scale_x;
let src_h = (cb - ct) as f64 / scale_y;
```

## HWP 의 두 가지 image bin 케이스

| 케이스 | image bin 본질 | 예 |
|--------|---------------|------|
| **A: image = crop 적용 후** | 한컴이 BinData 에 저장 시 이미 crop 영역만 PNG 로 인코딩 | k-water-rfp.hwp pi=31 (K-water 로고), 표 셀 안 그림 다수 |
| **B: image = 원본** | PNG 가 원본 이미지, `pic.crop` 이 PNG 안에서 잘라낼 영역 정의 | exam_kor.hwp 헤더 ("국어 영역(A 형)") |

표준 75 HU/px 룰을 적용하면 두 케이스가 자동으로 정합 처리된다:

- **A 케이스**: `crop_w_hu / 75 ≈ image 폭 (px)` → src_w ≈ img_w → viewBox 가 image 전체 → image 가 박스에 stretch (정상)
- **B 케이스**: `crop_w_hu / 75 < image 폭 (px)` → src_w 가 image 의 좌측 일부 → viewBox 가 그 영역만 → 일부만 박스에 stretch (정상)

## 룰 검증

### 케이스 A — k-water-rfp pi=31

| 정합 | 값 |
|------|-----|
| common (박스 폭) | 12150 HU = 162 px |
| original | 14119 × 7766 HU |
| crop | (0, 0, 12660, 6960) |
| image bin (PNG) | 169 × 93 px |

룰 적용:
- src_w = 12660 / 75 = **168.8** ≈ image 폭 169 → **image 전체 표시**

### 케이스 B — exam_kor 헤더

| 정합 | 값 |
|------|-----|
| original | 174000 × 26580 HU |
| crop | (0, 0, 102366, 26580) — 좌측 58.8% |
| image bin (PNG) | 2320 × 354 px |

룰 적용:
- src_w = 102366 / 75 = **1364.88** = image 폭 2320 의 58.8% → **좌측 영역만 표시**

두 케이스 모두 룰 정합. 케이스별 분기 코드 불필요.

## 회귀 origin 사례 — Task #430

**잘못된 계산** (PR #434 / Task #430, commit `a5541f9`):

```rust
// scale 을 image 가 원본이라는 가정 하에 계산
scale_x = orig_w_hu / img_w_px   // 14119 / 169 = 83.54 HU/px
src_w = (cr - cl) / scale_x      // 12660 / 83.54 = 151.54 (image 폭의 89.66%)
```

이 계산식은 **케이스 B (exam_kor 헤더) 만 정합**. 케이스 A (k-water pi=31 등) 에서는 image 의 좌측 89.66% 만 viewBox 에 매핑되어 외부 박스에 1.069배 stretch — **이미지가 확대된 모습으로 표시**.

작업지시자 통찰: *"이미지 컨트롤의 크기는 같지만, 한컴은 전체 이미지가 커진 것이고, rhwp 는 이미지를 crop 시킨 후 확대하는 잘못된 해석"*.

이는 단일 케이스 (케이스 B) 정합에 맞춘 PR 가 다른 케이스 (케이스 A) 에서 회귀를 유발한 사례다. 명세 룰 (75 HU/px) 을 벗어난 계산식이 회귀의 원인.

## 정정 (Task #477)

`compute_image_crop_src` 를 표준 룰 단일 계산식으로 정합화. `original_size_hu` 인자는 라운드트립 보존 메타로만 유지하며 계산에는 사용하지 않는다.

```rust
pub(crate) fn compute_image_crop_src(
    crop_hu: (i32, i32, i32, i32),
    _original_size_hu: Option<(u32, u32)>,
    _img_w_px: f64,
    _img_h_px: f64,
) -> (f64, f64, f64, f64) {
    let (cl, ct, cr, cb) = crop_hu;
    const HU_PER_PX: f64 = 75.0;
    let scale_x = HU_PER_PX;
    let scale_y = HU_PER_PX;
    let src_x = cl as f64 / scale_x;
    let src_y = ct as f64 / scale_y;
    let src_w = (cr - cl) as f64 / scale_x;
    let src_h = (cb - ct) as f64 / scale_y;
    (src_x, src_y, src_w, src_h)
}
```

## 컨트리뷰터 / 메인테이너 점검 항목

이미지 처리 PR 머지 시 다음 항목을 확인:

1. **HWP 표준 DPI 96 (75 HU/px) 룰 정합** — `compute_image_crop_src` 의 scale 계산식이 표준 룰 외 다른 식이면 재검토
2. **두 케이스 모두 시각 검증** — 단위 테스트 + 작업지시자 시각 판정 게이트 둘 다 필요:
   - 케이스 A: k-water-rfp pi=31 (PNG = crop 후 image)
   - 케이스 B: exam_kor 헤더 (PNG = 원본 image)
3. **자동 검증 만으로 부족** — `cargo test`, `svg_snapshot`, byte 비교 모두 통과해도 시각 결함 가능 (참조: [한컴 PDF 환경 의존성](%ED%95%9C%EC%BB%B4-PDF-%ED%99%98%EA%B2%BD-%EC%9D%98%EC%A1%B4%EC%84%B1))

## 단위 테스트

`src/renderer/svg/tests.rs`:
- `test_compute_image_crop_src_kwater_pi31` — 케이스 A 회귀 정정 검증
- `test_compute_image_crop_src_exam_kor_header` — 케이스 B 정정 의도 보존
- `test_compute_image_crop_src_offset_top_left` — 양방향 crop offset
- `test_compute_image_crop_src_no_crop_full_image` — 전체 영역
- `test_compute_image_crop_src_fallback_when_original_size_missing` — original_size_hu 미공급 시 폴백

## 관련 문서

- [HWP 5.0 Spec Errata](HWP-5.0-Spec-Errata) — HWP 명세 정합
- [한컴 PDF 환경 의존성](%ED%95%9C%EC%BB%B4-PDF-%ED%99%98%EA%B2%BD-%EC%9D%98%EC%A1%B4%EC%84%B1) — 한컴 정답지 환경 정합
- 프로젝트 내 [`mydocs/troubleshootings/image_crop_scale_rule.md`](https://github.com/edwardkim/rhwp/blob/devel/mydocs/troubleshootings/image_crop_scale_rule.md) — 결함 정황 + 회귀 origin 추적 + 재발 방지

## 일반화된 원칙

> **명세 룰 우선** — HWP 표준 (1 inch = 7200 HU = 96 px) 은 명세이며, image 처리에서 일관 적용해야 한다. PR 의 정정이 일부 케이스를 정정해도 **명세 룰을 벗어난 계산**라면 다른 케이스에서 회귀 위험이 있다.
