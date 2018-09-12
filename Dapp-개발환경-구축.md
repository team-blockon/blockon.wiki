# 1. Metamask-Ganache 연동
Ganache에 직접 붙을 수도 있지만, 계정 전환의 편의를 위해 Metamask에서 RPC로 연결

Metamask 네트워크에 커스텀 RPC 추가
http://localhost:7545

Ganache에서 사용할 account의 프라이빗 키를 복사한 후 Metamask에서 import


# 2. 컨트랙트 컴파일 및 배포

## 2-1. 컴파일

`truffle compile`

에러 발생시 build 디렉터리를 지우고 다시 시도


## 2-2. migration 파일 생성
`truffle create migration 컨트랙트명`

### migration 파일 작성
```
const 컨트랙트명 = artifacts.require('컨트랙트명');
deployer.deploy(컨트랙트명, arg1, arg2, ...);
```


## 2-3. 컨트랙트 배포
`truffle migrate`로 Ganache에 컨트랙트 배포

컨트랙트 재배포는 `truffle migrate --reset`

### 컨트랙트 인스턴스 생성
배포된 컨트랙트 주소를 확인하고, web3 코드 상에 하드코딩

```
web3.eth.contract(ABI 파일).at(컨트랙트 주소);
```