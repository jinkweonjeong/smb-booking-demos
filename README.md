# 예약·문의 랜딩 라이브 데모 12종 + 100개 업종 검색 허브 (v2 2차 리뉴얼)

> 작성: 인아2 피클 · `[담당: 인아2 피클]` · 최신 반영: 2026-12-19 (AI-Gathering `smb-landing-booking-kit` v2 2차 리뉴얼 `7d3996e` — G2 운동·레슨 · G3 클래스·공방 · G4 식음·대관 완전 차별화 + 100개 업종 검색 허브)

자영업 매장용 **예약·문의 랜딩 시안 12종**과 **100개 업종 검색 허브**를 한 주소에서 눌러 볼 수 있게 모은 정적 사이트입니다.
`index.html`이 허브(업종 검색 + 11개 그룹 필터 + 100개 업종 인덱스)이고, 데모 12종은 각각 한 파일 안에 CSS·JS가 들어 있고 Pretendard 웹폰트도 `demos/assets/fonts/`에 함께 두어 **외부 요청이 없습니다**.

## 구성

```
smb-booking-demos/
├── index.html               ★ 메인 허브 — 100개 업종 검색 + 11개 그룹 필터 + 라이브 데모 12종 + 100개 업종 전체 인덱스
├── README.md                이 문서
├── demos/                   인아2 피클 데모 7종 (v2 1차·2차 리뉴얼)
│   ├── hair-salon.html        [G1 v2] 미용실·헤어숍 — 무드 헤어 (연남동)
│   ├── salon-nail.html        [G1 v2] 네일·속눈썹 숍 — 한결 네일 스튜디오 (성수동)
│   ├── pilates-pt.html        [G2 v2] 운동·레슨 — 바름 필라테스 (망원동)
│   ├── workshop-class.html    [G3 v2] 원데이 클래스·공방 — 온기 공방 (망원동)
│   ├── dining-rental.html     [G4 v2] 식음·공간 대관 — 온 테이블 (합정)
│   ├── cleaning-interior.html [G6 v2] 방문 청소·이사·가전·방역 — 맑은공간 홈케어 (불광동)
│   ├── renovation-repair.html [G7 v2 신규] 시공·수리·인테리어 — 바른시공 (영등포 당산동)
│   └── assets/                히어로·상세 사진 9장(AI 생성 예시 — 실제 매장 아님) + PretendardVariable.woff2(OFL)
├── stay-leisure.html        [G5] 숙박·레저 — 물결재 독채펜션 (정인우 피클 · 수정 없이 링크만)
├── education-pro.html       [G8] 교육·학원·상담·전문직 — 한빛 입시·보습학원 / 한빛 세무·법률·노무 (정인우 피클)
├── pet-care.html            [G9] 펫·돌봄 — 포롱 케어 (정인우 피클)
├── wedding-custom.html      [G10] 웨딩·이벤트·촬영·주문제작 — 하루결 스튜디오 (정인우 피클)
└── clinic-health.html       [G11] 병의원·건강 — 늘봄의원 (정인우 피클)
```

- 루트의 5개 파일(`stay-leisure.html`·`education-pro.html`·`pet-care.html`·`wedding-custom.html`·`clinic-health.html`)은 **정인우 피클이 만든 신규 5개 그룹 데모**(커밋 `2e55522`)이며, 이 저장소의 2차 작업에서는 **파일을 수정하지 않고 `index.html`에서 링크로만 연결**했습니다.
- `demos/` 7종은 `AI-Gathering` → `smb-landing-booking-kit/demos/` 의 최신본을 그대로 복사하고, 배포 주소 기준 URL(canonical·og:url·og:image·twitter:image·JSON-LD url)만 바꾼 것입니다.

## v2 2차 리뉴얼에서 달라진 점 (2026-12-19)

| 데모 | 그룹 | 핵심 차별화 | 차별화 폼(동작하는 기능) |
|---|---|---|---|
| `demos/pilates-pt.html` | **G2 운동·레슨** | 이번 주 시간표(요일 탭·**강사 필터**·잔여 자리), 강사 3인 자격·전문분야, 체험 수업(1회 10,000원) vs 정규 등록 구분, 수강권·환불·휴강·양도 규정, 준비물·샤워실·락커·주차 | 시간표의 **신청** → 그 슬롯의 요일(이번 주 날짜)·시간·강사가 폼에 채워짐, 강사 선택 시 희망 시간표가 그 강사 수업만으로 갱신, **목적 칩(복수 선택)**, 운동 경험, **부상·통증 이력 칩(해당 없음 단독) + 메모**, 체험/정규 안내 문구 전환 |
| `demos/workshop-class.html` | **G3 원데이 클래스·공방** | 클래스 4종(물레·손성형·베이킹·캔들·석고) 카드(난이도·소요시간·완성품·재료비 포함), **회차별 잔여석 칩**, 수업 진행 순서, 6인+ 단체·프라이빗 안내, 취소·일정 변경·환불 규정 | 회차 칩 클릭 → `f-slot`·클래스·예상 금액 반영, **마감 회차는 대기 신청으로 전환**(`#waitNotice`), 클래스 필터, **인원 6명 이상 → 단체 안내**, **알레르기·주의사항 칩**, 클래스에 따라 **수령 방식**(당일 수령/후가공 픽업/택배) 전환·불가 항목 숨김, 예상 금액 실시간 계산 |
| `demos/dining-rental.html` | **G4 식음·공간 대관** | 룸 3종(메인 홀 단체석·프라이빗 룸·루프탑 테라스) **정원표·요금표·그림**, 메뉴·요금표, 이용 안내·룸 룰(시간 초과·외부 음식·음향·퇴실·주차), 계약금·환불 규정 | 히어로 **인원 선택 → 들어갈 수 있는 룸** 표시, 룸·인원·메뉴·이용 시작 시간~이용 시간 선택 → **예상 총액(대관료+시간 초과+최소 주문+옵션+봉사료 10%)·계약금 20%·종료 시각 실시간 계산**, **목적 선택**, **외부음식·음향·빔·장식 옵션 체크(룸별 가능 여부 자동 잠금)**, 정원 초과 경고·정원 밖 인원 접수 차단, 영업 종료(22:00) 초과·월요일 휴무 접수 차단, 같은 룸·날짜·시간대 중복 접수 안내(같은 탭 임시 기록 기준) |

- **메인 허브 `index.html` 전면 개편** — 상단 히어로 + **실시간 업종 검색창**(100개 업종명·동의어 매칭 → 소속 그룹 배지 + 바로 체험할 데모 링크), **인기 검색 칩 10개**(미용실·입주청소·누수·수리·필라테스·공방·세무·변호사·애견호텔·케이크·한의원·펜션), **11개 그룹 필터 탭**(전체 11그룹 / G1 뷰티 … G11 병의원) + **라이브 데모 카드 12종**(그룹 배지·제목·핵심 차별화 1줄·대표 업종 태그·데모 열기 →), **100개 업종 전체 인덱스**(G1~G11 칩 목록, 클릭 시 그룹 데모로 이동), 상단 **"모든 가격·기간·수치는 시연용 예시"** 안내.
- v2 1차(같은 날) G1 `hair-salon`·`salon-nail`, G6 `cleaning-interior`, G7 `renovation-repair` 리뉴얼은 그대로 유지했습니다.
- G2·G3·G4 3종의 폼은 **`buildPayload()`**가 `name`·`phone`·`date`·`time`·`topic`과 사람이 읽는 요약 **`extra`**를 만들고 **`submitBooking()`**이 전송(데모 모드/`no-cors` 폴백 포함)합니다. 기존 Apps Script 13열(`추가 정보` 열)과 호환되며, 신규 키(`injury`·`wait`·`pickup`·`allergy`·`hours`·`menu`·`rent`·`minOrder`·`serviceFee`·`deposit` 등)는 `apps_script.gs`의 `EXTRA_FIELDS`에 한국어 라벨로 추가했습니다.

## 주소

- 허브: `https://jinkweonjeong.github.io/smb-booking-demos/`
- 데모(12종):
  - `https://jinkweonjeong.github.io/smb-booking-demos/demos/hair-salon.html` (G1)
  - `https://jinkweonjeong.github.io/smb-booking-demos/demos/salon-nail.html` (G1)
  - `https://jinkweonjeong.github.io/smb-booking-demos/demos/pilates-pt.html` (G2)
  - `https://jinkweonjeong.github.io/smb-booking-demos/demos/workshop-class.html` (G3)
  - `https://jinkweonjeong.github.io/smb-booking-demos/demos/dining-rental.html` (G4)
  - `https://jinkweonjeong.github.io/smb-booking-demos/stay-leisure.html` (G5 · 정인우 피클)
  - `https://jinkweonjeong.github.io/smb-booking-demos/demos/cleaning-interior.html` (G6)
  - `https://jinkweonjeong.github.io/smb-booking-demos/demos/renovation-repair.html` (G7)
  - `https://jinkweonjeong.github.io/smb-booking-demos/education-pro.html` (G8 · 정인우 피클)
  - `https://jinkweonjeong.github.io/smb-booking-demos/pet-care.html` (G9 · 정인우 피클)
  - `https://jinkweonjeong.github.io/smb-booking-demos/wedding-custom.html` (G10 · 정인우 피클)
  - `https://jinkweonjeong.github.io/smb-booking-demos/clinic-health.html` (G11 · 정인우 피클)
- GitHub Pages는 이 저장소의 `main` 브랜치 `/ (root)`를 그대로 배포합니다. 2026-12-19 Pages 활성화되어 위 주소가 열립니다.
- 각 데모의 `canonical`·`og:url`·`og:image`·`twitter:image`와 JSON-LD `url`은 위 주소 기준으로 맞춰 두었습니다.
  저장소 이름을 바꾸면 `demos/*.html`과 `index.html`에서 `https://jinkweonjeong.github.io/smb-booking-demos` 부분을 같은 방식으로 바꿉니다.

## 로컬에서 열기

```bash
cd smb-booking-demos
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/ → 검색·카드 클릭
```

## 검수

```bash
# 원본 키트(AI-Gathering/smb-landing-booking-kit)에서
python3 tools/qa_demos.py          # 데모 7종 253/253 통과 (390×844·360×800 모바일 + 1280×900 데스크톱, 동적 기능·buildPayload 포함)
python3 tools/qa_hub.py            # 이 저장소 index.html 허브 41/41 통과 (390×844 + 1280×900)
python3 tools/qa_hub.py --shots /tmp/hub-shots   # 스크린샷도 저장
```

- **허브 `qa_hub.py` 41항목**: 390×844·1280×900 가로 넘침 0, 콘솔·페이지·요청 오류 0, 데모 카드 12종·링크 12개 로컬 HTTP 200, 100개 업종 인덱스 1~100 중복 0, 그룹 탭 11개 + 전체, 상단 '시연용 예시' 안내, **검색창 15개 검색어 → 첫 결과 그룹 매칭**(에어컨 청소→G6, 한의원→G11, 케이크→G10, 세무사→G8, 미용실→G1, 입주청소→G6, 누수·수리→G7, 필라테스→G2, 공방→G3, 애견호텔→G9, 펜션→G5, 세무·변호사→G8, 속눈썹→G1, 주문제작 케이크→G10, 캠핑장→G5), 인기 검색 칩 10개 → 검색어·결과 표시, 결과 클릭 → 데모 이동, 그룹 탭 G2 필터 → 데모 1종·업종 11개, 전체 → 12종 복원, 업종 인덱스 칩 href 유효.
- **데모 7종 `qa_demos.py` 253/253**: v2 1차 4종 점검 + 2차 G2·G3·G4 동적 기능(위 표의 기능) + `buildPayload` 직렬화 확인.
- **`test_apps_script.py` 62/62**: Apps Script 논리(시트 적재·알림·중복 경고·수식 인젝션 방어·EXTRA_FIELDS 보존 등).

## 지키는 것

- 12개 데모의 상호·주소·전화·가격·시간표·메뉴는 **모두 예시**입니다. 실제 매장 정보가 아닙니다.
- 사진은 AI로 만든 예시 이미지이고, 일부 갤러리·사례·히어로(G7)·클래스 완성품(G3)·룸 그림(G4)은 예시 일러스트입니다(실제 매장 아님).
- 정인우 피클의 루트 5개 데모(`stay-leisure`·`education-pro`·`pet-care`·`wedding-custom`·`clinic-health`)는 내용을 바꾸지 않고, 2026-12-20 검수 보완 공통분(`form method="post"`·`localStorage` 저장 제거·휴무/영업시간 하드 차단)만 적용했습니다.
- 모든 페이지는 `noindex, nofollow`입니다. 시안이므로 검색에 노출하지 않습니다.
- 예약 폼은 데모 모드입니다 — 빈 제출 오류·완료 화면까지 동작하지만 **접수 내용은 어디에도 저장·전송되지 않습니다**(2026-12-20: `localStorage` 최근 5건 저장 제거 · `dining-rental` 중복 확인만 같은 탭 `sessionStorage`에 룸·날짜·시간을 임시 기억). 폼은 `method="post"`라 스크립트가 꺼져 있어도 입력값이 주소창 URL에 실리지 않습니다.
- **하드 차단(2026-12-20 검수 보완)**: 휴무일(진료과별 휴진일·일·월 휴무·월요일 휴무), 영업 종료를 넘는 종료 시각·시간대, 오늘 이미 지난 시간, 정원 마감·정원 밖 인원은 경고가 아니라 접수되지 않습니다(사장님 확인 후 확정하는 구조는 유지, 같은 룸·날짜·시간대 중복만 경고).
- 판매자 연락처·계좌는 넣지 않습니다.

## 원본

- `jinkweonjeong/AI-Gathering` → `smb-landing-booking-kit/demos/` 의 7종 데모(v2 2차 리뉴얼 반영본, 커밋 `7d3996e`)를 그대로 복사하고, 배포 주소 기준 URL만 바꾼 것입니다.
- 업종 분류·동의어·그룹 매핑: `AI-Gathering` → `research/2026-12-19-smb-100-industries-ux-grouping.md` (`d0a7f2a`).
- 데모별 검수 기준·바꾸는 지점은 원본의 `smb-landing-booking-kit/demos/README.md`를 참고합니다.
