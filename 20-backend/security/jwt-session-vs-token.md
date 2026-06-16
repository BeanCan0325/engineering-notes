---
created: 2026-06-05
source: TFTgogo concept note
tags:
  - backend
  - auth
  - JWT
  - security
---

# JWT session vs token basics

## 한 줄 이해

세션 방식과 JWT 방식은 "입장권을 어디에서 확인하느냐"가 다르다.

- 세션 방식: 서버가 입장권 정보를 들고 있고, 사용자는 세션 ID를 제시한다.
- JWT 방식: 사용자가 제시한 토큰 자체를 검증해서 인증 여부를 판단한다.

## JWT 방식의 장점

JWT는 사용자가 토큰을 제시했을 때 서버가 토큰 자체를 검증할 수 있다.
그래서 매 요청마다 세션 저장소를 조회하지 않아도 되는 구조를 만들 수 있다.

```text
client -> Authorization: Bearer accessToken -> server verifies JWT
```

## 보안 이슈

JWT는 편하지만, 아래 지점을 조심해야 한다.

### 1. alg none 공격

JWT 헤더의 알고리즘 처리 방식이 잘못되어 있으면 서명을 검증하지 않는 취약한 상태가 될 수 있다.
라이브러리의 안전한 기본값을 쓰고, 허용할 알고리즘을 명확히 해야 한다.

### 2. 디코딩이 쉽다

JWT payload는 암호화가 아니라 인코딩에 가깝다.
누구나 열어볼 수 있으므로 민감한 사용자 정보를 그대로 넣으면 안 된다.

넣지 말아야 할 예:

```text
password
resident registration number
secret personal data
```

### 3. secret key를 대충 쓰면 안 된다

서명 키가 짧거나 예측 가능하면 토큰 위조 위험이 커진다.

대안:

- 충분히 긴 랜덤 secret key 사용
- 환경변수나 secret manager로 관리
- 필요하면 private key / public key 방식 검토

### 4. 토큰 탈취 후 회수가 어렵다

JWT는 서버가 매번 저장소를 조회하지 않아도 되는 장점이 있지만,
그만큼 이미 발급된 토큰을 즉시 무효화하기 어렵다.

대응 방법:

- access token 유효기간을 짧게 둔다.
- refresh token을 별도로 설계한다.
- 필요하면 token blacklist를 둔다.

단, blacklist를 운영하면 매 요청마다 저장소 확인이 필요해져서 JWT의 장점 일부가 줄어든다.

## 지금 이해한 결론

JWT는 "서버 조회 없이 인증 정보를 검증할 수 있는 토큰"이지만,
그 자체가 안전을 보장하지는 않는다.

안전한 JWT 인증을 위해서는 아래가 같이 필요하다.

- 민감정보를 payload에 넣지 않기
- 충분히 안전한 서명 키 관리
- 짧은 access token 유효기간
- refresh token 또는 재발급 정책
- 탈취/정지 상황에 대한 회수 전략
