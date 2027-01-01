# AXFDE

**AXFDE — AI·AX 교육 운영 플랫폼** 웹사이트입니다.

- 배포 주소: https://axfde.com/ (GitHub Pages 커스텀 도메인, `CNAME`)
- 저장소: https://github.com/websteensw-ai/moos-archive-ax-fde

## 구성

- `index.html` — 홈 (소개 · FDE 육성 · 강사 모집 · 기업·발주 4개 탭)
- `about.html` — AXFDE 소개 페이지
- `faq.html` — 자주 묻는 질문 11개와 FAQPage 구조화 데이터
- `sitemap.xml` — 홈·소개·FAQ 사이트맵 (`https://axfde.com/` 기준)
- `robots.txt` — 검색엔진·AI 검색 크롤러 허용 규칙 (커스텀 도메인 루트에서 사용)
- `llms.txt` — AI 답변·인용을 위한 핵심 정의와 주요 페이지 안내
- `CNAME` — GitHub Pages 커스텀 도메인 (`axfde.com`)
- `favicon.svg`, `og-image.svg` — 파비콘과 공유 이미지

## SEO · AEO · GEO 유지 원칙

- 타사·대기업 브랜드/제품명은 공개 문구·메타·구조화 데이터에 노출하지 않고, 중립적인 역량 표현(예: `경영 BI·의사결정 대시보드`)으로 씁니다.
- 디자인 톤: Soft Glass UI. 아이스 화이트·페리윈클 바탕 위 은은한 블루·라벤더 빛, 반투명 유리 카드와 blur, 화이트 하이라이트 보더, 딥 인디고 포인트. 공공사업 맥락을 고려해 과하게 화려하지 않게 유지하고 본문 16px·줄 간격 1.7과 가독성을 지킵니다.
- 히어로 이미지는 로컬 파일 `hero-training.jpg`(1280×720)를 상대 경로로 씁니다(외부 이미지 의존 0건).

- 홈·소개·FAQ에 canonical, robots 메타, OG·Twitter 메타를 유지합니다.
- 홈과 소개에는 Organization·WebSite·WebPage 구조화 데이터를, FAQ에는 화면 질문·답변과 일치하는 FAQPage 구조화 데이터를 유지합니다.
- 모든 절대 URL(canonical·og:url·og:image·JSON-LD `@id`/`url`·sitemap·robots)은 `https://axfde.com/` 기준으로 유지합니다.
- 홈 푸터의 소개·FAQ·llms.txt·sitemap 링크를 자동 업데이트 때도 지우지 않습니다.
- 가짜 통계·이메일·전화번호를 만들지 않습니다.
- "단, 민간자격 등록 전에는 등록·공인 관련 표기를 하지 않습니다." 문구는 원문 그대로 유지합니다.
- 강사 지원·교육 발주 문의는 온라인 접수 폼(`https://docs.google.com/forms/d/e/1FAIpQLScckSbtWKeIIDn4fXpXu5v5t8-8LbjU3Xd2_-7vaNYgNsIwpg/viewform`)으로 접수하며, 홈·소개·FAQ·llms.txt의 문의 안내를 이 링크로 통일합니다.
- 공식 블로그는 `연려실기 블로그`(https://evangelistmoo.tistory.com/, AX FDE·금융·경제)이며, 홈 소개 탭 하단 카드와 푸터·소개·FAQ·llms.txt에서 링크합니다.

## 2027-01-01 기준 안내

- 원본 미니앱 `mini-apps/moos-archive-ax-fde/index.html`을 복사해 외부 웹용으로 다듬은 배포본입니다.
- 외부 웹에서는 `prompt:` 링크가 동작하지 않아, 강사 지원·문의 버튼은 온라인 접수 폼 링크로 연결합니다.
- 자체 도메인 `axfde.com`이 GitHub Pages에 연결되어 있어, 루트의 `robots.txt`·`sitemap.xml`이 `https://axfde.com/` 기준으로 제공됩니다. 검색엔진에는 `https://axfde.com/sitemap.xml`을 제출합니다.
