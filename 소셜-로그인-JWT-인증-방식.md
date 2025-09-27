<img width="1107" height="599" alt="image" src="https://github.com/user-attachments/assets/7a2484c9-e5a4-43ad-8d47-4258f71ea542" />

카카오, 구글 소셜 로그인은 JWT 토큰 기반 인증으로 구현되어 있습니다.

## Access Token 관리 전략 
Access Token은 사용자가 인증되었음을 증명하는 단기 토큰으로, API 요청 시 `Authorization` 헤더에 담아 전송됩니다. 토큰 저장 방식에 따른 보안 취약점을 고려하여 메모리에 저장하는 방식으로 사용했습니다.

토큰을 메모리에 저장하면 페이지를 새로고침 하거나 브라우저를 닫았을 때 Access Token이 사라지는 단점이 있지만, 토큰을 쿠키나 로컬 스토리지에 저장하면 XSS/CSRF 공격에 취약할 수 있습니다. 그래서 보안성을 위해 메모리에 저장했습니다.

## Refresh Token 관리 전략
Refresh Token은 Access Token이 만료되었을 때 새로운 Access Token을 발급받기 위한 장기 토큰입니다. 사용자의 로그인 상태를 안전하게 유지하기 위해 보안이 강화된 쿠키에 저장합니다.

- HttpOnly: 자바스크립트의 접근을 차단합니다.
- Secure: HTTPS 프로토콜을 통해서만 쿠키가 전송되도록 합니다.
- SameSite=Lax: 일부 허용된 경우(예: 링크 클릭 등)을 제외하고는 외부 사이트에서 요청 시 쿠키가 전송되지 않도록 제한합니다.