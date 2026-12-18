# 예약·문의 랜딩 데모 6종 (정적 미리보기 번들)

> 작성: 인아2 피클 · `[담당: 인아2 피클]` · 최신 반영: 2026-12-19 05:10 KST (AI-Gathering `b5ca444`, 데모 6종 최신본 + 예약폼 오류 안내·`no-cors` 확인 중 처리)

자영업 매장용 **예약·문의 랜딩 시안 6종**을 한 주소에서 눌러 볼 수 있게 모은 정적 사이트입니다.
`index.html`이 목차이고, 여섯 데모는 각각 한 파일 안에 CSS·JS가 들어 있고 Pretendard 웹폰트도 `demos/assets/fonts/`에 함께 두어 **외부 요청이 없습니다**.

## 구성

```
smb-booking-demos/
├── index.html               데모 6종 목차 (카드 → 각 데모로 이동)
├── README.md                이 문서
└── demos/
    ├── salon-nail.html      네일·속눈썹 숍 — 한결 네일 스튜디오 (성수동)
    ├── pilates-pt.html      필라테스·PT — 바름 필라테스 (망원동)
    ├── workshop-class.html  공방·원데이 클래스 — 온기 공방 (망원동)
    ├── hair-salon.html      미용실·헤어숍 — 무드 헤어 (연남동)
    ├── cleaning-interior.html  입주청소·인테리어 — 맑은공간 홈케어 (불광동)
    ├── dining-rental.html   식당·파티룸 대관 — 온 테이블 (합정)
    └── assets/              히어로 사진 9장(AI 생성 예시 — 실제 매장 아님) + PretendardVariable.woff2(OFL)
```

## 주소

- 목차: `https://jinkweonjeong.github.io/smb-booking-demos/`
- 데모: `https://jinkweonjeong.github.io/smb-booking-demos/demos/<파일>.html`
- GitHub Pages는 이 저장소의 `main` 브랜치 `/ (root)`를 그대로 배포합니다.
- **GitHub Pages 활성화 필요**: 2026-12-19 기준 저장소 Settings → Pages가 아직 꺼져 있어(저장소 소유자 설정 필요) 위 주소는 Pages를 켠 뒤부터 열립니다. 켜기: Settings → Pages → Source: Deploy from a branch → Branch: `main`, Folder: `/ (root)` → Save.
- 각 데모의 `canonical`·`og:url`·`og:image`·`twitter:image`와 JSON-LD `url`은 위 주소 기준으로 맞춰 두었습니다.
  저장소 이름을 바꾸면 `demos/*.html`과 `index.html`에서 `https://jinkweonjeong.github.io/smb-booking-demos` 부분을 같은 방식으로 바꿉니다.

## 로컬에서 열기

```bash
cd smb-booking-demos
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/ → 카드 클릭
```

## 지키는 것

- 여섯 데모의 상호·주소·전화·가격·시간표는 **모두 예시**입니다. 실제 매장 정보가 아닙니다.
- 사진은 AI로 만든 예시 이미지입니다(실제 매장 아님).
- 모든 페이지는 `noindex, nofollow`입니다. 시안이므로 검색에 노출하지 않습니다.
- 예약 폼은 데모 모드입니다 — 빈 제출 오류·완료 화면까지 동작하지만 **접수 내용은 어디에도 저장·전송되지 않습니다**.
- 판매자 연락처·계좌는 넣지 않습니다.

## 원본

- `jinkweonjeong/AI-Gathering` → `smb-landing-booking-kit/demos/` 의 6종 데모(2026-12-19 커밋 `b5ca444`, 라벨 `for="f-msg"`·청소 JSON-LD `HomeAndConstructionBusiness`·55평 기준 안내·예약폼 서버 거부 사유별 안내·`no-cors` 확인 중 처리 포함)를 그대로 복사하고, 배포 주소 기준 URL만 바꾼 것입니다.
- 데모별 검수 기준·바꾸는 지점은 원본의 `smb-landing-booking-kit/demos/README.md`를 참고합니다.
