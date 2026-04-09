# 법적 FAQ — 저작권 및 역공학에 대한 입장

## Q: rhwp는 역공학(리버스 엔지니어링)으로 만든 것인가요?

**아닙니다.** rhwp는 한글과컴퓨터가 공개한 [한글 문서 파일(.hwp) 공개 문서](https://www.hancom.com/)를 참고하여 개발하였습니다. 이 사실은 프로젝트의 모든 배포물(README, CONTRIBUTING.md, npm README, VSCode README)에 명시되어 있습니다.

다만, 공개 스펙 문서에 27건의 오류가 있어 실제 HWP 파일의 바이너리 데이터를 참고하여 정정한 부분이 있습니다. 이 정정 내역은 [`mydocs/tech/hwp_spec_errata.md`](https://github.com/edwardkim/rhwp/blob/main/mydocs/tech/hwp_spec_errata.md)에 전부 공개되어 있습니다.

## Q: 역공학이라 해도 합법인가요?

**네, 합법입니다.**

### 한국법

저작권법 제101조의4(프로그램코드역분석)는 다음 조건에서 역공학을 허용합니다:
- 독립적으로 창작한 컴퓨터프로그램과의 **호환에 필요한 정보**를 얻기 위해
- 그 프로그램의 **기능을 조사·분석·시험**하는 행위

rhwp는 HWP 파일 포맷의 호환성 확보를 위한 프로젝트로, 이 조건에 해당합니다.

### 해외법

- **미국**: DMCA §1201(f) — 상호운용성을 위한 역공학 허용
- **EU**: 소프트웨어 지침 제6조 — 상호운용성을 위한 역컴파일 허용

### 판례 및 선례

호환 소프트웨어 개발은 전 세계적으로 정당한 경쟁으로 인정됩니다:
- **LibreOffice**: MS Office 파일 포맷 호환 (역공학 + OOXML 공개 스펙)
- **반디집/빵집**: ALZ, EGG 포맷 호환
- **Samba**: Windows SMB 프로토콜 호환
- **Wine**: Windows API 호환
- **기존 HWP 뷰어**: 폴라리스오피스, 하나워드 등 다수의 상용 HWP 호환 제품

## Q: HWP 호환 소프트웨어를 만드는 것은 영업방해인가요?

**아닙니다.** 호환 제품을 만드는 것은 정당한 경쟁이며, 부정경쟁방지법이나 저작권법에서 금지하는 행위가 아닙니다.

이 논리를 따르면:
- LibreOffice는 Microsoft를 영업방해
- Chrome은 Internet Explorer를 영업방해
- 반디집은 이스트소프트를 영업방해

하는 것이 되며, 이는 성립하지 않습니다.

## Q: 한컴 폰트를 사용하고 있나요?

**아닙니다.** 개발 초기에 폰트 메트릭스 데이터베이스 구축 목적으로 로컬에서 사용한 폰트 파일이 실수로 포함되었으나, 발견 즉시 다음 조치를 완료했습니다:

- 저작권 폰트 83개 파일을 **Git 히스토리 전체에서 완전 제거** (`git filter-repo`)
- 모든 브랜치와 태그를 force push
- 릴리즈 삭제 후 재생성
- `.gitignore`에 재발 방지 등록
- fork 소유자에게 re-fork 공지 ([Issue #63](https://github.com/edwardkim/rhwp/issues/63))
- [사과문 공지](https://github.com/edwardkim/rhwp/discussions/65)

현재 웹 배포에는 **오픈 라이선스 폰트(Pretendard, Noto Sans/Serif KR, 나눔고딕 등)**만 사용합니다.

## Q: 한컴의 상표를 무단 사용하고 있나요?

프로젝트의 모든 배포물(README, npm, VSCode 익스텐션)에 다음 면책 조항을 명시하고 있습니다:

> "한글", "한컴", "HWP", "HWPX"는 주식회사 한글과컴퓨터의 등록 상표입니다.
> 본 프로젝트는 한글과컴퓨터와 제휴, 후원, 승인 관계가 없는 독립적인 오픈소스 프로젝트입니다.

## Q: 공개 스펙 문서의 오류 27건은 무엇인가요?

한컴이 공개한 HWP 5.0 스펙 문서와 실제 바이너리 구현 간의 불일치 사항입니다. 예를 들어:

| # | 불일치 내용 |
|---|-----------|
| 1 | BorderFill 직렬화 순서가 스펙과 다름 (순차 → 인터리브) |
| 3 | GShapeObject 바이트 오프셋 4바이트 차이 |
| 10 | ParagraphShape의 첫 2비트가 정렬이 아닌 미사용 필드 |
| 27 | PrvImage가 BMP/GIF가 아닌 PNG 포맷 사용 |

전체 목록: [`mydocs/tech/hwp_spec_errata.md`](https://github.com/edwardkim/rhwp/blob/main/mydocs/tech/hwp_spec_errata.md)

**공개 스펙대로 구현하면 파일이 깨집니다.** 이는 한컴의 문서 관리 책임이며, rhwp 프로젝트가 이를 발견하고 공개한 것은 오히려 HWP 생태계에 기여하는 행위입니다.

## 참고 문서

- [THIRD_PARTY_LICENSES.md](https://github.com/edwardkim/rhwp/blob/main/THIRD_PARTY_LICENSES.md) — 서드파티 라이선스 전체 목록
- [ttfs/FONTS.md](https://github.com/edwardkim/rhwp/blob/main/ttfs/FONTS.md) — 폰트 메트릭스 DB 구축 가이드
- [HWP 스펙 정오표](https://github.com/edwardkim/rhwp/blob/main/mydocs/tech/hwp_spec_errata.md) — 공식 스펙 오류 27건

---

*이 문서는 커뮤니티에서 제기되는 법적 우려에 대한 프로젝트의 공식 입장입니다.*
