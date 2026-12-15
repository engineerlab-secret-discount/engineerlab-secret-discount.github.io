# 엔지니어랩 할인코드 — 2026.12.15 리뉴얼

기존 저장소: https://github.com/engineerlab-secret-discount/engineerlab-secret-discount.github.io
공개 주소: https://engineerlab-secret-discount.github.io/

## 업로드
1. ZIP을 압축 해제합니다.
2. 기존 저장소의 main 브랜치에서 Add file → Upload files를 선택합니다.
3. 압축 해제한 **내부 파일과 폴더 전체**를 저장소 루트에 업로드합니다. ZIP 자체를 업로드하지 마세요. 기존 파일의 덮어쓰기를 허용하세요.
4. Commit changes를 선택합니다. Settings → Pages의 기존 main / (root) 설정은 유지합니다.
5. 배포 완료 후 홈페이지와 각 메뉴, 코드 복사, 결제 계산기를 테스트합니다. 기존 assets/images/landing.webp 등은 삭제할 필요가 없으며 이번 페이지에서는 불러오지 않습니다.

## 변경점
- 기존 주소와 네이버·Google 사이트 소유확인 메타 태그 유지
- 실제 제휴 링크는 메인 페이지의 #coupon-issue 섹션에 한 번만 배치하며, 나머지 연결은 해당 섹션으로 이동하는 내부 링크로 통일
- 할인코드 중심 홈, 발급, 결제, 강좌, 문제 해결, 사이트 소개 6페이지
- 정적 HTML, CSS, 로컬 JS. 별도 빌드·서버·결제 서비스 불필요
- sitemap.xml, rss.xml, robots.txt, canonical, OG, JSON-LD, manifest, 404 noindex
- 신규 OG 이미지 및 아이콘은 코드로 제작, 기존 장문 광고 이미지 미사용
- 실제 대상 상품, 계정별 발급 상태는 공식 페이지에서 최종 확인

## 배포 후
네이버 서치어드바이저: 사이트맵 https://engineerlab-secret-discount.github.io/sitemap.xml 및 RSS https://engineerlab-secret-discount.github.io/rss.xml 제출, 웹페이지 수집 요청. Google Search Console: 사이트맵 제출 및 URL 검사. 검색 노출·AI 브리핑 인용은 보장되지 않습니다.
