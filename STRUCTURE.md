# STRUCTURE · thepa-sample (v0.1 · 원페이지 · Different Spaces)

```
thepa-sample/
├─ index.html                   단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml                name = thepa-sample → thepa-sample.lgt3232.workers.dev
├─ .assetsignore                img/ · _old/ · 문서 · _deploy 배포 제외
├─ tp-archivo-v01.woff2         영문(Archivo 500–900 · 라틴만)
├─ tp-pretendard-v01.woff2      본문 · 한글(Pretendard 300–800)
├─ tp-logo.png                  로고(#2 · 투명 · 먹색)
├─ tp-cafe1–3 · tp-pilates1–4 · tp-flower1–3 · tp-office1–3 · tp-academy1–3 · tp-bakery1–2 (.webp · 4:3)
├─ tp-site1.webp                3D 모델링(#36 · 16:10)
├─ tp-site2–7.webp              시공 현장(1:1)
├─ og-tpa.jpg · favicon.png
├─ img/                         원본 93장 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서
헤더(+ `.snav`) → 히어로(다른 업종, 다른 공간. + 업종 사진 넘김 + 업종 버튼 6) → `#works`(필터 7 · 18장) → `#process`(띠 · 4단계 + 모델링 + 현장) → `#studio`(소개 · 강점 3 · Services 4) → `#contact`(띠 · 전화 + 정보 5줄 + 지도) → 푸터 + `.quick`(전화 상담 · 작업 보기 · 길찾기).

## 규칙
- 색: 흰 #FFF · 띠 #F2F2F2 · 먹색 #111 · 보조 #5E5E5E · 선 #E2E2E2 · 오렌지 #F15C32(면 · 선 · 마침표만 · 오렌지 위 글자는 먹색).
- `p:not([class])`(R-62/64) · 헤더 불투명(R-61) · 앵커 112/78(R-60) · `.snav`(R-59) · `is-in`(R-57) · R-25 앵커(R-68) · 899.98(R-70) · 「네이버 플레이스」(R-77 · R-79) · 모서리 2px.
- 히어로 넘김: `.stage img.on`만 보임 · setInterval 3.6초(숨긴 탭이면 건너뜀) · 동작 줄이기에선 페이드만 .4s(R-68 강제 재생).
- 필터: `.filters button[aria-pressed]` · 고른 업종 외 `li[hidden]` · 보이게 된 항목은 바로 `is-in`.
- 나타나기: 902디자인 방식(화면에 들어온 것만 · 스크롤로 지나친 것 켜기 · 다 켜지면 감시 해제 · 인쇄 땐 전부) · 숨은 항목(`offsetParent` 없음)은 스크롤 켜기에서 건너뜀 · 리빌 안 absolute는 `.stage` 자식(기준이 .stage라 그대로) · `.points li::before`.

## 링크
- 전화 tel:050713571069 · 네이버 플레이스 1798271065 · 인스타 @thepa_official · 블로그 thepaarchi · 유튜브 채널
