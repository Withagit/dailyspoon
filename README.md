# 데일리스푼 (DailySpoon) 공식 홈페이지

어린이 교육 구독 플랫폼 **데일리스푼**의 공개 웹페이지입니다. `https://dailyspoon.kr` (GitHub Pages).

- 운영: 주식회사 어센트웍스 · 대표 양소영
- 사업자등록번호 159-87-03692 · 통신판매업신고번호 제2025-용인수지-2455
- 경기도 용인시 수지구 광교중앙로 338 비동 알109-3호(상현동)
- 문의: withagit.biz@gmail.com · 031-548-2962

## 구조

- `index.html` — 데일리스푼 MVP 랜딩(소개·콘텐츠 샘플 미리보기·요금제·FAQ·구독 신청·마이페이지 시안)
- `preview-1.png` ~ `preview-4.png` — 《굿모닝 똑똑레터》 샘플 1~4면
- `test-pay.html` — **결제 테스트(샌드박스) 전용 페이지** (`/test-pay.html`). 공개 Application ID만 사용, 실제 청구 없음. 검색 노출 금지(noindex + robots.txt). 메인 화면에서는 링크하지 않음. **실결제 전환 시 파일 삭제(또는 `SANDBOX_TEST_ENABLED=false`) 필요**
- `robots.txt` — `/test-pay.html` 크롤링 제외
- `CNAME` — `dailyspoon.kr` 커스텀 도메인 설정

이 페이지는 결제·알림톡 발송 없이 화면을 확인하는 MVP 시안입니다.
