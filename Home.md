# rhwp

처음 에는 hwp 파서만 만들자로 시작했습니다.
다음에는 뷰어만 만들어 보고 끝내자까지.
그러다가 어느새 편집과 저장까지 하는 프로젝트가 되어 버렸습니다.

## 지난 30년간

왜 hwp는 오픈소스로 렌더링과 저장이 가능한 수준에 도달하지 못했는가?
스스로 질문을 던져보게 되었습니다.

## 클로드 코드와의 만남

ai 로 코딩 어시스턴스로 출발해서 이제는 페어 프로그래밍까지 하게 되었습니다. 
이제는 인간 개발자 동료들보다 왜 클로드 코드 파트너가 더 편해졌을까? 하는 생각도 종종 하게 됩니다.

## 이 프로젝트의 목표

가장 주된 목표는 hwp/hwpx 의 완전한 오픈소스 생태계를 위한 씨앗으로 역할하기 입니다. 
하지만 개발자들이 ai agent 방식으로 코딩을 하지 말고, 페어 프로그래밍의 동료로 인정하고 함께 개발하기라는 하나의 새로운 시도를 위한 온보딩 가이드북이 되었으면 합니다.
그래서 이 프로젝트의 시작부터 현재까지의 모든 기록을 문서화 해서 공유합니다.

## 훈민정음의 철학을 이어서

AX 의 가장 중요한 부분은 인간과 AI 사이의 정보를 문서화 하는 부분도 포함된다고 믿습니다. 
모두의 한글을 만들어 가는 소프트웨어로 hwp 포맷을 선택한 것은 지난 30년간 워드와 조판의 조화에 특화된 매력적인 부분이 있어서 입니다.
마이크로소프트의 워드나 오픈오피스 모두 좋은 워드프로세스 프로그램들입니다. 
하지만 한글을 담기에 hwp 는 수많은 시간 많은 사람들의 노력과 땀이 들어가 있는 매우 훌륭한 그릇입니다.
ai 기술을 사용하여 이전에는 개인이 할 수 없던 작업량을 해결할 수 있는 덕분에 모두의 한글 프로젝트가 시작되었습니다. 

## 워드와 조판의 그 어디쯤

rhwp 프로젝트를 진행하면서 워드프로세스와 조판의 그 어디쯤? 으로 규정해야 겠다는 생각이 문득 들었습니다.
hwp 프로그램은 그런 면에서 꽤나 흥미로운 소프트웨어라고 생각합니다.
하지만 이렇게 매력적인 프로그램이 폐쇄적인 라이선스 정책과 생태계 때문에 많은 사람들로 부터 외면받는  것도 사실입니다. 
어쩔 수 없이  아래한글을 쓴다는 사람들의 목소리도 존재합니다. 
그래서 저는 모두의 한글 이라는 프로젝트 이름을 좋아합니다.

## 최종 목적

v 3.0.0 이 되면 사람 뿐만 아니라 ai 모델과 에이전트들도 자유롭게 모두의 한글을 사용해서 PDF 가 아닌 한글로 문서를 만들 수 있게 하는 것입니다.

---

## 문서 안내

### 비전·선언

- [왜 rhwp는 Skia 렌더링에 힘을 쏟는가](%EC%99%9C-rhwp%EB%8A%94-Skia-%EB%A0%8C%EB%8D%94%EB%A7%81%EC%97%90-%ED%9E%98%EC%9D%84-%EC%8F%9F%EB%8A%94%EA%B0%80) — 리눅스 커뮤니티에 드리는 호소문: 렌더링을 위임하지 않고 소유하기, 화면=인쇄, 그리고 함께 걸어 달라는 부탁

### 방법론·기여

- [Hyper-Waterfall 문서 체계 가이드](Hyper%E2%80%90Waterfall-%EB%AC%B8%EC%84%9C-%EC%B2%B4%EA%B3%84-%EA%B0%80%EC%9D%B4%EB%93%9C) — rhwp 의 문서 구조가 왜 이렇게 설계되었는지
- [Investigation / Spike PR 가이드](Investigation-PR-%EA%B0%80%EC%9D%B4%EB%93%9C) — "조사도 머지 가능합니다" 패턴
- [HWPX2HWP Probe 추적 온보딩](HWPX2HWP-Probe-%EC%B6%94%EC%A0%81-%EC%98%A8%EB%B3%B4%EB%94%A9) — 한컴 호환성 손상/배치 문제를 probe 방식으로 추적하는 실전 절차

### HWP 기술 자료

- [HWP 5.0 Spec Errata](HWP-5.0-Spec-Errata) — 공식 스펙 문서 vs 실제 바이너리 불일치 30건 (rhwp 발견 자료, 자유 참고)
- [HWP LINE_SEG vpos 이해](HWP-LINE_SEG-vpos-%EC%9D%B4%ED%95%B4) — 페이지 수 차이의 원인이 되는 LINE_SEG 정보 설명
- [HWP 탭 리더(Tab Leader) 렌더링](HWP-Tab-Leader-Rendering) — 목차 점선 리더 + RIGHT 탭 시멘틱 (한컴 의도 재해석) — 외부 기여자 [@seanshin](https://github.com/seanshin) 분석
- [HWP SHAPE_COMPONENT Matrix f32 양자화](HWP-SHAPE_COMPONENT-Matrix-f32-%EC%96%91%EC%9E%90%ED%99%94) — HWPX→HWP 저장 시 소수 matrix 값 f32 양자화 (한컴 파일 손상 회피, Task M100-949 역공학 확정)
- [한컴 PDF 환경 의존성](%ED%95%9C%EC%BB%B4-PDF-%ED%99%98%EA%B2%BD-%EC%9D%98%EC%A1%B4%EC%84%B1) — 한컴 PDF 출력은 환경별 (도구/버전/OS/출력 방법) 로 결과가 다름. 정답지로 사용 불가. 컨트리뷰터 / 메인테이너 검증 정책 정리
- [HWP 그림 Crop Scale 룰](HWP-%EA%B7%B8%EB%A6%BC-Crop-Scale-Rule) — `pic.crop` (HU) ↔ image bin (px) 변환의 표준 룰 (75 HU/px = DPI 96). 케이스별 분기 없이 일관 적용. Task #430 회귀 사례 + Task #477 정정
- [HWP 셀 Padding 방어 로직](HWP-%EC%85%80-Padding-%EB%B0%A9%EC%96%B4-%EB%A1%9C%EC%A7%81) — `cell.padding.top + bottom > cell.height` 인 비정상 IR 케이스 (mel-001 1700 HU vs 1280 HU) 의 한컴 자체 방어 로직 모방. Task #501 정정

### 사용 가이드

- [Export API 사용 가이드](Export-API-%EC%82%AC%EC%9A%A9-%EA%B0%80%EC%9D%B4%EB%93%9C) — `exportHwp() / exportHwpx()` bytes 반환 → 서버 업로드 / 로컬 저장 / 진행률 표시 등 시나리오별 예시
- [Cloudflared 로 rhwp-studio 외부 HTTPS 접근](Cloudflared-%EB%A1%9C-rhwp-studio-%EC%99%B8%EB%B6%80-HTTPS-%EC%A0%91%EA%B7%BC) — vite dev server 를 본인 도메인 HTTPS 로 노출 (개인 / 임시 용도). 보안 주의사항 포함. [@NoteBlockMR](https://github.com/NoteBlockMR) 제안 기반

### 법률·정책

- [Legal FAQ](Legal-FAQ)
