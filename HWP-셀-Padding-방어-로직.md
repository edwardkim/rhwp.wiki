# HWP 셀 Padding 의 한컴 방어 로직

## 개요

HWP 파일의 셀 IR (`cell.padding.top`, `cell.padding.bottom`) 합산이 `cell.height` 자체를 초과하는 **비정상 케이스** 에서 한컴 편집기가 자체 방어 로직으로 처리하는 동작과 rhwp 의 정합 정책.

본 문서는 [이슈 #501](https://github.com/edwardkim/rhwp/issues/501) (mel-001.hwp p2 인원현황 표 셀 높이 회귀) 분석 결과로 작성.

## 비정상 IR 의 정합

### 발견 케이스 — mel-001.hwp p2 pi=22

8행×12열 인원현황 표의 r=2/r=4/r=6/r=7 (현 원) 행 셀:

```
셀[21] r=2,c=2 rs=1,cs=1 h=1280 w=4935 pad=(141,141,1700,1700) aim=false bf=16 paras=1 text="현 원"
```

| 필드 | 값 | px (96 DPI) |
|------|---|------|
| cell.height | 1280 HU | **17.07** |
| cell.padding.top | 1700 HU | 22.67 |
| cell.padding.bottom | 1700 HU | 22.67 |
| **pad_top + pad_bottom** | **3400 HU** | **45.33** ★ |

→ **셀 안 padding 합산이 셀 자체 높이의 2.66배**. 콘텐츠 영역 (inner_height = cell.h - pad_t - pad_b) 이 음수.

### HWPX 정합

```xml
<hp:tc ... hasMargin="0" ...>
  <hp:cellSz width="4935" height="1280"/>
  <hp:cellMargin left="141" right="141" top="1700" bottom="1700"/>
</hp:tc>
```

- `hasMargin="0"` (= `apply_inner_margin=false`): HWP 스펙상 **셀 고유 여백 미사용**
- 그러나 IR 의 cellMargin 값은 명시적으로 1700 HU 저장

## 한컴의 처리 방식 — 자체 방어 로직 추정

작업지시자 시각 검증으로 확인된 한컴 편집기 출력:

| 항목 | 한컴 출력 |
|------|----------|
| 셀[21] "현 원" 텍스트 | **정상 표시** (셀 영역 안) |
| 행 분배 | 균등 (r=1=17.07 / r=2=17.07) |
| 표 전체 높이 | cell.height 합산 정합 |

→ 한컴은 비정상 IR (pad > cell.h) 을 **자체 방어 로직** 으로 처리. 정확한 알고리즘은 한컴 비공개 영역이지만, 동작은 **padding 을 셀 안에 들어가도록 비례 축소** 또는 무시로 추정.

## rhwp 의 정합 정책

### 회귀 origin

`src/renderer/layout/table_layout.rs::resolve_cell_padding` 의 [Task #347](https://github.com/edwardkim/rhwp/issues/347) 가드:

```rust
let prefer_cell_axis = |c: i16, t: i16| -> bool {
    if cell.apply_inner_margin {
        c != 0
    } else {
        // aim=false: cell이 table보다 명백히 큰 경우만 cell 우선 (의도된 비대칭)
        (c as i32) > (t as i32)
    }
};
```

Task #347 가 **KTX 목차 R=1417 HU** 같은 작성자 의도된 비대칭 padding 정합을 위해 도입한 가드. KTX 케이스에서는 cell.padding > table.padding 이지만 cell.height 안에 들어감 → 정합.

mel-001 p2 셀[21] 의 1700 HU 도 cell 우선으로 적용 → **셀 안 padding 합산 > cell.height** → 시각 회귀:
1. measure_table_impl 의 row_heights[r] = required_height (66+px) 거대 → raw_table_height ≈ 327px
2. TAC 표 비례 축소 적용 (scale ≈ 0.45) → 모든 행 12~20px 축소
3. cell rect 좁아짐 + paragraph_layout 발행 차단 → "현 원" 미표시 + 셀 진입 안됨

### 정정 — 한컴 방어 로직 모방

`resolve_cell_padding` 끝에 추가 가드:

```rust
// [Task #501] 한컴 방어 로직 모방 — cell.padding.top + bottom 합산이
// cell.height 자체를 초과하면 (mel-001 p2 셀[21]: pad=1700 HU 두 축, h=1280 HU)
// 한컴은 자체 가드로 cell 안에 콘텐츠가 들어가도록 처리. cell.height 의 절반까지
// 비례 축소 (HWP 스펙 외 한컴 동작 모방).
let (pad_top, pad_bottom) = if cell.height < 0x80000000 {
    let cell_h_px = hwpunit_to_px(cell.height as i32, self.dpi);
    let total_v_pad = pad_top + pad_bottom;
    if cell_h_px > 0.0 && total_v_pad >= cell_h_px {
        let max_v_pad = cell_h_px * 0.5;
        let scale = max_v_pad / total_v_pad;
        (pad_top * scale, pad_bottom * scale)
    } else {
        (pad_top, pad_bottom)
    }
} else {
    (pad_top, pad_bottom)
};
```

### 안전망 — measure_table_impl 가드

`src/renderer/height_measurer.rs::measure_table_impl` 1-b단계 (content_height + pad → required_height) 에서도 동일 가드. cell padding 이 cell.height 를 초과하면 IR cell.height 권위 우선:

```rust
let required_height = if cell_h_px > 0.0
    && total_pad > cell_h_px * 0.5
    && content_height <= cell_h_px
{
    cell_h_px  // IR 권위 우선
} else {
    content_height + total_pad
};
```

## 정책 정합

### 적용 케이스

| 조건 | 동작 |
|------|------|
| `pad_top + pad_bottom < cell.height` | 정상 (가드 미발동, IR 그대로) |
| `pad_top + pad_bottom >= cell.height` | **방어 로직** — cell.height 의 절반까지 비례 축소 |

### 비-적용 케이스 (회귀 0)

- KTX 목차 (R=1417 HU): cell.height (예 2000 HU) 안에 들어감 → 가드 미발동
- 일반 표 padding (≤ 141 HU): 가드 미발동
- 비-TAC 표: 측정 path 차이 없음

## 검증

본 정정의 작업지시자 시각 검증 (2026-05-01):

- mel-001 p2 pi=22 행 0 (헤더): 12.36 → 26.4 (정상) ★
- 합계 r=1/r=2 분배: 27.45/7.99 → 17.07/17.07 ★
- 셀[21] "현 원" 텍스트 정상 표시 ★
- rhwp-studio 셀 진입 정상 ★

## 메모리 룰 정합

본 정합 영역은 다음 메모리 룰 적용:

- **`feedback_hancom_compat_specific_over_general`** — 일반화 알고리즘 회피, 구조 가드 (pad > cell.h 케이스 한정)
- **`feedback_pdf_not_authoritative`** — 한컴 PDF 출력 정답지 직접 사용 회피, 한컴 동작 모방 정책으로 일관성 확보

## 후속 작업

- 1700 HU 같은 비정상 IR 이 한컴 편집기 UI 에서 어떻게 입력되는지 추적
- HWP 5.0 Spec 의 `cellMargin` 상한 (cell.height 와의 관계) 명시 영역 검증
- 다른 비정상 IR 케이스 (예: padding < 0, padding > 표 전체 높이) 점검

## 관련 자료

- 트러블슈팅: [`mydocs/troubleshootings/cell_padding_exceeds_cell_height.md`](https://github.com/edwardkim/rhwp/blob/devel/mydocs/troubleshootings/cell_padding_exceeds_cell_height.md)
- 이슈 [#501](https://github.com/edwardkim/rhwp/issues/501): mel-001.hwp 셀 높이 회귀
- Task [#279](https://github.com/edwardkim/rhwp/issues/279): 셀 padding 정책 초기
- Task [#347](https://github.com/edwardkim/rhwp/issues/347): KTX 목차 비대칭 padding 정합
- 위키: [HWP 5.0 Spec Errata](HWP-5.0-Spec-Errata)
