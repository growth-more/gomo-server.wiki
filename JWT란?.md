# JWT(Json Web Token) 란?

저희 GOMO Team에서는 인증 방식을 OAuth와 이메일 인증 두 가지 방식을 채택하였으며, 인증 유지 방식으로는 토큰 기반 인증 방식 중 JWT 기반 인증 시스템을 구현하였습니다.

우선 JWT란 Json Web Token으로, **인증에 필요한 정보들을 암호화 시킨 JSON 토큰**을 의미합니다.

HTTP는 기본적으로 state-less를 지향하기 때문에, JWT는 사용자의 상태를 서버가 아닌 클라이언트 측에서 유지할 수 있는 방법을 제공합니다.

# JWT 구조
JWT는 3가지 부분으로 구성되어 있으며 `.`을 구분자로 Header, Payload, Signature를 나타내고 있습니다. 각 부분은 Base64Url 형식으로 Encode되어 JWT의 구성 요소로 포함됩니다.
토큰의 구성 요소들은 https://jwt.io 를 통해 직접 확인할 수 있습니다.
## Header
Header에는 암호화 알고리즘에 대한 정보와 타입정보가 저장되어 있습니다. JWT는 주로 `HMAC SHA256` or `RSA`를 통해 암호화 됩니다.
```json
{
    "alg": "HS256",
    "typ": "JWT"
}
```
## Payload
Payload는 토큰에 담길 실제 데이터를 나타냅니다. 클레임은 크게 다음 세 가지로 나눌 수 있습니다. 
- Registered Claims: 권장되는 미리 정의된 클레임 집합으로 토큰의 정보를 담고 있습니다.(예: `iss`, `exp`, `sub`, `iat`, `jti` 등)
- Public Claims는 공개용 정보를 전달하기 위해 사용자가 정의한 클레임입니다.
- Private claims는 특정 시스템에서만 사용되는 클레임으로, 외부에 공개되어도 상관없지만 유저를 특정할 수 있는 정보를 포함합니다.
```json
{
    "sub": "1234567890",
    "name": "John Doe",
    "admin": true
}
```
## Signature
Signature는 해당 토큰의 위변조를 방지하기 위한 서명입니다. 서명은 아래와 같이 구성됩니다.
```text
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret
)
```
##  AccessToken, Refresh Token?
GOMO 팀에서는 보안 요소를 고려해 Access Token 과 Refresh Token으로 나누어 인증을 취하는 방식을 채택하였습니다.<br/>
우선 Access Token은, 사용자의 정보가 담긴 토큰으로, 해당 토큰을 Authorization 헤더에 포함시켜 서버에 요청을 보내게 됩니다. 보다 짧은 expiration time을 할당하여 토큰 탈취에 대한 피해를 최소화 하고자 하였습니다.
다음으로 Refresh Token은, 새로운 Access Token을 재발급하기 위해 사용하는 토큰으로, 저희 팀에서는 해당 토큰을 Redis에 넣어두고 유저의 세션을 관리하고 있습니다.

## RTR 기법
GOMO 팀에서는 Refresh Token Rotation(RTR) 기법을 적용하여, 토큰 탈취에 대한 보안성을 강화하였습니다. RTR 기법이란, Refresh Token을 사용할 때마다 새로운 Refresh Token을 발급하고, 이전 것을 폐기하는 방식을 말합니다.<br/>
당초, 저희는 해당 기법을 염두에 두고 적용한 것은 아닙니다. 사용자의 편의성을 위해, Refresh Token의 유지 시간을 늘릴 목적으로 Access Token을 재발급 함과 동시에 새로운 Refresh Token을 발급하도록 하였고, 이전의 Refresh Token은 오용을 방지하기 위해 삭제했었습니다.<br/>
결과적으로, 이 기법을 통해 보안성이 한층 강화되었습니다.

# Authentification Flow
## 1. 인증 (토큰발행) 흐름

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant MySQL
    participant Redis

    Client->>Server: 로그인 요청 (Email, PW)
    activate Server
    Server->>MySQL: 사용자 정보 조회
    alt 사용자 존재함
        MySQL -->> Server: 사용자 정보 반환
        Server ->> Redis: Refresh Token 저장 (userId -> token)
        Server -->> Client: AccessToken(JSON), RefreshToken(HTTP-only Cookie)
    else 사용자 없음
        MySQL -->> Server: null
        Server -->> Client: 401 Unauthorized
    end
    deactivate Server
```

## 2. RefreshToken 및 RTR 흐름

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant MySQL
    participant Redis

    Client->>Server: API 요청 (Access Token 포함)
    activate Server
    Server->>Server: Access Token 유효성 검사
    alt 토큰 유효
        Server->>MySQL: 요청 데이터 조회
        MySQL-->>Server: 응답 데이터 반환
        Server-->>Client: API Response
    else 토큰 만료
        Server-->>Client: 401 Unauthorized
        Client->>Server: /refresh 요청 (Refresh Token in Cookie)
        Server->>Redis: Refresh Token 조회 (userId 기준)
        Redis-->>Server: 기존 Refresh Token 반환
        Server->>Server: 기존 토큰과 비교
        alt 유효한 Refresh Token
            Server->>Redis: 기존 Refresh Token 삭제
            Server->>Redis: 새 Refresh Token 저장
            Server-->>Client: 새 Access Token, 새 Refresh Token (Cookie)
        else Refresh Token 불일치
            Server-->>Client: 401 Unauthorized (로그아웃 처리)
        end
    end
    deactivate Server

```

### 🚨 보안 관련 주의사항
- Access Token과 Refresh Token은 HTTPS 환경에서만 전달되어야 합니다.
- JWT Payload에는 개인정보와 같은 민감 정보를 절대 포함하지 않습니다.
- Refresh Token은 가능한 한 서버 측(Redis 등)에서만 관리하고, 클라이언트 저장은 최소화합니다.

### 📚 참고 자료
- [Wikipedia - JSON Web Token](https://en.wikipedia.org/wiki/JSON_Web_Token)
- [RFC 7519 - JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)
- [JWT.IO - 디코딩 및 구조 시각화 도구](https://jwt.io)