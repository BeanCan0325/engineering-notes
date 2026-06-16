---
created: 2026-06-04
project: TFTgogo
branch: feature/backend-auth
tags:
  - TFTgogo
  - backend
  - auth
  - flow
---

# TFTgogo 인증 흐름

## 표시 기준

- 🪼: docs/spec/팀 기준에서 온 내용
- 🔧: 현재 코드 구조에서 온 내용
- 🧭: 앞으로 구현할 예정 흐름

---

## 0. 지금 만드는 인증의 큰 흐름

```mermaid
flowchart LR
  A["Client / Frontend"] --> B["Auth API"]
  B --> C["MemberServiceImpl"]
  C --> D["MemberRepository"]
  D --> E["DB"]
  E --> F["Member Entity"]
  F --> C
  C --> G["JwtTokenProvider"]
  G --> C
  C --> H["AuthResponse"]
  H --> B
  B --> A
```

🪼 최종 목표는 로그인 성공 후 `accessToken`과 `user` 정보를 프론트에 내려주는 것이다.  
🔧 지금까지 `MemberServiceImpl`, `JwtTokenProvider`, `AuthResponse`는 구현 완료했다.

---

## 1. 회원가입 흐름

```mermaid
flowchart LR
  A["Client / Frontend"] --> B["POST /api/v1/auth/signup"]
  B --> C["AuthController"]
  C --> D["MemberServiceImpl.signup"]
  D --> E["MemberRepository.existsByEmail"]
  E --> F{"이미 가입된 이메일?"}
  F -->|Yes| G["BusinessException EMAIL_ALREADY_EXISTS"]
  F -->|No| H["PasswordEncoder.encode"]
  H --> I["SignupRequest.toEntity"]
  I --> J["MemberRepository.save"]
  J --> K["Member Entity"]
  K --> L["JwtTokenProvider.createAccessToken"]
  L --> M["AuthResponse accessToken + user"]
  M --> C
  C --> A
```

🪼 회원가입 API는 `/api/v1/auth/signup`이다.  
🔧 `MemberServiceImpl.signup()`은 이메일 중복 검사, 비밀번호 암호화, 회원 저장, JWT 발급을 담당한다.

---

## 2. 로그인 흐름

```mermaid
flowchart LR
  A["Client / Frontend"] --> B["POST /api/v1/auth/login"]
  B --> C["AuthController"]
  C --> D["MemberServiceImpl.login"]
  D --> E["MemberRepository.findByEmail"]
  E --> F{"회원 존재?"}
  F -->|No| G["BusinessException MEMBER_NOT_FOUND"]
  F -->|Yes| H["PasswordEncoder.matches"]
  H --> I{"비밀번호 일치?"}
  I -->|No| J["BusinessException INVALID_PASSWORD"]
  I -->|Yes| K["JwtTokenProvider.createAccessToken"]
  K --> L["AuthResponse accessToken + user"]
  L --> C
  C --> A
```

🪼 로그인 API는 `/api/v1/auth/login`이다.  
🔧 로그인도 최종적으로는 회원가입과 똑같이 `AuthResponse`를 반환한다.

---

## 3. JWT 발급 흐름

```mermaid
flowchart LR
  A["MemberServiceImpl"] --> B["member.getUserId"]
  B --> C["JwtTokenProvider.createAccessToken userId"]
  C --> D["JWT subject = userId"]
  D --> E["issuedAt"]
  D --> F["expiration"]
  D --> G["signWith secret"]
  E --> H["accessToken"]
  F --> H
  G --> H
  H --> I["AuthResponse"]
```

🔧 `JwtTokenProvider`는 `Member` 객체를 직접 알지 않는다.  
🔧 `MemberServiceImpl`이 `member.getUserId()`를 꺼내서 `JwtTokenProvider`에 넘긴다.

---

## 4. JWT 인증 요청 흐름

```mermaid
flowchart LR
  A["Client / Frontend"] --> B["Authorization: Bearer accessToken"]
  B --> C["Spring Security Filter Chain"]
  C --> D["JwtAuthenticationFilter"]
  D --> E["resolveToken"]
  E --> F{"Bearer token 있음?"}
  F -->|No| G["그냥 다음 필터로 이동"]
  F -->|Yes| H["JwtTokenProvider.getUserIdIfValid"]
  H --> I{"userId 추출 성공?"}
  I -->|No| G
  I -->|Yes| K["UsernamePasswordAuthenticationToken"]
  K --> L["SecurityContextHolder"]
  L --> M["Controller 접근 가능"]
```

🪼 docs 기준으로 인증 요청은 `Authorization: Bearer {accessToken}` 형식이다.  
🪼 JWT 검증 필터는 토큰을 파싱하고, 인증 성공 시 `SecurityContext`를 설정해야 한다.  
🔧 현재 코드는 `validateToken()`과 `getUserId()`를 따로 부르지 않고, `getUserIdIfValid()` 한 번으로 검증과 userId 추출을 같이 한다.

---

## 5. 내 정보 조회 흐름

```mermaid
flowchart LR
  A["Client / Frontend"] --> B["GET /api/v1/members/me"]
  B --> C["JwtAuthenticationFilter"]
  C --> D["SecurityContext userId"]
  D --> E["MemberController"]
  E --> F["MemberServiceImpl.getMe userId"]
  F --> G["MemberRepository.findById"]
  G --> H["DB"]
  H --> I["Member Entity"]
  I --> J["MemberResponse.from"]
  J --> E
  E --> K["ApiResponse<MemberResponse>"]
  K --> A
```

🪼 `/api/v1/members/me`는 인증이 필요한 API다.  
🔧 `MemberServiceImpl.getMe(userId)`는 이미 구현되어 있다.  
🧭 아직 `MemberController`와 `SecurityConfig` 연결은 남아 있다.

---

## 6. SecurityConfig 연결 흐름

```mermaid
flowchart LR
  A["SecurityConfig"] --> B["permitAll"]
  B --> C["/api/v1/auth/login"]
  B --> D["/api/v1/auth/signup"]
  A --> E["authenticated"]
  E --> F["/api/v1/members/me"]
  A --> G["addFilterBefore"]
  G --> H["AdminTokenFilter"]
  H --> I["JwtAuthenticationFilter"]
  I --> J["UsernamePasswordAuthenticationFilter 앞에서 실행"]
```

🪼 로그인/회원가입은 토큰 없이 접근 가능해야 한다.  
🪼 내 정보 조회는 인증이 필요하다.  
🔧 현재 필터 순서는 `AdminTokenFilter -> JwtAuthenticationFilter` 순서다.

---

## 7. 소셜 로그인 예정 흐름

```mermaid
flowchart LR
  A["Client / Frontend"] --> B["소셜 로그인 버튼"]
  B --> C["/oauth2/authorization/kakao"]
  C --> D["Kakao Login"]
  D --> E["OAuth Callback"]
  E --> F["CustomOAuth2UserService"]
  F --> G["KakaoOAuthUserInfo"]
  G --> H["MemberRepository"]
  H --> I{"소셜 회원 존재?"}
  I -->|Yes| J["기존 Member 사용"]
  I -->|No| K["새 Member 생성"]
  J --> L["JwtTokenProvider.createAccessToken"]
  K --> L
  L --> M["OAuth2LoginSuccessHandler"]
  M --> N["Frontend callback?token=..."]
  N --> A
```

🧭 소셜 로그인은 JWT 기본 인증 흐름이 끝난 뒤에 구현한다.  
🧭 우선 provider는 Kakao 하나만 추천한다.  
🧭 같은 이메일로 일반 회원이 이미 있으면 처음에는 계정 연결하지 말고 막는 방향이 안전하다.

---

## 8. 내가 직접 코드 치는 작업 흐름

```mermaid
flowchart LR
  A["Guide 파일 생성"] --> B["내가 실제 파일 작성"]
  B --> C["검사 요청"]
  C --> D["실제 파일 vs guide 비교"]
  D --> E{"통과?"}
  E -->|No| F["수정할 부분만 안내"]
  F --> B
  E -->|Yes| G["완료된 guide 삭제"]
  G --> H["git add"]
  H --> I["git diff --cached 확인"]
  I --> J["git commit"]
```

🔧 guide 파일은 커밋 대상이 아니다.  
🔧 실제 구현 파일만 커밋한다.

---

## 9. 인증 관련 파일 역할표

| 파일 | 한 줄 역할 | 언제 실행/사용됨 |
|---|---|---|
| `SecurityConfig` | Spring Security 전체 규칙과 필터 순서를 정한다. | 서버가 뜰 때 보안 필터 체인을 구성한다. |
| `AdminTokenFilter` | `/api/admin/**` 요청의 `X-Admin-Token`을 검사한다. | 요청이 들어오면 `JwtAuthenticationFilter`보다 먼저 실행된다. |
| `JwtAuthenticationFilter` | 일반 사용자 요청의 `Authorization: Bearer ...` JWT를 읽는다. | 매 요청마다 실행되고, 토큰이 있으면 인증 정보를 만든다. |
| `JwtTokenProvider` | JWT를 만들고, 열고, 서명/만료를 검증하고, userId를 꺼낸다. | 로그인/회원가입 성공 시 토큰 발급, 요청 인증 시 토큰 검증에 사용된다. |
| `JwtProperties` | `jwt.secret`, `jwt.access-token-expiration-millis` 설정값을 담는다. | `JwtTokenProvider`가 서명 키와 만료 시간을 계산할 때 사용한다. |

---

## 10. 실제 요청이 들어올 때 인증 실행 순서

```mermaid
flowchart TD
  A["브라우저 요청"] --> B["SecurityConfig가 만든 Filter Chain"]
  B --> C["AdminTokenFilter"]
  C --> D{"요청 경로가 /api/admin/** ?"}
  D -->|Yes| E{"X-Admin-Token 맞음?"}
  E -->|No| F["401 관리자 인증 실패"]
  E -->|Yes| G["다음 필터로 이동"]
  D -->|No| G
  G --> H["JwtAuthenticationFilter"]
  H --> I{"Authorization: Bearer 토큰 있음?"}
  I -->|No| J["인증 정보 없이 다음 단계로 이동"]
  I -->|Yes| K["JwtTokenProvider.getUserIdIfValid"]
  K --> L{"토큰 정상 + subject 숫자?"}
  L -->|No| J
  L -->|Yes| M["SecurityContextHolder에 userId 저장"]
  M --> N["Controller"]
  J --> N
```

🔧 `AdminTokenFilter`는 관리자 API 전용이다. 일반 로그인 JWT를 해석하지 않는다.  
🔧 `JwtAuthenticationFilter`는 JWT를 직접 해석하지 않고 `JwtTokenProvider`에게 맡긴다.  
🔧 `JwtTokenProvider`는 필터가 아니라 도구 클래스다. 요청 순서 안에서 직접 실행되는 것이 아니라, 필터나 서비스가 호출할 때 사용된다.

---

## 11. 로그인 성공 후 토큰이 쓰이는 흐름

```mermaid
flowchart LR
  A["POST /api/v1/auth/login"] --> B["AuthController"]
  B --> C["MemberServiceImpl.login"]
  C --> D["비밀번호 확인"]
  D --> E["JwtTokenProvider.createAccessToken"]
  E --> F["JWT accessToken 생성"]
  F --> G["AuthResponse"]
  G --> H["Frontend 저장"]
  H --> I["다음 요청 Authorization 헤더에 담기"]
  I --> J["JwtAuthenticationFilter에서 검증"]
```

🔧 로그인할 때는 `JwtTokenProvider.createAccessToken()`을 사용한다.  
🔧 로그인 이후 요청할 때는 `JwtAuthenticationFilter`가 `JwtTokenProvider.getUserIdIfValid()`를 사용한다.  
🔧 그래서 `JwtTokenProvider`는 발급 쪽과 검증 쪽에서 둘 다 사용된다.

---

## Note Status

This note captures the authentication flow that was being implemented and reviewed in TFTgogo.
Project-specific action items should live in the project repository or issue tracker, not in this public note.
