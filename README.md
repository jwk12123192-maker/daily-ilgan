# 오늘의 한 줄 — 내 일간 카드 (v0)

셋톡 방에서 2026-12-22 투표(사주 웹도구 + 매일 일진 카드, 3:1)로 고른 60일 프로젝트의 웹도구 v0.

- 화면: 생년월일(양력) 입력 → 1080×1350 카드(날짜·오늘의 일진·내 일간·오늘의 한 줄) → PNG 저장
- 계산: `n = (JDN + 49) mod 60` → 천간 `n % 10`, 지지 `n % 12` (0 = 갑자)
- 검증: 1900-01-01 갑술(10), 2000-01-01 무오(54), 2025-01-01 경오(6), 2026-01-01 을해(11),
  1988-11-02 신유(57), 2000-02-29 정사(53), 2024-02-29 계해(59), 2027-02-04 갑인(50), 2026-12-22 경오(6)
- 일간 10종 한 줄 문구: 부이 초안(2026-12-22)
- 배포 예정: GitHub 저장소 `daily-ilgan` → GitHub Pages (main / root) → https://jwk12123192-maker.github.io/daily-ilgan/
- 미리보기: `_preview/01_input.png`, `_preview/02_result.png`, `_preview/card_sample.png`
- 남은 것: 뮤즈 계산 검증표 → 일진별 변형 문구 v0.1, 방문 집계(GoatCounter 등), 도메인(신호 후), 60일 표(부이)

## 로컬 렌더링 메모
```
LD_LIBRARY_PATH=/workspace/tmp/chromelibs python3 - <<'EOF'
from playwright.sync_api import sync_playwright
...
EOF
```
(chromium headless shell을 쓸 때 `LD_LIBRARY_PATH=/workspace/tmp/chromelibs` 필요)
