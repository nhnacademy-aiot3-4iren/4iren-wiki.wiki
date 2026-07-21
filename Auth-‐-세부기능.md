# Auth (인증 및 인가)
## 0. 검증 및 보안
- 토큰 유효성 검증
- Access Token 서명 및 만료 여부 검증
- Refresh Token 유효성 검증
- 사용자 자격 증명 검증
- account-api 연동을 통한 아이디/비밀번호 검증
- 탈퇴 및 휴면 계정 로그인 차단
- 토큰 보안 전달
- Access Token: Response Body 전달
- Refresh Token: HttpOnly, Secure, SameSite 쿠키 적용
## 1. 사용자 로그인 및 토큰 발급
- 사용자 인증 및 토큰 최초 발급
- 로그인 아이디/비밀번호 수신
- account-api 와 통신하여 사용자 자격 증명(비밀번호 일치 여부) 검증
- 검증 성공 시 JWT 토큰 쌍(Access Token, Refresh Token)생성
- Refresh Token은 HttpOnly 쿠키로 응답 헤더에 설정 후 전달
## 2. 토큰 재발급(Refresh)
- Access Token갱신
- 요청 쿠키에서 Refresh Token 추출 및 서명/만료일 검증
- 유효한 Refresh Token 확인 시 신규 Access Token 생성 및 반환
- 만료되었거나 변조된 Refresh Token일 경우 재로그인 예외 처리
## 3. 로그아웃
- 인증 상태 해제 및 쿠키 파기
- 로그아웃 요청 시 Client의 Refresh Token 쿠키 만료 처리
## 4. 예외 및 에러 처리
- 인증 실패 처리
- 존재하지 않는 계정 또는 비밀번호 불일치 시 예외 처리
- 토큰 관련 예외 처리
- 만료된 토큰(ExpiredJwtException) 처리
- 위변조되거나 잘못된 형식의 토큰(MalformedJwtException, SignatureException) 처리