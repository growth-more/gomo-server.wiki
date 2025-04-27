# 1. 왜 OAuth를 도입했는가?
GOMO 팀은 인증 방식을 설계할 때, 기본적인 이메일 로그인 이외에도 사용자의 편의성을 증가 시기키 위한 목적으로 소셜 로그인 `OAuth`를 도입하기로 결정하였습니다.<br/>
사용자가 별도의 회원가입 없이 간편하게 로그인할 수 있도록 지원, Google, Kakao, Naver와 같은 주요 `OAuth Provider` 연동, 자체 발급한 JWT와 결합하여 일관된 인증시스템 유지를 목표로 했습니다.<br/>
`OAuth` 도입을 통해 인증절차를 간소화 하면서도, GOMO 시스템 내에서는 동일하에 `Access Token` / `Refresh Token`을 유지 할 수 있도록 설계하였습니다.

# 2. OAuth란?
OAuth(Open Authentication)은 제 3자 서비스를 통해 사용자의 인증을 위임 받아 처리할 수  있도록 해주는 인증 프로토콜 입니다. 쉽게 말해, GOMO 가 Email/PW를 이용해 수행하는 로그인을 `Google` , `Kakao` 등의 서비스가 인증을 대신하는 방식입니다.<br/>
OAuth 2.0은 현재 가장 널리 사용되는 버전이며, 각각의 Provider도 해당 규격을 사용하고 있습니다. 따라서 GOMO 프로젝트도 OAuth 2.0을 기반으로 소셜 로그인을 구현하였습니다.

# 3. OAuth 인증흐름
GOMO 프로젝트의 OAuth 인증 흐름은 다음과 같습니다.
1. 사용자가 Client에서 소셜 로그인 버튼 클릭
2. 클라이언트가 해당 OAuth Provider URL 로 Redirect
3. 사용자가 OAuth Provider에서 로그인 및 권한 동의
4. Provider 가 서버로 Authorization Code 전달
5. GOMO 서버가 Authorization Code를 이용해 Access Token 요청
6. 해당 Access Token을 이용하여 Provider 에 사용자 정보 요청 및 수신
7. 해당 정보를 이용하여 자체 AT & RT 발급( 로그인 or 회원가입 처리)
8. 클라이언트에 `Access Token`, `Refresh Token` 발급
![image](https://github.com/user-attachments/assets/f14bdc43-39c3-430e-920d-3477199c7914)


# 4. 확장 가능한  OAuth 설계
GOMO 팀은 다양한 OAuth Provider를 유연하게 관리하기 위해, 아래와 같은 구조로 확장 가능한 설계를 적용했습니다.
- `OAuthProvider` interface정의
```java
public interface OAuthProvider {
    OAuthUserInfo authenticate(String code);
}
```
- 각 Provider(Google, Kakao, Naver)는 개별 구현체로 관리
- `OAuthProviderFactory`를 통해 Provider 선택

# 5. 참고 자료
- [OAuth2 공식문서](https://oauth.net/2/)
- [Google OAuth 2.0 가이드](https://developers.google.com/identity/protocols/oauth2/web-server?hl=ko)
- [Naver 로그인 API 명세](https://developers.naver.com/docs/login/api/api.md)
- [Kakao 로그인 API 명세](https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api)