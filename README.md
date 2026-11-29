# 산골애 거제고현본점 — AI 검색 최적화 홈페이지

네이버 플레이스(산골애 거제고현본점, place 15580994)의 공개 정보를 기준으로 만든 단일 페이지 홈페이지입니다.
서버·DB 없이 정적 파일만 올리면 동작합니다.

## 파일 구성

```
sangolae-homepage/
├─ index.html                홈페이지 본문 (CSS·JSON-LD 포함, 이미지 외 외부 의존 없음)
├─ robots.txt                검색·AI 크롤러 허용 + 사이트맵 위치
├─ sitemap.xml               검색엔진 제출용 사이트맵
├─ images/
│   ├─ jeonbok-nurungji-samgyetang.jpg  누룽지 전복 삼계탕 (히어로)
│   ├─ nurungji-ori-baeksuk.jpg         수제 누룽지 오리백숙
│   ├─ ori-jumulleok.jpg                명품 오리주물럭
│   ├─ ori-saenggogi.jpg                슬라이스 오리생고기
│   ├─ interior.jpg                     매장 내부(홀·단체석)
│   ├─ storefront.jpg                   매장 외부
│   ├─ dessert-hongsi.jpg               아이스 홍시 (후식)
│   └─ og-image.jpg                     SNS 공유 미리보기 (1200×630)
└─ assets/fonts/
    ├─ fonts.css
    ├─ gowun-batang-400.woff2  제목용 서체 (사용 글자만 추린 서브셋)
    └─ gowun-batang-700.woff2
```

## 배포 주소

- 라이브 사이트: **https://rnjsrldh-rgb.github.io/sangolae-geoje/**
- 저장소: https://github.com/rnjsrldh-rgb/sangolae-geoje (공개, `main` 브랜치 루트 → GitHub Pages)

`index.html`, `robots.txt`, `sitemap.xml` 안의 주소는 위 GitHub Pages 주소로 모두 바꿔 두었습니다.

- `index.html` : `<link rel="canonical">`, `og:url`, `og:image`, `twitter:image`, JSON-LD 안의 `url`·`image`·`@id`
- `robots.txt` : `Sitemap:` 줄
- `sitemap.xml` : `<loc>`

나중에 산골애 자체 도메인(예: `sangolae.co.kr`)을 사서 연결하면 이 세 파일의 주소만 새 도메인으로 바꾸고,
GitHub 저장소 Settings → Pages의 Custom domain에 새 도메인을 넣으면 됩니다.

## 호스팅 후 할 일

1. 홈페이지 주소가 나오면 네이버 플레이스 → 업체정보 수정 → **홈페이지** 칸에 입력 (지금은 페이스북 주소가 들어 있음)
2. 네이버 서치어드바이저(sa.search.naver.com)에 사이트 등록 → `sitemap.xml` 제출
3. Google Search Console에 사이트 등록 → `sitemap.xml` 제출
4. 카카오톡·문자로 링크를 보냈을 때 이미지가 뜨는지 확인 (og-image)

## 내용 고칠 때

- **메뉴·가격** : `index.html` 안의 `전체 메뉴와 가격` 목록과 JSON-LD(`"hasMenu"` 부분) 두 곳을 함께 고쳐야 검색엔진이 읽는 값도 같이 바뀝니다.
- **영업시간** : 본문 `요일별 영업시간` 표와 JSON-LD `openingHoursSpecification`을 함께 수정.
- **사진 교체** : `images/` 안의 같은 파일 이름으로 덮어쓰면 코드 수정 없이 바뀝니다.

## 정보 기준

- 기준일: 2026-11-29
- 출처: 네이버 플레이스 공개 정보(홈·메뉴·정보 탭), 매장 안내문 사진
- 메뉴 가격은 2026-07-26 네이버 플레이스에 마지막으로 등록된 값입니다.
