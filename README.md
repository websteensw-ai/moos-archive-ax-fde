# 무스 아카이브 × AX FDE

**무스 아카이브 × AX FDE — AI·AX 교육 운영 플랫폼** 웹사이트입니다.

- 배포 주소: https://websteensw-ai.github.io/moos-archive-ax-fde/
- 저장소: https://github.com/websteensw-ai/moos-archive-ax-fde

## 구성

- `index.html` — 홈 (소개 · FDE 육성 · 강사 모집 · 기업·발주 4개 탭)
- `about.html` — 무스 아카이브 × AX FDE 소개 페이지
- `faq.html` — 자주 묻는 질문 11개와 FAQPage 구조화 데이터
- `sitemap.xml` — 홈·소개·FAQ 사이트맵
- `robots.txt` — 검색엔진·AI 검색 크롤러 허용 규칙 (자체 도메인 연결 시 루트에서 사용)
- `llms.txt` — AI 답변·인용을 위한 핵심 정의와 주요 페이지 안내
- `favicon.svg`, `og-image.svg` — 파비콘과 공유 이미지

## SEO · AEO · GEO 유지 원칙

- 홈·소개·FAQ에 canonical, robots 메타, OG·Twitter 메타를 유지합니다.
- 홈과 소개에는 Organization·WebSite·WebPage 구조화 데이터를, FAQ에는 화면 질문·답변과 일치하는 FAQPage 구조화 데이터를 유지합니다.
- 홈 푸터의 소개·FAQ·llms.txt·sitemap 링크를 자동 업데이트 때도 지우지 않습니다.
- 가짜 통계·이메일·전화번호를 만들지 않습니다.
- "단, 민간자격 등록 전에는 등록·공인 관련 표기를 하지 않습니다." 문구는 원문 그대로 유지합니다.
- 문의 채널이 정해지면 `index.html`의 `[data-inquiry]` 버튼 두 곳과 소개·FAQ·llms.txt의 문의 안내를 실제 이메일·구글폼·오픈채팅 링크로 함께 바꿉니다.

## 2027-01-01 기준 안내

- 원본 미니앱 `mini-apps/moos-archive-ax-fde/index.html`을 복사해 외부 웹용으로 다듬은 배포본입니다.
- 외부 웹에서는 `prompt:` 링크가 동작하지 않아, 강사 지원·문의 버튼은 클릭 시 "문의 채널(이메일·구글폼 등) 연결 준비 중입니다." 안내를 띄웁니다. 문의 채널은 아직 연결되어 있지 않습니다.
- GitHub Pages 프로젝트 사이트에서는 프로젝트 경로의 `robots.txt`보다 도메인 루트의 `robots.txt`가 우선합니다. 검색엔진에는 `sitemap.xml` 주소를 직접 제출합니다.
