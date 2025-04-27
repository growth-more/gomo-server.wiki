# 1. 인증 방식 비교 : Session vs Cookie vs JWT
## 인증 방식 별 차이
웹 애플리케이션에서 인증(Authentication)을 구현하는 방식은 크게 세 가지(`Session`, `Cookie`, `Token`)로 나눌 수 있습니다.<br/>본문에서는 아래 표를 통해 간단히 비교하고, 추후 별도 위키를 통해 자세히 소개하겠습니다.

| 구분       | Session 기반 인증    | Cookie 기반 인증    | JWT 기반 인증                |
| -------- | ---------------- | --------------- | ------------------------ |
| 상태 저장 방식 | 서버 메모리 또는 Redis  | 클라이언트에 세션 ID 저장 | 클라이언트에 토큰 자체 저장          |
| 서버 확장성   | 낮음 (세션 동기화 필요)   | 낮음 (세션 기반)      | 높음 (무상태 인증)              |
| 인증 정보 확인 | 서버에서 세션 ID 기반 조회 | 동일              | 토큰 자체에 정보 포함             |
| 구현 복잡도   | 낮음               | 낮음              | 중간 이상(만료 처리, 토큰 관리 등 필요) |

## GOMO가 JWT를 선택한 이유
GOMO 팀은 초기 인증 시스템으로 세션 기반 인증을 구현했으나, DDD 구조를 채택하고 MSA 구조로 확장을 고려하고 있었기 때문에 분산 환경에 더 유리한 토큰 기반 인증 방식으로 전환했습니다. 또한 편의성을 위해 이메일 로그인 외에 OAuth 로그인 시스템 도입도 고려했습니다.<br/>
JWT 도입 시 가장 기대했던 점은 사용자의 로그인 상태를 클라이언트 측에서 유지할 수 있다는 점입니다.<br/>
최근 대부분의 서비스들이 한 번 로그인하면 장기간 세션을 유지하는 방식으로 구성되고 있다는 점을 참고하여, 저희 역시 이에 맞는 인증 흐름을 만들고자 했습니다.
다만 JWT는 토큰이 탈취되었을 때 유효 기간 내에는 누구나 사용할 수 있다는 보안상 단점이 있습니다.이를 해결하기 위해 다음과 같은 전략을 도입했습니다.
1. **Refresh Token을 Redis에 저장하여 관리**
2. **RTR(Refresh Token Rotation) 기법 적용**

결과적으로 확장성을 고려해 JWT를 선택했으며, 보안 문제는 내부 정책과 설계로 보완하고 있습니다.

# 2. JWT 구조 및 동작원리
## 2.1 JWT 란?
JWT(JSON Web Token)는 인증에 필요한 정보를 암호화한 JSON 형식의 토큰을 의미합니다. JWT는 RFC 7519에 정의되어 있습니다.
<br/>HTTP는 무상태(stateless) 프로토콜이므로, JWT는 서버가 아닌 클라이언트 측에서 사용자 상태를 유지하는 방식을 제공합니다.
## 2.2 JWT의 구조(Header / Payload / Signature)
JWT는 Header, Payload, Signature 세 부분으로 구성되며, 각 부분은 `.`을 구분자로 연결됩니다. 각 부분은 Base64Url 형식으로 인코딩되어 JWT의 구성 요소로 포함됩니다. <br/>
토큰의 구성 요소는 [https://jwt.io](https://jwt.io) 를 통해 직접 확인할 수 있습니다.
## Header
Header에는 암호화 알고리즘 정보와 타입 정보가 저장되어 있습니다. JWT는 주로 `HMAC SHA256` 또는 `RSA` 알고리즘을 통해 암호화됩니다.
```json
{
    "alg": "HS256",
    "typ": "JWT"
}
```
## Payload
Payload는 토큰에 담기는 실제 데이터이며, 클레임이라고 부릅니다. 클레임은 크게 세 가지로 구분할 수 있습니다.
- Registered Claims: 미리 정의된 클레임 집합으로, 토큰의 정보를 포함합니다. (예: `iss`, `exp`, `sub`, `iat`, `jti` 등)
- Public Claims: 공개적인 정보를 전달하기 위해 사용자가 정의한 클레임입니다.
- Private Claims: 특정 시스템에서만 사용되는 클레임으로, 외부에 공개되어도 상관없지만 사용자를 특정할 수 있는 정보를 포함합니다.
```json
{
    "sub": "1234567890",
    "name": "John Doe",
    "admin": true
}
```
## Signature
Signature는 토큰의 위·변조를 방지하기 위해 생성되는 서명입니다. 서명은 다음과 같이 생성됩니다.
```Json
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret
)
```

## 2.3 Access Token vs Refresh Token
JWT 기반 인증 시스템에서는 보안과 세션 유지의 균형을 맞추기 위해 `Access Token`과 `Refresh Token`을 나누어 관리하는 방식을 채택했습니다.<br/>
`Access Token`은 사용자의 인증 정보를 가지고 있으며, 클라이언트가 API 요청 시 `Authorization`에 포함시켜 서버로 전송합니다. 자주 전송되는 데이터 이므로 만료 시간을 짧게 설정하여 토큰 탈취 시 피해를 최소화 합니다.<br/>
`Refresh Token`은 `Access Token`의 만료 후에도 사용자가 로그인 상태를 유지할 수 있도록, `Access Token`을 새로 발급할 때 사용합니다. 서버(Redis)에 저장하여 토큰 재사용 여부를 검증하고, 보안 상 클라이언트 측 저장은 최소화 해야 합니다.<br/>
GOMO 프로젝트에서는 `Access Token`은  localStorage에, `Refresh Token`은 HTTP-Only Cookie로 관리하여 보안성을 강화했습니다.

# 3. RTR 기법
## 3.1 RTR 이란?
RTR(Refresh Token Rotation) 이란, `Access Token`을 재발급 할 때 `Refresh Token`도 같이 재발급 하고, 이전 토큰은 즉시 폐기하는 방식의 보안 전략입니다.<br/>
일반적인 토큰 기반 인증에서는 `Refresh Token`이 고정되어 장기간 사용되는 경우가 많습니다. 저희 프로젝트의 경우에도 한번 로그인 시, 30일 까지 `Refresh Token`을 사용하므로, 토큰이 탈취된다면 장시간 동안 악용될 위험이 존재합니다.<br/>
RTR 기법은 이러한 보안 리스크를 줄이기 위해, `Access Token`이 재발급 될 때 마다, 새로운 `Refresh Token`을 발급하고, 기존의 `Refresh Token`을 폐기하여 보안을 강화합니다.
## 3.2 RTR을 도입하게된 배경
당초, 저희는 해당 기법을 염두에 두고 설계한 것은 아닙니다.<br/>
사용자의 편의성을 고려해 `Refresh Token`의 유효 기간을 늘리는 구조를 채택했으며, `Access Token` 재발급 시 새로운 `Refresh Token`도 함께 발급하고, 이전 `Refresh Token`은 오용 방지를 위해 삭제하는 방식으로 처리했습니다.<br/>
결과적으로 이 구조는 RTR 기법과 유사한 흐름이라는 것을 인지했습니다. 이후 내부적으로 JWT 시스템의 보안 구조를 학습하는 과정에서 `Refresh Token` 탈취 시의 위험성을 명확히 인지하게 되었고, RTR 기법을 도입했습니다.

## 3.3 RTR 기법의 장점과 단점
RTR 기법은 보안성을 강화시키고 UX를 향상 시킬 수 있다는 장점이 있는 반면, 서버 측 토큰 관리에 따른 성능 부담과 복잡도 증가라는 trade-off가 존재합니다.
GOMO 팀은 이러한 단점을 인지하고, Redis 기반의 토큰 관리와 UX를 조금 더 향상시키는 방향으로 선택을 했고, 이를 통해 보안성과 사용자 경험을 균형 있게 확보할 수 있었습니다.

# 4. 인증 Flow 정리
인증 Flow 부분에서는 로그인(토큰발행) 흐름과, 토큰 갱신(Refresh) 흐름을 정리하였습니다.
## 4.1. 로그인(토큰 발행) 흐름
![image](https://github.com/user-attachments/assets/af42ce95-dafa-48eb-b471-dc428004b19a)

## 4.2. 토큰 갱신(Refresh) 흐름
![image](https://github.com/user-attachments/assets/b1ec44f4-37f9-467c-afbe-9e3a2c778115)

# 5. 보안 이슈와 대응 전략
JWT 기반 인증 시스템을 설계할 때, 아래와 같은 보안 이슈를 고려해야 합니다. GOMO 팀은 이를 인지하고 다음과 같은 대응 전략을 적용하였습니다.<br/>
1. 토큰 전달 시 HTTPS 필수<br/>
   Access Token과 Refresh Token이 평문(HTTP)으로 전달될 경우, 네트워크 구간에서 탈취될 위험이 있습니다.
   이를 대응하기 위해, API 요청 및 OAuth 인증 과정에서 HTTPS 프로토콜을 적용하여, 보안을 강화하였습니다.
2. JWT Payload 내 민감 정보 포함 금지<br/>
   JWT의 Payload는 Base64Url로 단순 인코딩되어 있기 때문에,  **누구나 쉽게 디코딩하여 내용을 확인할 수 있습니다.** JWT의 서명(Signature)은 토큰이 위변조되지 않았음을 검증하는 용도일 뿐,  Payload 자체를 암호화하거나 숨기지는 않습니다.<br/>
   따라서, 개인정보나 민감한 데이터는 절대 Payload에 포함시키지 않아야 합니다.
3. Refresh Token은 서버 측 관리를 원칙으로<br/>
   Refresh Token은 클라이언트(LocalStorage 등)에 저장할 경우, 탈취 시 장기간 악용될 위험성이 존재합니다. 이를 대응하기 위해, RefreshToken을 HTTP-Only 쿠키로 전달하여 Javascript 상에서 접근할 수 없도록 설정하였습니다. 또한, 서버측에서 Redis와 RTR 기법을 통해 1회용 토큰 정책을 적용하여 보안성을 강화했습니다.

# 6. 참고 자료 ( 표준 )
- [Wikipedia - JSON Web Token](https://en.wikipedia.org/wiki/JSON_Web_Token)
- [RFC 7519 - JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)
- [JWT.IO - 디코딩 및 구조 시각화 도구](https://jwt.io)