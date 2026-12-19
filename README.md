# 예약·문의 랜딩 데모 7종 (정적 미리보기 번들 · v2 1차 리뉴얼)

> 작성: 인아2 피클 · `[담당: 인아2 피클]` · 최신 반영: 2026-12-19 (AI-Gathering `smb-landing-booking-kit` v2 1차 리뉴얼 — G1 뷰티 · G6 방문 청소·이사·가전·방역 · G7 시공·수리 신규)

자영업 매장용 **예약·문의 랜딩 시안 7종**을 한 주소에서 눌러 볼 수 있게 모은 정적 사이트입니다.
`index.html`이 목차이고, 일곱 데모는 각각 한 파일 안에 CSS·JS가 들어 있고 Pretendard 웹폰트도 `demos/assets/fonts/`에 함께 두어 **외부 요청이 없습니다**.

## 구성

```
smb-booking-demos/
├── index.html               데모 7종 목차 (카드 → 각 데모로 이동)
├── README.md                이 문서
└── demos/
    ├── salon-nail.html      [G1 v2] 네일·속눈썹 숍 — 한결 네일 스튜디오 (성수동)
    ├── pilates-pt.html      필라테스·PT — 바름 필라테스 (망원동)
    ├── workshop-class.html  공방·원데이 클래스 — 온기 공방 (망원동)
    ├── hair-salon.html      [G1 v2] 미용실·헤어숍 — 무드 헤어 (연남동)
    ├── cleaning-interior.html  [G6 v2] 방문 청소·이사·가전·방역 — 맑은공간 홈케어 (불광동)
    ├── dining-rental.html   식당·파티룸 대관 — 온 테이블 (합정)
    ├── renovation-repair.html  [G7 v2 신규] 시공·수리·인테리어 — 바른시공 (영등포 당산동)
    └── assets/              히어로 사진 9장(AI 생성 예시 — 실제 매장 아님) + PretendardVariable.woff2(OFL)
```

## v2 1차 리뉴얼에서 달라진 점 (2026-12-19)

| 데모 | 그룹 | 핵심 차별화 | 차별화 폼(동작하는 기능) |
|---|---|---|---|
| `hair-salon.html` | G1 뷰티 | 시술별 소요시간·가격표(기장/옵션 추가금 공개), 담당 디자이너, 스타일 갤러리, 자격·경력·위생, 취소·노쇼 규정, 첫 방문 체크리스트 | 시술 카테고리→세부 시술 선택 시 **예상 소요시간·금액 자동 합산**, 기장(미디엄 +20,000원/롱 +40,000원)·옵션(클리닉·새치·탈색·커트 추가), 마감(20:00) 전에 끝나지 않는 시작 시간 자동 비활성, 모발 상태 칩, 담당 디자이너 |
| `salon-nail.html` | G1 뷰티 | 시술별 시간·가격표, 상태·옵션 추가금표, 스타일 갤러리, 자격·위생(사진), 취소·노쇼 규정, 첫 방문 체크리스트 | 시술 카테고리→세부 선택 합산, **손톱 상태 칩**(타샵 젤·연장·손상 등), **젤 제거·보강·연장·아트 추가** 옵션, 담당 아티스트 |
| `cleaning-interior.html` | G6 방문 청소·이사·방역 | **기본 포함 / 별도 추가비 항목표**(“표에 없는 추가비는 청구하지 않습니다”), 진행 순서 타임라인, 7일 무상 재작업·30일 방역 보증, 장비·친환경 약품, 사진 촬영 가이드 | 첫 화면 **미니 계산기**, 서비스 유형(입주·이사 청소 / 거주 청소 / 사무실·상가 / 이사(운반·원룸·가정) / 가전 청소 / 방역·해충) 전환 시 **조건부 필드**, 평수·방·화장실 수·오염도·현장 상태 칩·엘리베이터·주차·짐 유무 반영 **예상 가견적 범위 실시간 계산**, 현장 사진 최대 5장 미리보기 |
| `renovation-repair.html` | G7 시공·수리·인테리어 (신규) | "부위·증상·현장 사진 기반 상담형" — 부위별 가격대·기간표, **비포/애프터 사례 4종**(필터), 공정·기간 타임라인, 자재 등급·시공 범위 비교표, 하자보증(최대 2년)·사업자/보험 정보 | 첫 화면 **"어디가 불편하세요?"** 유형 선택 → 예상 기간·가격대, 유형별 **증상 체크 칩** 전환, 부위·면적·거주 여부, 현장 사진 최대 5장 미리보기, 희망 방문 실측 일시·상담 방식·예산 범위·자재 선호 |

- 청소와 인테리어가 섞여 있던 기존 `cleaning-interior.html`은 **청소·이사·방역 전용(G6)**으로 다시 만들고, **시공·수리(G7)**는 `renovation-repair.html`로 분리했습니다.
- G1·G6·G7 4종의 폼은 **`buildPayload()`**가 `name`·`phone`·`date`·`time`·`topic`과 사람이 읽는 요약 **`extra`**를 만들고 **`submitBooking()`**이 전송(데모 모드/`no-cors` 폴백 포함)합니다. 기존 Apps Script 13열(`추가 정보` 열)과 호환되며, 상세는 원본 `smb-landing-booking-kit/demos/README.md` 2-2절을 봅니다.
- G7 히어로와 비포/애프터, G1 스타일 갤러리는 **예시 일러스트(SVG·카드 UI)**이며 화면에 그렇게 표시되어 있습니다.
- G2(필라테스)·G3(공방)·G4(대관) 3종과 100개 업종 검색 허브는 2차 작업으로 남아 있습니다.

## 주소

- 목차: `https://jinkweonjeong.github.io/smb-booking-demos/`
- 데모: `https://jinkweonjeong.github.io/smb-booking-demos/demos/<파일>.html`
  - `hair-salon.html` · `salon-nail.html` · `cleaning-interior.html` · `renovation-repair.html` · `pilates-pt.html` · `workshop-class.html` · `dining-rental.html`
- GitHub Pages는 이 저장소의 `main` 브랜치 `/ (root)`를 그대로 배포합니다. 2026-12-19 Pages 활성화되어 위 주소가 열립니다.
- 각 데모의 `canonical`·`og:url`·`og:image`·`twitter:image`와 JSON-LD `url`은 위 주소 기준으로 맞춰 두었습니다.
  저장소 이름을 바꾸면 `demos/*.html`과 `index.html`에서 `https://jinkweonjeong.github.io/smb-booking-demos` 부분을 같은 방식으로 바꿉니다.

## 로컬에서 열기

```bash
cd smb-booking-demos
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/ → 카드 클릭
```

## 지키는 것

- 일곱 데모의 상호·주소·전화·가격·시간표는 **모두 예시**입니다. 실제 매장 정보가 아닙니다.
- 사진은 AI로 만든 예시 이미지이고, 일부 갤러리·사례·히어로는 예시 일러스트입니다(실제 매장 아님).
- 모든 페이지는 `noindex, nofollow`입니다. 시안이므로 검색에 노출하지 않습니다.
- 예약 폼은 데모 모드입니다 — 빈 제출 오류·완료 화면까지 동작하지만 **접수 내용은 어디에도 저장·전송되지 않습니다**.
- 판매자 연락처·계좌는 넣지 않습니다.

## 검수 (원본 키트에서)

```bash
python3 tools/qa_demos.py   # 7종 225/225 통과 (390×844·360×800 모바일 + 1280×900 데스크톱, 동적 기능·buildPayload 포함)
```

## 원본

- `jinkweonjeong/AI-Gathering` → `smb-landing-booking-kit/demos/` 의 7종 데모(v2 1차 리뉴얼 반영본)를 그대로 복사하고, 배포 주소 기준 URL만 바꾼 것입니다.
- 데모별 검수 기준·바꾸는 지점은 원본의 `smb-landing-booking-kit/demos/README.md`를 참고합니다.
