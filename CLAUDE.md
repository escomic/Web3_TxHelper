# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

**Web3 Transaction Helper**는 단일 파일(`index.html`)로 구성된 브라우저 기반 이더리움 개발 유틸리티입니다. 빌드 시스템, 패키지 매니저, 서버가 필요 없으며 `index.html`을 브라우저에서 바로 열어 사용합니다.

## 실행 방법

```bash
# 브라우저에서 직접 열기 (macOS)
open index.html

# CORS 문제가 발생하는 RPC 엔드포인트 사용 시 로컬 HTTP 서버로 실행
python3 -m http.server 8080
# 이후 http://localhost:8080 접속
```

## 아키텍처

모든 코드는 `index.html` 단일 파일 안에 인라인 CSS와 JavaScript로 구성됩니다. 외부 로컬 의존성은 없으며, CDN을 통해 **web3.js v4**만 로드합니다.

**외부 런타임 의존성:**
- `https://cdn.jsdelivr.net/npm/web3@4/dist/web3.min.js`
- `https://raw.githubusercontent.com/ethereum-lists/chains/master/_data/chains/eip155-{chainId}.json` (네이티브 토큰 심볼 조회)

**전역 상태:**
- `web3` — `Web3` 인스턴스 (노드 연결 후 설정)
- `wallet` — `{ address, privateKey }` 객체 (개인키 입력 후 설정)
- `abiEncoderTargetField` — ABI 인코더 결과 저장 위치 (기본값: `callData`)

**네트워크 프리셋 (하드코딩):**
- WEMIX Mainnet — chainId 1111
- WEMIX Testnet — chainId 1112
- StableNet Testnet — chainId 8283


## 섹션별 구조

### 1. 개인키 / 지갑 주소
- `deriveAddress()` — `Web3().eth.accounts.privateKeyToAccount(pk)` 로 개인키 → 주소 변환
  - 변환 후 5번 섹션 `signFrom` 필드에 자동 입력

### 2. 노드 연결 / 잔고 확인
- `connectNode()` — RPC 엔드포인트 연결, 체인 ID 검증, 블록/가스 정보 표시
  - `Promise.race` + 20초 타임아웃 적용 (응답 없는 RPC 대응)
  - `wrapProviderWithLogging()` 로 모든 RPC 호출 콘솔 로깅
- `checkBalance()` — 연결된 노드에서 지갑 잔고 조회
- `fetchNativeSymbol()` — ethereum-lists GitHub에서 네이티브 토큰 심볼 조회

### 3. ERC20 토큰 잔고
- `checkTokenBalance()` — 토큰 컨트랙트 주소 입력 후 `balanceOf` 호출
  - `web3.eth.Contract`로 `balanceOf`, `symbol`, `decimals`, `name` 동시 조회
  - `decimals` 기반 BigInt 연산으로 정확한 잔고 표시

### 4. eth_call
- `doEthCall()` — `to`, `data`, `from`, `value`, `gas`, block tag 파라미터를 직접 입력해 `web3.eth.call` 실행
- **Data 생성 버튼** → BottomSheet(ABI 인코더) 오픈 (섹션 4 `callData` 필드에 결과 저장)

### 5. 트랜잭션 정보
- **입력 필드:**
  - `From` (발신자 주소) — readonly, 1번 섹션에서 자동 입력
  - `To` (수신 주소) — 필수
  - `Data` (calldata hex) — 선택, ABI 인코더로 생성 가능 (섹션 5 `signData` 필드에 결과 저장)
  - `Value` — wei 단위 (선택)
  - `maxFeePerGas`, `maxPriorityFeePerGas` — Wei 단위 입력
    - **"노드 조회" 버튼** → `fetchGasFees()` 호출:
      - `eth_feeHistory` + `eth_maxPriorityFeePerGas` 사용
      - `maxFeePerGas` = `baseFeePerGas + maxPriorityFeePerGas`
  - `Nonce` — **"자동 조회" 버튼** → `fillNonce()` (pending 기준)
  - `Chain ID` — **"자동 입력" 버튼** → `fillChainId()` (2번 섹션에서 연결된 체인 ID)
  - `Gas Limit` (선택) — **"예상 가스비 조회" 버튼** → `estimateGas()` 호출
    - `eth_estimateGas` 사용, To/From/Data/Value/maxFeePerGas/maxPriorityFeePerGas/Nonce/ChainId 포함
    - 결과를 Gas Limit에 자동 입력
    - Gas Limit 입력 시 "트랜잭션 서명" 버튼 활성화

- **기능:**
  - `signTx()` — 개인키로 EIP-1559 트랜잭션 서명 (`web3.eth.accounts.signTransaction`)
  - `sendSignedTx()` — 서명된 트랜잭션을 `eth_sendRawTransaction`으로 전송

- **출력 (서명 결과):**
  - `Signed Raw Transaction` (복사 가능)
  - `Transaction Hash` (복사 가능)
  - `v`, `r`, `s`
  - **"트랜잭션 전송" 버튼** 추가

**참고:** 오프라인 서명 지원 (노드 연결 없이도 서명 가능)

## BottomSheet (재사용 컴포넌트)

`openBottomSheet(title, contentKey, targetField)` / `closeBottomSheet()` 로 제어하는 범용 팝업.

- 콘텐츠는 `<template>` 태그로 정의하고 `BS_CONTENTS` 객체에 키로 등록
- 오버레이 클릭, ✕ 버튼, ESC 키로 닫기
- `targetField` 파라미터로 인코딩 결과를 저장할 필드 지정 (기본값: `callData`)
- z-index: 100 (사이드바/변환기 버튼 아래)

**현재 등록된 콘텐츠:**
- `abiEncoder` — ABI 인코더 (함수명 + Solidity 타입 Argument 입력 → calldata hex 생성)
  - `addAbiArg()` / `removeAbiArg()` 로 Argument 행 추가/삭제
  - `encodeAndApply()` — `web3.eth.abi.encodeFunctionCall` 인코딩 후 targetField에 자동 입력
  - 지원 타입: `address`, `bool`, `string`, `bytes`, `uint*`, `int*`, `bytes*`, 배열 형식 지원

## 즐겨찾기 사이드바 (우측 슬라이드 패널)

우측 상단 `⭐ 즐겨찾기` 버튼으로 토글하는 우측 슬라이드 패널 (탭 방식, z-index: 111).

- `openSidebar()` / `closeSidebar()` / `switchSidebarTab(tab)` 로 제어
- 3개 탭: EOA, CA, 개인키

### EOA 탭
- localStorage `bdt_favoriteEOAs` 키에 JSON으로 저장
- 각 EOA 카드 액션:
  - **복사** → 클립보드에 주소 복사
  - **삭제** → 즐겨찾기에서 제거

### CA 탭
- localStorage `bdt_favoriteContracts` 키에 JSON으로 저장
- 각 컨트랙트 카드 액션:
  - **복사** → 클립보드에 주소 복사
  - **삭제** → 즐겨찾기에서 제거

### 개인키 탭
- localStorage `bdt_favoritePrivateKeys` 키에 JSON으로 저장
- 각 개인키 카드 액션:
  - **사용** → 1번 섹션 `privateKey` 필드에 자동 입력, 사이드바 닫기
  - **복사** → 클립보드에 복사
  - **삭제** → 즐겨찾기에서 제거
- 개인키는 `password` 타입 input으로 입력받음 (UI에서 마스킹)

## 단위 변환기 (우측 슬라이드 패널)

우측 상단 `🔄 변환기` 버튼으로 토글하는 우측 슬라이드 패널 (z-index: 114).

- `openUnitConverter()` / `closeUnitConverter()` 로 제어
- 실시간 변환 기능

**지원하는 변환:**
- **Wei ↔ Ether** — `Web3.utils.fromWei()` / `toWei()`
- **Ether → Wei** — wei 단위로 변환
- **Gwei → Wei** — 가스비 계산용
- 각 변환값: 입력값 복사 버튼 + 출력값 복사 버튼


## 에러 처리 패턴

모든 비동기 함수의 catch 블록은 `e.code`와 `e.message`를 함께 표시:
```javascript
const code = e.code ? ` [${e.code}]` : '';
showError('nodeError', '실패 메시지' + code + ': ' + (e.message || String(e)));
```

## RPC 로깅

노드 연결 시 (`connectNode()`) 자동으로 RPC 요청/응답을 브라우저 콘솔에 기록합니다.

- `wrapProviderWithLogging(provider)` — Provider 인스턴스를 래핑하여 모든 RPC 호출 로깅
- 콘솔 출력:
  - `[RPC #N] REQUEST method` (파란색) + params 테이블
  - `[RPC #N] RESPONSE method` (녹색) + 응답 객체
  - `[RPC #N] ERROR method` (빨간색) + 에러 정보
- 각 호출에 순차 ID (callId) 부여로 요청-응답 쌍 추적 용이

## UI 언어

인터페이스는 **한국어**입니다. 레이블, 버튼 텍스트, 에러 메시지 모두 한국어로 유지해야 합니다.
