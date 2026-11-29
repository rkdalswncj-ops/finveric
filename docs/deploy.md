# 배포

2026-11-12 · 배포 정보의 기준 문서다. 다른 문서는 이 문서를 링크한다.

## 구성

| 대상 | 위치 | 설명 |
| --- | --- | --- |
| 웹 | Vercel `/`, `/client/`, `/channel/`, `/auditor/` | 진입 화면, 판매사 콘솔, 증권사 앱 예시, 감독기관 화면. Vite 앱 하나의 페이지 네 개다 |
| API | Vercel 함수 `/api` | Fastify 앱 하나를 함수 하나로 실행한다 |
| 판매 기록 | Upstash Redis | 여러 함수 인스턴스가 같은 기록과 잠금을 쓴다 |
| 원장 | Sepolia | 컨트랙트 2개. 누구나 같은 원장을 조회한다 |

웹과 API를 같은 도메인에 둔다. 그래서 CORS 설정과 API 주소 환경 변수가 필요 없다. 맥미니나 다른 상시 서버는 필요 없다. 결정 이유는 [ADR 0002](adr/0002-vercel-functions-and-upstash.md)와 [ADR 0003](adr/0003-sepolia-ledger.md)에 있다.

로컬 개발은 그대로다. `npm run dev`는 Anvil, API, 웹(5173)을 실행한다. 로컬 API는 판매 기록을 `.local/`의 파일에 쓴다.

## 현재 상태

- 공개 시연은 Vercel, Upstash Redis, Sepolia를 쓴다.
- Sepolia 원장의 [공개 배포 설정](../deploy/sepolia/deployment.json)과 증명 파일은 `deploy/sepolia/`에 있다.

## Sepolia 계약과 재현

체인 ID는 11155111이다. Etherscan 계약 탭에서는 두 계약의 소스 인증이 표시되지 않는다. 배포 소스, 설정과 아래 거래로 코드를 대조할 수 있다.

| 계약 | 주소 | 소스와 배포 거래 |
| --- | --- | --- |
| FundLedger | [`0x2911aac787a7a4bfabcfd50be30a888591850258`](https://sepolia.etherscan.io/address/0x2911aac787a7a4bfabcfd50be30a888591850258#code) | [원장 소스](../contracts/src/FundLedger.sol) · [배포 거래](https://sepolia.etherscan.io/tx/0x8bc83ad50a5a44b083325c392eb22e0a6d6a6a60646de0bcb421d76dd413cfec) |
| Groth16Verifier | [`0x18dd12f1d5ce7de67b5290c0bde735cb5d6c593f`](https://sepolia.etherscan.io/address/0x18dd12f1d5ce7de67b5290c0bde735cb5d6c593f#code) | [소스 생성용 배포 증명 키](../deploy/sepolia/suitability.zkey) · [배포 거래](https://sepolia.etherscan.io/tx/0xc7a6f328b85296e6a5a86213192de82af429596ea8adfc0f6dbd529989a9e751) |

별도 체크아웃에서 배포본으로 Verifier 소스를 생성한다. [Foundry 설정](../foundry.toml)은 Solidity 0.8.30, 최적화 200회, via IR을 쓴다.

```bash
npm ci
npx --no-install snarkjs zkey export solidityverifier deploy/sepolia/suitability.zkey contracts/src/Groth16Verifier.sol
npm run contracts:build
```

1. 로컬 빌드 산출물의 생성 바이트코드를 증명 계약의 배포 거래 입력과 비교한다.
2. 원장 산출물에는 Verifier 주소, 판매사·승인·고객·인프라 주소, 숙려 시간 순으로 생성자 인자를 ABI 인코딩해 붙인다. 값은 공개 배포 설정, 순서는 [배포 코드](../scripts/deploy.ts)를 따른다. 결과를 원장 배포 거래 입력과 비교한다.
3. Sepolia RPC로 읽은 두 계약의 바이트코드에 Keccak-256을 적용한다. 결과를 공개 배포 설정의 `ledgerCodeHash`, `verifierCodeHash`와 각각 비교한다.

실행 결과는 [제출 전 통합 검증](qa/2026-11-29.md#제출-전-통합-검증)에 있다.

## 배포 순서

### 1. Sepolia 원장

```bash
npm run sepolia:prepare
```

`.env.sepolia`가 있으면 기존 키를 유지한다. 출력된 배포 주소에 faucet에서 약 0.03 Sepolia ETH를 받는다. 배포 스크립트가 잔액 0.025 ETH 이상을 확인한다. 배포 뒤 역할 지갑에 테스트 ETH를 보낸다. 판매사는 진단마다 거래를 보내므로 0.006 ETH, 나머지 역할(관리자 승인, 고객, 인프라)은 0.003 ETH씩 받는다. 기존 `.env.sepolia`에 빠진 역할 키가 있으면 `sepolia:prepare`가 더한다.

```bash
npm run contracts:build
npm run deploy:sepolia
npm run release:sepolia
```

`release:sepolia`는 `deploy/sepolia/`에 배포본을 만든다. 배포본은 공개 배포 설정, 증명 키(zkey), 회로 WASM이다. 증명 키 지문이 배포한 Verifier와 다르면 만들지 않는다. `main`에서 Vercel 빌드를 재현할 수 있도록 `deploy/sepolia/`를 커밋한다. 증명 키는 증명 생성에 쓰는 공개 파일이다. 개인키와 고객 원본은 넣지 않는다.

### 2. Vercel 프로젝트

현재 공개 시연은 `main`을 체크아웃한 뒤 Vercel CLI로 배포한다. CLI에서 Vercel 프로젝트를 연결하고 아래 명령을 실행한다.

```bash
vercel build --prod
vercel deploy --prebuilt --prod
```

빌드 설정은 `vercel.json`이 정한다. 설치는 `npm ci`를 쓴다. Node.js 버전은 22.x를 쓴다.

`build:vercel`은 웹 페이지 네 개를 빌드한다. 이어서 `.vercel/output`을 [Build Output API v3](https://vercel.com/docs/build-output-api) 형식으로 만든다. API는 esbuild로 한 파일에 묶는다. 증명 키, WASM, 배포 설정을 함수 디렉터리에 함께 넣는다. 배포본이 없거나 증명 키가 다르면 빌드를 멈춘다.

### 3. Upstash Redis

Vercel Marketplace에서 Upstash Redis를 프로젝트에 연결한다. API는 아래 이름 중 하나를 읽는다.

- `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`
- `KV_REST_API_URL`, `KV_REST_API_TOKEN`

Vercel에서 이 값이 없으면 API가 시작을 거절한다. 함수의 파일은 다음 호출까지 남는다는 보장이 없기 때문이다.

### 4. 환경 변수

Production과 Preview에 같은 값을 넣는다.

| 이름 | 값 |
| --- | --- |
| `NETWORK` | `sepolia` |
| `RPC_URL` | Sepolia RPC 주소. 없으면 `https://ethereum-sepolia-rpc.publicnode.com`을 쓴다 |
| `FINVERIC_PUBLIC_CHANNEL` | 공개 시연에서는 `1`. 증권사 앱 예시는 브라우저 탭마다 가입 세션을 만든다 |
| `DEMO_TOKEN` | 선택. 공개 시연에서는 비워 둔다. 콘솔에 접근 코드를 적용하려면 32자 이상으로 정한다 |
| `DEPLOYER_PRIVATE_KEY` 외 역할 키 4개 | `.env.sepolia`의 값. `SELLER`, `APPROVER`, `CUSTOMER`, `INFRASTRUCTURE` |
| `CUSTOMER_REF_SECRET` | 선택. 고객 가명 ID를 만드는 비밀값(0x로 시작하는 hex). 없으면 판매사 키에서 만든다 |

`DEMO_TOKEN`을 넣지 않으면 누구나 API로 원장 거래를 보낼 수 있다. 거래마다 역할 지갑의 테스트 ETH와 Vercel·Upstash 무료 한도를 쓴다. 잔액이 줄면 다시 채운다.

개인키는 직접 입력한다. 채팅이나 저장소에 올리지 않는다. Vercel CLI를 쓰면 값을 화면에 출력하지 않고 넣을 수 있다.

```bash
for role in DEPLOYER SELLER APPROVER CUSTOMER INFRASTRUCTURE; do
  key="${role}_PRIVATE_KEY"
  for target in production preview; do
    grep "^${key}=" .env.sepolia | cut -d= -f2- | vercel env add "$key" "$target"
  done
done
```

`NETWORK=sepolia`도 같은 방법으로 넣는다. `WEB_ORIGIN`은 웹을 다른 도메인에 둘 때만 쓴다. 쉼표로 여러 출처를 지정한다.

공개 시연에서는 판매사 콘솔과 감독기관 화면을 접근 코드 없이 연다. 증권사 앱 예시는 세션별로 자기 고객의 진단과 가입을 관리한다. 진단 답변 원본은 해당 가입 세션에서 내려받는다. 감독기관은 공개 원장과 증명서를 대조하며, 원본 파일을 전달받으면 함께 대조할 수 있다.

### 5. 배포 뒤 확인

1. `/api/health`가 200, `ok: true`, 체인 ID 11155111을 돌려준다. `checks`의 `rpc`, `ledger`, `store`가 모두 `ok: true`여야 한다. 하나라도 실패하면 503과 실패 이유를 돌려준다.
2. 판매사 콘솔(`/client/`)을 연다. 상품 관리에서 상품과 진단 기준을 등록한다.
3. 증권사 앱 예시(`/channel/`)에서 가입 한 건을 끝까지 진행한다.
4. 감독기관 화면(`/auditor/`)에서 같은 판매 ID를 두 경로로 검증한다. 증권사 앱 예시의 기록 확인에서도 `일치`를 확인한다.
5. `/api/docs`가 접근 코드 없이 열리고 API 목록을 보여 준다.

## 동작 방식

- **저장.** 판매 기록은 Redis의 JSON 문서 하나다. 키는 `finveric:<체인 ID>:<원장 주소>`로 시작한다.
- **잠금.** 기록을 바꾸는 요청은 Redis 잠금을 잡는다. 최신 기록을 읽은 뒤 실행한다. 잠금은 310초 뒤 만료된다. 함수 최대 실행 시간 300초보다 길다. 다른 요청이 잠금을 잡고 있으면 최대 120초 기다린다.
- **저장 조건.** 잠금 소유자만 기록을 쓴다. 잠금이 만료된 뒤에는 쓰기를 거절한다.
- **조회.** 조회 요청은 잠금 없이 최신 기록을 읽는다. 조회 중 영수증 대조 결과는 저장하지 않는다.
- **시작 검사.** 인스턴스마다 처음 한 번 원장 버전, 증명 키 지문, 체인 ID, 원장 코드를 검사한다. 중단된 기록 복구는 잠금 안에서만 한다.

## 한도

| 항목 | 한도 | 출처 |
| --- | --- | --- |
| Vercel 함수 실행 시간 | 최대 300초 | [Vercel 함수 한도](https://vercel.com/docs/functions/limitations) |
| Vercel 함수 메모리·CPU | 2 GB / 1 vCPU | 같은 문서 |
| Vercel 월 Active CPU | 4시간 | [Hobby 플랜](https://vercel.com/docs/plans/hobby) |
| Vercel 사용 조건 | 비상업적 개인 사용만 허용 | [공정 사용 지침](https://vercel.com/docs/limits/fair-use-guidelines) |
| Upstash 무료 | 월 50만 명령, 데이터 250 MB, 요청 10 MB | [Upstash 요금](https://upstash.com/pricing/redis) |

Sepolia 블록은 약 12초마다 생긴다. 가입 확정 요청은 영수증을 기다리므로 수십 초 걸릴 수 있다.

## 아직 확인하지 않은 것

- Git으로 시작한 Vercel 빌드가 `.vercel/output`을 그대로 쓰는지. 프레임워크 어댑터가 쓰는 방식이지만 첫 배포에서 확인한다.
- Vercel이 함수에 넘기는 요청 주소의 형태. 두 형태(`/api/sales`, `/api?__path=sales`)를 모두 처리한다.
- Marketplace 연결이 넣는 Upstash 환경 변수 이름.
- 1 vCPU에서 증명 생성 시간. 로컬 M 시리즈에서는 약 0.6초였다.
