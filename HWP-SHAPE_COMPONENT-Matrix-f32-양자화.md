# HWP SHAPE_COMPONENT rendering matrix — f32 양자화 규칙

> HWPX `renderingInfo` 의 소수 matrix 값을 HWP5 `SHAPE_COMPONENT` 로 저장할 때, XML 문자열에서 파싱한 `f64` 를 그대로 기록하면 한컴 에디터가 **파일 손상** 으로 판정할 수 있다. 한컴 oracle 은 소수 matrix 값을 먼저 `f32` 로 양자화한 뒤 `f64` 로 승격해 double slot 에 기록한다. rhwp 개발 과정(Task M100-949)에서 역공학으로 확정한 규칙이다.

## 왜 이 문서가 필요한가

HWP5 `SHAPE_COMPONENT` 의 rendering matrix block 은 스펙상 각 원소가 8바이트 double 이다. 스펙만 따라 XML 소수값을 `f64` 로 그대로 저장하면:

- **rhwp 에서는 정상** — 라운드트립도 통과하고 조판도 된다
- **한컴 에디터에서는 파일 손상** — 특정 `SHAPE_COMPONENT` 지점에서 손상 판정 후 이후 페이지 출력을 중단한다

값을 6자리 정도로 표시하면 oracle 과 generated 가 같아 보이기 때문에, payload hash 가 다른데도 원인을 찾기 어렵다. 이 문서는 같은 함정을 피하려는 분과, "표시값은 같은데 한컴이 손상으로 판정한다" 는 증상을 디버깅하는 분에게 도움이 된다.

## 규칙

```text
HWPX XML value: 0.723629
rhwp 기존 저장: f64(0.723629)        ← 한컴 손상 판정
한컴 정답 저장: f64(f32(0.723629))   ← byte-equal
```

HWPX `renderingInfo` 를 HWP5 `raw_rendering` payload 로 materialize 할 때:

- **정수 matrix 값**: 그대로 저장한다 — `1 → f64(1)`, `310 → f64(310)`
- **소수 matrix 값**: `f32` 로 한 번 양자화한 뒤 `f64` 로 승격한다 — `0.723629 → f64(f32(0.723629))`

이 규칙은 **HWP5 저장용 `raw_rendering` payload 에만** 적용한다. 화면 렌더러의 내부 계산이나 IR 의 의미값 전체에 무차별 적용하면 안 된다.

## 대상 record

문제는 다음 HWP5 record tuple 의 `SHAPE_COMPONENT` rendering matrix block 에서 확인되었다.

```text
CTRL_HEADER
SHAPE_COMPONENT      ← rendering matrix block
LIST_HEADER
PARA_HEADER
CTRL_HEADER
SHAPE_COMPONENT
SHAPE_PICTURE
CTRL_HEADER
SHAPE_COMPONENT
SHAPE_PICTURE
SHAPE_RECTANGLE
```

`SHAPE_COMPONENT` 의 해당 영역 구조:

```text
rendering_count: u16
translation matrix: double[6]
repeat rendering_count times:
  scale matrix:    double[6]
  rotation matrix: double[6]
```

## 원인 — 표시값은 같고 byte 는 다르다

필드 디코딩 결과는 사람 눈에는 동일했다.

```text
scale[0] oracle   [0.723629, 0, 310, 0, 0.723636, 0]
scale[0] generated[0.723629, 0, 310, 0, 0.723636, 0]
```

그러나 byte-level diff 에서 하위 바이트가 달랐다.

```text
oracle:    f64(f32(0.723629)) = 0x1.727f800000000p-1
generated: f64(0.723629)      = 0x1.727f8012dfd69p-1
```

한컴 에디터는 이 차이를 조판 오차로 흡수하지 않고 해당 `SHAPE_COMPONENT` subtree 를 파일 손상 / 출력 중단으로 판정할 수 있다.

## 진단 절차

표시값이 같은데 한컴이 손상으로 판정하면 다음 순서로 확인한다.

```text
1. 한컴에서 마지막으로 정상 출력된 위치를 기록한다.
2. 해당 지점 직후의 HWP5 record tuple 을 oracle / generated 로 추출한다.
3. tag, level, size, count, tail, reference 가 같은지 확인한다.
4. 필드 표시상 같은데 payload hash 가 다르면 byte-level diff 를 수행한다.
5. diff offset 이 SHAPE_COMPONENT rendering matrix block 이면 f32 → f64 양자화 여부를 확인한다.
6. 정답 HWP 와 byte-equal 이 되는지 확인한 뒤 한컴 에디터 판정을 받는다.
```

> 주의 — 필드 디코더가 반올림해서 보여주는 값만 믿지 않는다. payload hash 가 다르면 반드시 byte-level diff 를 확인한다.

## 검증 결과

이 규칙을 반영한 뒤 문제 구간이 정답 HWP 와 byte-equal 이 되었고, 작업지시자 한컴 에디터 판정에서 `hwpx-h-01` / `hwpx-h-02` / `hwpx-h-03` / `hy-001` 모두 정상 출력되었다. Task M100-949 의 한컴 파일 손상 / 출력 중단 문제는 이 규칙까지 반영했을 때 해소되었다.

---

> 이 문서는 rhwp 개발 과정에서 역공학으로 확정한 자료이며 자유롭게 참고할 수 있다. 원본 트러블슈팅 기록: `mydocs/troubleshootings/hwpx2hwp_shape_rendering_matrix_precision.md`. 구현 위치: `src/parser/hwpx/section.rs` `parse_rendering_info()`. 관련: [HWP 5.0 Spec Errata](HWP-5.0-Spec-Errata).
