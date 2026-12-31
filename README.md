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

- 홈·소개·FAQ에 canonical, robots 메타, OG·Twitter 메타를 유지합니다.
- 홈과 소개에는 Organization·WebSite·WebPage 구조화 데이터를, FAQ에는 화면 질문·답변과 일치하는 FAQPage 구조화 데이터를 유지합니다.
- 모든 절대 URL(canonical·og:url·og:image·JSON-LD `@id`/`url`·sitemap·robots)은 `https://axfde.com/` 기준으로 유지합니다.
- 홈 푸터의 소개·FAQ·llms.txt·sitemap 링크를 자동 업데이트 때도 지우지 않습니다.
- 가짜 통계·이메일·전화번호를 만들지 않습니다.
- "단, 민간자격 등록 전에는 등록·공인 관련 표기를 하지 않습니다." 문구는 원문 그대로 유지합니다.
- 문의 채널이 정해지면 `index.html`의 `[data-inquiry]` 버튼 두 곳과 소개·FAQ·llms.txt의 문의 안내를 실제 이메일·구글폼·오픈채팅 링크로 함께 바꿉니다.

## 2027-01-01 기준 안내

- 원본 미니앱 `mini-apps/moos-archive-ax-fde/index.html`을 복사해 외부 웹용으로 다듬은 배포본입니다.
- 외부 웹에서는 `prompt:` 링크가 동작하지 않아, 강사 지원·문의 버튼은 클릭 시 "문의 채널(이메일·구글폼 등) 연결 준비 중입니다." 안내를 띄웁니다. 문의 채널은 아직 연결되어 있지 않습니다.
- 자체 도메인 `axfde.com`이 GitHub Pages에 연결되어 있어, 루트의 `robots.txt`·`sitemap.xml`이 `https://axfde.com/` 기준으로 제공됩니다. 검색엔진에는 `https://axfde.com/sitemap.xml`을 제출합니다.
