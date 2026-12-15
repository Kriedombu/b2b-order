# B2B 주문 · 견적 시스템

도매 회사의 거래처가 **거래처별 가격으로 주문하거나 견적을 요청**하고, 담당자가 **승인 · 견적 회신 · 출고 · 입금 확인**을 처리하는 서비스입니다.

Next.js 16 · React 19 · TypeScript · Hono · PostgreSQL 18 · OpenAPI 3.1

**[사용자 웹 데모](https://b2b-demo-web.vercel.app)** · **[어드민 데모](https://b2b-demo-admin.vercel.app)** · 코드: [사용자 웹](https://github.com/Kriedombu/b2b-order-web) · [어드민](https://github.com/Kriedombu/b2b-order-admin) · [백엔드](https://github.com/Kriedombu/b2b-order-backend)

> 포트폴리오로 만든 프로젝트입니다. 「대런패키징」은 가상 회사이고 거래처 · 상품 · 가격은 모두 지어낸 것입니다.

## 무엇을 하는 서비스인가

도매 거래는 거래처마다 가격이 다르고, 수량이 크면 견적을 받아 주문합니다. 이 서비스는 그 과정을 전화 · 메일 대신 웹에서 처리하게 합니다.

| 누가 | 어디서 | 무엇을 |
| --- | --- | --- |
| 거래처(구매 담당자) | 사용자 웹 | 가입 신청, 상품 찾기, 주문, 견적 요청, 결제, 배송 확인, 취소 · 반품 요청 |
| 담당자(최고 관리자 · 운영자) | 어드민 웹 | 가입 승인, 거래처 가격, 상품, 견적 회신, 출고, 입금 확인, 환불, 통계 |

- **거래처별 가격** — 로그인한 거래처의 공급가 · 할인율이 적용된 가격만 보입니다.
- **견적에서 주문으로** — 받은 견적서를 그 가격 그대로 주문으로 바꿉니다.
- **결제 두 가지** — 무통장 입금(담당자가 입금 확인)과 카드(토스페이먼츠 테스트 키).
- **가입 승인** — 사업자등록증을 올려 신청하고, 담당자가 승인해야 가격이 보입니다.
- **일괄 등록** — 상품 · 공급가 · 주문 상태를 CSV로 올리고, 미리 본 뒤 반영합니다.

## 써 보기

| | 주소 | 들어가는 법 | 먼저 볼 것 |
| --- | --- | --- | --- |
| 사용자 웹 | https://b2b-demo-web.vercel.app | 로그인 화면의 「체험 계정으로 로그인」 | 상품 상세의 「우리 회사 가격」 → 장바구니 → 주문서 |
| 어드민 | https://b2b-demo-admin.vercel.app | 로그인 화면의 「체험 계정으로 로그인」 | 대시보드의 「처리할 일」 → 주문 목록 → 입금 확인 |

- 매시 정각에 데이터가 처음 모습으로 돌아갑니다. 무엇이든 눌러 보셔도 됩니다.
- 카드 결제는 테스트 키라 실제 돈이 오가지 않습니다. 메일도 보내지 않습니다.
- 두 데모는 같은 백엔드와 데이터베이스를 씁니다. 처음 열 때는 몇 초 걸릴 수 있습니다(무료 등급).

## 화면

화면은 모두 위 데모에서 체험 계정으로 찍은 것입니다.

### 사용자 웹

| | |
| --- | --- |
| ![상품 목록](docs/screenshots/web-products.png) 상품 목록 — 검색 · 분류 · 거래처 가격 | ![상품 상세](docs/screenshots/web-product.png) 상품 상세 — 우리 회사 가격 · 묶음 수량 |
| ![견적함](docs/screenshots/web-quote.png) 견적함 — 담아 둔 품목으로 견적 요청 | ![주문서](docs/screenshots/web-checkout.png) 주문서 — 배송지 · 결제 수단 · 합계 |

### 어드민

| | |
| --- | --- |
| ![대시보드](docs/screenshots/admin-dashboard.png) 대시보드 — 처리할 일 · 매출 | ![거래처](docs/screenshots/admin-accounts.png) 거래처 · 가격 — 등급 · 할인율 · 상품별 공급가 |
| ![주문](docs/screenshots/admin-orders.png) 주문 · 배송 — 상태 · 결제 수단 필터 | ![결제](docs/screenshots/admin-payments.png) 결제 · 입금 — 입금 확인 |

## 업무 흐름

```mermaid
flowchart LR
  signup[가입 신청] --> approve[담당자 승인]
  approve --> browse[상품 찾기<br/>거래처 가격]
  browse --> order[주문]
  browse --> quote[견적 요청]
  quote --> offer[담당자 견적 회신]
  offer --> order
  order --> pay{결제}
  pay -- 무통장 --> confirm[담당자 입금 확인]
  pay -- 카드 --> paid[결제 완료]
  confirm --> paid
  paid --> prep[출고 준비]
  prep --> ship[출고 · 송장]
  paid -.-> cancel[취소 요청 → 환불]
  prep -.-> cancel
  ship -.-> ret[반품 요청 → 환불]
```

주문은 아홉 상태, 견적은 여섯 상태, 결제는 여섯 상태를 가집니다. 상태 이름과 넘어가는 조건은 API 계약에 적혀 있고 세 레포가 같은 값을 씁니다.

## 구조

```mermaid
flowchart LR
  dealer([거래처]) --> web[b2b-order-web<br/>사용자 웹 · Next.js]
  staff([담당자]) --> admin[b2b-order-admin<br/>어드민 웹 · Next.js]
  web -- "같은 출처 /api → proxy" --> api[b2b-order-backend<br/>Hono API]
  admin -- "같은 출처 /api → proxy" --> api
  api --> db[(PostgreSQL)]
  contract{{contract/openapi.yaml<br/>계약 원본 · 연산 156}}
  api --- contract
  contract -. "바이트 사본 · 검사" .-> web
  contract -. "바이트 사본 · 검사" .-> admin
```

| 레포 | 역할 | 여기서 볼 것 |
| --- | --- | --- |
| [b2b-order-web](https://github.com/Kriedombu/b2b-order-web) | 거래처가 쓰는 사용자 웹 | 가입부터 주문 · 견적 · 결제까지의 업무 흐름과 화면 |
| [b2b-order-admin](https://github.com/Kriedombu/b2b-order-admin) | 담당자가 쓰는 어드민 웹 | 상태가 많은 업무의 관리 화면과 역할별 권한 |
| [b2b-order-backend](https://github.com/Kriedombu/b2b-order-backend) | API 서버 · 데이터베이스 | 동시 요청에도 깨지지 않는 데이터, 계약 원본, 운영 문서 |

브라우저는 자기 사이트의 `/api`만 부릅니다. 웹 서버가 요청을 백엔드로 넘기며 공유 비밀 머리글을 싣고, 백엔드 주소는 브라우저에 드러나지 않습니다.

화면 66개(사용자 웹 33 · 어드민 33) · API 연산 156개 · 테이블 35개 · 백엔드 테스트 386개

## 설계 사례

### 1. 세 레포의 API가 어긋나지 않게

- **문제** 사용자 웹 · 어드민 · 백엔드가 경로와 필드, 거절 코드를 각자 적으면 조용히 어긋납니다.
- **결정** 계약 원본은 백엔드의 OpenAPI 파일 하나입니다. 두 웹은 바이트까지 같은 사본을 쓰고 손으로 고치지 않습니다.
- **구현** 두 웹의 타입은 계약에서 생성합니다. 화면이 새 연산을 먼저 필요로 하면 웹이 초안 표시 파일을 두고, 백엔드가 그대로 받으면 표시를 지웁니다.
- **확인** 생성한 타입이 커밋된 것과 같은지 두 웹의 CI가 푸시마다 대조합니다(`check:contract`).
- [ADR — 계약 원본은 하나](https://github.com/Kriedombu/b2b-order-backend/blob/main/docs/adr/0005-single-openapi-contract.md)

### 2. 주문 단추를 두 번 눌러도 주문은 하나

- **문제** 응답이 늦어 다시 누르거나 네트워크가 다시 보내면 같은 주문이 두 번 들어갑니다.
- **결정** 명령마다 `Idempotency-Key`를 받고, 그 기록을 명령과 같은 트랜잭션에 씁니다.
- **구현** 키를 먼저 넣고(이미 있으면 앞 요청이 끝날 때까지 기다림) 같은 트랜잭션에서 명령을 실행해 응답을 그 줄에 적습니다. 같은 키가 다시 오면 저장한 응답을 그대로, 본문이 다르면 422를 돌려줍니다.
- **확인** 같은 키로 동시에 두 번 주문을 보내 주문이 하나이고 두 응답이 글자까지 같은지 보는 테스트가 있습니다(`test/orders.test.ts`).
- [ADR — 재전송 기록을 명령과 한 트랜잭션에](https://github.com/Kriedombu/b2b-order-backend/blob/main/docs/adr/0002-idempotency-key-in-command-transaction.md)

### 3. 동시에 주문해도 재고가 음수가 되지 않게

- **문제** 값을 읽어 검사한 뒤 쓰는 방식은 동시에 온 두 요청이 둘 다 통과합니다.
- **결정** 지켜야 할 규칙은 데이터베이스가 지킵니다. 앱의 검사는 알맞은 거절 문구를 고르기 위한 것입니다.
- **구현** 행 잠금(여러 줄은 id 순으로 잠가 교착을 피함), CHECK 제약 51개, 「견적 하나에 주문 하나」 같은 부분 고유 색인 8개, 주기 작업의 권고 잠금.
- **확인** 재고 3에 2개짜리 주문 둘을 동시에 넣기를 열 번 되풀이해 언제나 하나만 성공하는지, 입금 확인을 동시에 두 번 눌러 결제 이력이 한 줄인지 보는 테스트가 있습니다. CI는 이 테스트를 PostgreSQL 18과 17에서 돌립니다.
- [ADR — 동시성은 DB가 지킨다](https://github.com/Kriedombu/b2b-order-backend/blob/main/docs/adr/0001-concurrency-guarded-by-database.md)

### 4. 로그인과 권한

- **문제** 거래처와 담당자가 다른 사이트를 쓰고, 담당자도 역할에 따라 할 수 있는 일이 다릅니다.
- **결정** 세션은 HttpOnly 쿠키, 비밀번호는 scrypt 해시입니다. 담당자 권한 일곱 가지는 한 함수가 판정합니다.
- **구현** 어드민의 메뉴 · 화면 · 목 API가 같은 판정(`lib/platform.ts`의 `can()`)을 씁니다. 백엔드는 웹 서버가 실어 보낸 공유 비밀이 있는 요청만 받습니다.
- **확인** 운영자가 관리자 계정 · 감사 기록 · 개인정보 내려받기를 부르면 403인지, 비밀번호를 다섯 번 틀리면 맞는 비밀번호도 429인지 보는 테스트가 있습니다(`test/admin.test.ts`).

### 5. 백엔드 없이도, 백엔드에 붙여도 같은 화면

- **문제** 화면을 백엔드보다 먼저 만들어야 했고, 붙인 뒤에는 정말 백엔드가 답한 것인지 알아야 했습니다.
- **결정** 같은 계약을 따르는 목 API를 웹 안에 두고, 실행 때 환경 변수 하나(`API_BACKEND_URL`)로 백엔드에 붙입니다.
- **구현** 백엔드 모드에서 목 코드에 닿으면 기록하고 오류를 던집니다. 목이 조용히 대신 답하는 일이 없습니다.
- **확인** 한 경로를 일부러 백엔드로 넘기지 않게 바꿔 검사가 실패하는지 봤고, 처음 만든 장치가 이를 놓쳐 입구 전체로 넓혔습니다. 그 경위가 ADR에 있습니다.
- [ADR — 백엔드 모드에서는 목에 닿는 호출을 막고 센다](https://github.com/Kriedombu/b2b-order-web/blob/main/docs/adr/0004-mock-guard-in-backend-mode.md)

### 6. 백업은 복구해 봐야 백업

- **문제** 백업 명령을 적어 두는 것만으로는 복구가 되는지 알 수 없습니다.
- **결정** 복구를 실제로 해 보고 그 기록을 남깁니다.
- **구현** 덤프를 빈 데이터베이스에 복원하고 테이블마다 행 수를 대조하는 명령(`pnpm db:restore-drill`).
- **확인** 복구 실연 기록이 네 건 있습니다. 그 가운데 한 건은 실패 기록입니다. 데모 데이터베이스의 덤프가 일반 PostgreSQL에 복원되지 않았고, 원인을 찾아 고친 뒤 다시 해서 36개 테이블의 행 수가 같음을 확인했습니다.
- [문서 — 백업 · 복구 실연](https://github.com/Kriedombu/b2b-order-backend/blob/main/docs/운영-백업.md)

## 품질 확인

### CI가 푸시마다 돌리는 것

| 레포 | 검사 |
| --- | --- |
| 사용자 웹 · 어드민 | 타입 · 린트 · 서식 · 계약 타입 대조 · 의존성 감사 · 빌드 · 응답 머리글(CSP) |
| 백엔드 | PostgreSQL 18과 17에서 마이그레이션 · 테스트, 타입 · 린트 · 서식 · 의존성 감사 |

실행 결과는 각 레포의 Actions 탭에 있습니다.

### 로컬 게이트에서만 도는 것

화면 흐름 테스트(크롬 · 파이어폭스 · 웹킷), 접근성(axe · WCAG 2.2 AA), 320px 넘침, 실제 백엔드에 붙인 계약 응답 대조. CI에는 없고 각 레포에서 `pnpm gate`로 돌립니다.

## 만들지 않은 것

범위를 정해 두고 만들지 않은 것입니다.

| 없는 것 | 대신 |
| --- | --- |
| ERP · 택배사 시스템 연동 | 송장번호와 택배사를 담당자가 입력 |
| 가상계좌 · 자동 입금 확인 | 담당자가 계좌 내역을 보고 입금 확인 |
| 후불 · 외상 한도 | 주문마다 결제 |
| 전자세금계산서 발행 | 발행용 정보만 받음 |
| 품목 일부 취소 · 교환 | 주문 전체 단위 · 반품 뒤 재주문 |
| 라이브 결제 | 토스페이먼츠 테스트 키 |

전체 목록은 [범위 밖 목록](https://github.com/Kriedombu/b2b-order-backend/blob/main/docs/operations/범위-밖.md)에 있습니다.

## 레포와 문서

실행 방법 · 폴더 구조 · 검사 명령은 각 레포의 README에 있습니다.

| 무엇 | 어디 |
| --- | --- |
| 사용자 웹 | [b2b-order-web](https://github.com/Kriedombu/b2b-order-web) |
| 어드민 웹 | [b2b-order-admin](https://github.com/Kriedombu/b2b-order-admin) |
| 백엔드 | [b2b-order-backend](https://github.com/Kriedombu/b2b-order-backend) |
| API 계약 | [contract/openapi.yaml](https://github.com/Kriedombu/b2b-order-backend/blob/main/contract/openapi.yaml) |
| 설계 결정(ADR) | [백엔드](https://github.com/Kriedombu/b2b-order-backend/tree/main/docs/adr) · [사용자 웹](https://github.com/Kriedombu/b2b-order-web/tree/main/docs/adr) · [어드민](https://github.com/Kriedombu/b2b-order-admin/tree/main/docs/adr) |
| 배포 · 운영 | [백엔드 운영 문서](https://github.com/Kriedombu/b2b-order-backend/tree/main/docs/operations) · [데모 구조](https://github.com/Kriedombu/b2b-order-backend/blob/main/docs/데모-배포.md) |
