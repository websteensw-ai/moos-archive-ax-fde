# 무스 아카이브 × AX FDE

**무스 아카이브 × AX FDE — AI·AX 교육 운영 플랫폼** 단일 페이지 웹사이트입니다.

- 배포 주소: https://websteensw-ai.github.io/moos-archive-ax-fde/
- 저장소: https://github.com/websteensw-ai/moos-archive-ax-fde

## 구성

- `index.html` — 사이트 전체 (단일 HTML 파일, 외부 CDN·스크립트 의존 없음)
- 4개 탭: 소개 · FDE 육성 · 강사 모집 · 기업·발주

## 2027-01-01 기준 안내

- 원본 미니앱 `mini-apps/moos-archive-ax-fde/index.html`을 복사해 외부 웹용으로만 다듬은 배포본입니다. 원본은 수정하지 않았습니다.
- 외부 웹에서는 `prompt:` 링크가 동작하지 않아, 강사 지원·문의 버튼은 클릭 시 "문의 채널(이메일·구글폼 등) 연결 준비 중입니다." 안내를 띄우는 버튼으로 바꿨습니다. 문의 채널(이메일·구글폼 등)은 아직 연결되어 있지 않습니다.
- 공유용 메타 태그(`description`, `og:title`, `og:description`, `og:type=website` 등)를 추가했습니다.
- "단, 민간자격 등록 전에는 등록·공인 관련 표기를 하지 않습니다." 문구와 가짜 통계 금지 원칙은 원문 그대로 유지했습니다.
- 문의 채널이 정해지면 `index.html`의 `[data-inquiry]` 버튼 두 곳을 실제 이메일·구글폼 링크로 바꾸면 됩니다.
