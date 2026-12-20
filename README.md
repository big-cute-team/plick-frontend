# 해축이모 (구 PLick)

<img src="apps/mobile/app/opengraph-image.png" alt="해축이모 - 해외축구 이적 루머와 이슈 모음" width="720" />

해외축구 소식을 읽고, 경기 결과를 예측하고, 팬들과 의견을 나누는 축구 커뮤니티 서비스.
프리미어리그를 중심으로 흩어진 이적 루머와 이슈를 모아 모바일 웹과 데스크톱 웹으로 제공했다.

소프트웨어마에스트로 서울 17기 팀 프로젝트로 기획·개발·운영했으며, 서비스 운영 중 일간 활성 사용자(DAU) 11,000명을 달성했다.
이 저장소는 프론트엔드 애플리케이션과 배포·모니터링 구성을 담고 있다.

> 현재 서비스 운영은 종료되었다. 아래는 운영 당시의 제품과 기술 구조를 정리한 기록이다.

## 핵심 기능

| 기능           | 설명                                                                           |
| -------------- | ------------------------------------------------------------------------------ |
| 축구 소식·릴스 | 이적 루머와 이슈를 기사·세로 스와이프 피드로 탐색하고, 관심 구단별로 모아 보기 |
| 경기 정보      | 라이브 스코어, 일정·순위, 라인업과 경기 프리뷰 확인                            |
| 승부예측·투표  | 경기 결과 예측, 시즌 랭킹, 축구 주제별 밸런스게임과 의견 나누기                |
| 팬 커뮤니티    | 댓글·좋아요·실시간 채팅으로 다른 팬들과 소통                                   |

## 기술 스택

| 영역        | 기술                                                                       |
| ----------- | -------------------------------------------------------------------------- |
| 프론트엔드  | Next.js 16 (App Router), React 19, TypeScript                              |
| 상태·스타일 | TanStack Query 5, Zustand 5, Tailwind CSS 4, 공용 디자인 토큰              |
| 모노레포    | pnpm Workspaces, Turborepo                                                 |
| 품질 관리   | ESLint, Prettier, Husky, Node.js Test Runner, Playwright                   |
| 인프라·배포 | AWS CloudFront, S3, WAF, ALB, EC2 Auto Scaling, CodeDeploy, GitHub Actions |
| 관측·분석   | Prometheus, Grafana, CloudWatch, Google Analytics 4                        |

## 인프라 구조

운영 환경과 개발 환경을 분리하고, 모바일·데스크톱 앱을 각각 배포했다. 아래는 프론트엔드 요청 흐름이다.

```text
사용자 → Route 53 → CloudFront + WAF
                      ├─ 정적 자산 → S3
                      └─ 문서·API → Public ALB
                                      └─ EC2 Auto Scaling (PM2)
                                           ├─ Next.js Web    :3000
                                           └─ Next.js Mobile :3001
                                                └─ Internal ALB → Backend API

GitHub Actions → S3 배포 번들 → CodeDeploy → EC2 Blue/Green 배포
EC2 앱 지표 → Prometheus ─┐
ALB 지표    → CloudWatch ─┴→ Grafana → Slack 알림
```

- 정적 파일은 S3와 CDN으로 분리하고 이전 빌드의 자산도 보관해 배포 전후 청크 파일 누락에 대응했다.
- 공개 페이지는 정적 생성·ISR(주기적 재생성)과 CDN 캐시를 활용하고, 사용자별 데이터는 별도로 조회했다.
- CodeDeploy의 Blue/Green 방식으로 새 인스턴스 검증 후 트래픽을 전환하고, 오류율·응답 지연을 모니터링했다.

구체적인 설정은 [배포](docs/deploy-v2.md), [CDN](docs/deploy-v3-cdn.md), [모니터링](docs/monitoring.md)에 기록했다.

## 코드 구조

```text
apps/
  mobile/       모바일 웹
  web/          데스크톱 웹
packages/
  core/         공용 API 클라이언트·쿼리·인증·메트릭
  domain/       도메인 타입·상수·포맷 유틸
  ui/           공용 UI 컴포넌트
  tokens/       디자인 토큰
tests/          단위 테스트·E2E
infra/          모니터링 설정
docs/adr/       기술 결정과 문제 해결 기록
```

서버 컴포넌트로 초기 데이터를 조회하고, 무한 스크롤·투표 등 클라이언트 상호작용은 TanStack Query로 관리했다.
두 앱은 화면 구성을 독립적으로 유지하면서 도메인 로직·UI·디자인 토큰을 공유한다.

## 로컬 실행

Node.js 22와 pnpm 9가 필요하다.

```sh
pnpm install
cp apps/web/.env.example apps/web/.env.local
cp apps/mobile/.env.example apps/mobile/.env.local
pnpm dev
```

웹은 `http://localhost:3000`, 모바일은 `http://localhost:3001`에서 실행한다.
데이터 기능에는 별도로 실행한 백엔드가 필요하며, 각 `.env.local`의 `API_BASE_URL`을 해당 주소로 설정한다.
OAuth 로그인은 별도의 제공자 설정이 필요하다.

```sh
pnpm lint
pnpm check-types
pnpm test:unit
pnpm build
```

서비스 종료에 따라 모든 브랜치의 GitHub Actions를 비활성화하고 CI·배포·E2E 워크플로우와
Dependabot 정기 업데이트 설정을 제거했다. 테스트 코드는 보존했으며, 대상 환경이 가동 중일 때
[로컬에서 실행](tests/e2e/README.md)할 수 있다.
