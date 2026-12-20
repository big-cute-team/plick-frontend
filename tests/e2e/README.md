# tests/e2e

배포된 환경을 바깥에서 타는 QA 자동화다(KAN-565). PR을 막지 않는다. 서비스 종료로 정기 실행과
배포 후 자동 실행을 제거했으며, 필요할 때만 수동으로 실행한다. 실행하려면 대상 환경이 가동 중이어야 한다.
GitHub의 `E2E` 워크플로우도 비활성화했다. Actions에서 실행하려면 먼저 워크플로우를 다시 활성화해야 한다.
깨지면 사람이 보는 리플레이(trace·영상·접근성 스냅샷)를 남긴다. 같은 묶음을 `scripts/e2e/heal.sh`가
에이전트에 넘겨 테스트를 고치게 한다.

## 실행

```bash
pnpm --filter @plick/e2e exec playwright install chromium   # 처음 한 번
pnpm test:e2e                                               # dev 전체, 헤드리스
pnpm --filter @plick/e2e test:ui                            # 화면 보면서. 시나리오 목록·브라우저·스텝 타임라인
pnpm --filter @plick/e2e test -- --project=mobile           # 모바일만
pnpm --filter @plick/e2e test -- -g "릴스"                   # 제목으로 고르기
E2E_TARGET=local pnpm test:e2e                              # launch.json 프로필로 띄운 3000·3001
```

대상은 `E2E_TARGET`(dev 기본, prod, local)이고 `E2E_MOBILE_URL`, `E2E_WEB_URL`로 개별 override한다.

dev는 WAF `plick-dev-lock`이 팀 IP 밖을 403으로 막는다. 팀 IP 로컬은 그냥 통과하고, CI 러너는 GitHub Secret
`E2E_BYPASS_TOKEN`을 쿠키 `plick_e2e`로 실어 통과한다(WAF 규칙 `allow-e2e-cookie`, KAN-573).
CI에서 `Wait for targets`가 403으로 멈추면 WAF 규칙의 문자열과 시크릿 값이 어긋난 것이다.

같은 쿠키가 봇 표시이기도 하다(KAN-607). 앱 프록시는 `plick_e2e`가 보이면 값과 상관없이 BE 요청에
`X-Plick-Bot: 1`을 실어 그 이벤트가 `is_bot = true`로 남게 한다. 테스트마다 새 브라우저라 쿠키 없이
들어오는 E2E가 매번 새 방문자로 세어지던 걸 막는 장치라, dev·prod 대상이면 토큰이 없어도(팀 IP 로컬)
쿠키를 심는다. 그래서 AX 지표에서 E2E를 빼려면 이 쿠키가 빠지면 안 된다.

## 구조

```
playwright.config.ts   대상 URL, mobile(Galaxy 360x780)·web(1280x800) 프로젝트, 실패 산출물 정책
fixtures/failure.ts    실패 시 접근성 스냅샷·콘솔 오류·실패 요청·URL을 첨부하는 test. 모든 spec이 이걸 import한다
fixtures/locators.ts   이름 없는 랜드마크(탭바, 보고 있는 릴, 릴 제목)를 한 번만 좁힌 로케이터
fixtures/gestures.ts   swipeUp. 릴스는 휠이 아니라 CDP 터치 드래그에만 반응한다
tools/explore.mjs      화면 탐색 도구. 스텝을 주면 조작하고 접근성 스냅샷을 찍는다
specs/mobile/*.spec.ts dev-m 골든 패스
specs/web/*.spec.ts    dev 골든 패스
```

## 시나리오 만들기

`/e2e <mobile|web> <의도 한 줄>`로 클로드에게 시킨다. 실제 dev 화면의 접근성 트리를 확인하고 spec을 쓰고 통과까지 돌린다.
손으로 만들 때도 같은 도구를 쓴다.

```bash
pnpm --filter @plick/e2e explore -- goto:/reels snap                         # 지금 화면에 무엇이 어떤 이름으로 있나
pnpm --filter @plick/e2e explore -- goto:/reels scope:reel click:button:공유 snap   # 보고 있는 릴 안에서만 찾아 누르고 다시 본다
pnpm --filter @plick/e2e explore -- --web goto:/articles find:좋아요           # 그 텍스트가 든 줄만
pnpm --filter @plick/e2e explore -- --headed goto:/reels pause                # 창을 띄우고 Inspector에서 손으로 이어 조작·녹화
pnpm --filter @plick/e2e record                                              # 처음부터 녹화 (웹은 record:web)
```

explore 스텝은 `goto: scope: click: fill: press: swipe wait: snap find: url pause`다. 자세한 건 `tools/explore.mjs` 머리 주석.
`click`이 여러 개에 걸리면 후보를 찍고 멈추니 `scope:main`, `scope:reel`, `scope:dialog:<이름>`으로 좁힌다.
녹화된 코드는 그대로 쓰지 않는다. CSS와 nth, 좌표를 버리고 `getByRole`로 다시 쓴다.

## 시나리오 규칙

읽기와 이동만 한다. 좋아요·투표·댓글은 dev DB에 남고 로그인이 필요해서 테스트 로그인 엔드포인트가 생길 때까지 넣지 않는다.

쓰기 화면의 낙관적 갱신은 `fixtures/optimistic.ts`로 본다(KAN-748). 서버 액션을 붙잡아 BE에 보내지 않으므로
dev DB에 남는 게 없다. 늦출 조회 응답은 먼저 받아 두고 누른 뒤에 돌려줘 경합을 매번 같은 순서로 만든다.
하이드레이션 전 클릭은 `holdAppScripts`로 앱 스크립트를 붙잡아 서버 HTML만 그려진 화면에서 누르고 풀어 준다(KAN-750).

셀렉터는 `getByRole`과 접근성 이름만 쓴다. CSS 클래스와 `nth`는 쓰지 않는다. 이름이 없는 랜드마크는
`fixtures/locators.ts`에 한 번만 좁히고, 앱에 `aria-label`을 붙이는 게 맞으면 앱 쪽을 고친다.

특정 id(`/articles/8741`)에 기대지 않는다. "목록 첫 기사"처럼 상대적으로 고른다.

`networkidle`을 기다리지 않는다. 트윗 임베드가 계속 폴링해서 끝나지 않는다. 헤딩이나 버튼이 보이는 것으로 판정한다.

## 깨졌을 때

```bash
node scripts/e2e/bundle.mjs                                 # .e2e/failure.json, failure.md
pnpm --filter @plick/e2e exec playwright show-trace tests/e2e/test-results/<테스트>/trace.zip
./scripts/e2e/heal.sh                                       # 에이전트가 test-drift만 고치고 재실행
```

CI 아티팩트(`e2e-dev-<run>`)에 같은 파일이 있다. 받아서 같은 명령으로 연다.
