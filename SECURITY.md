# SECURITY (보안점검용) - 아주 쉬운 보안 가이드

이 문서는 “안전하게 운영”하기 위한 체크 문서입니다.

---

## 1. 절대 지켜야 할 것

1. `.env` 비밀값(JWT/DB/VPN 비번) 유출 금지
2. CORS wildcard 금지
3. trusted proxy 범위 최소화
4. userId 같은 민감 식별자는 클라이언트 입력 신뢰 금지

---

## 2. 인증/권한

- JWT secret은 충분히 길어야 함 (Base64 decode 32바이트 이상)
- 초기 관리자 비밀번호는 첫 로그인 후 변경 강제
- 인증 사용자는 서버 principal/accessor로만 식별

---

## 3. 네트워크 경계

확인할 설정:
- `security.network.trusted-proxies`
- `security.vpn.allowed-subnets`

권장:
- 필요 최소 CIDR만 허용
- loopback 포함 (`127.0.0.1/32`, `::1/128`)

---

## 4. CORS 점검

이 프로젝트는 credential 모드라 wildcard가 위험함.

금지 예:
- `*`
- `http://*`
- `https://*`

오설정 시 기동 단계에서 실패하도록 가드가 들어있음.

---

## 5. 감사로그 무결성

- 로그의 userId는 서버 인증 컨텍스트에서 결정
- 조회는 pagination 사용
- 정렬은 안정 정렬(`timestamp DESC, id DESC`)

---

## 6. 프론트 보안

- 토큰 저장: sessionStorage (브라우저 종료 시 소멸)
- 401 응답: 즉시 logout + 재로그인 유도
- retryable 오류는 중복 알림 억제

---

## 7. 보안 점검 루틴 (월 1회 추천)

- [ ] `.env`에 weak/default secret 없음
- [ ] CORS wildcard 없음
- [ ] trusted proxy/subnet 과도 허용 없음
- [ ] health endpoint 공개 범위 최소 유지
- [ ] dependency audit 실행

---

## 8. 사고 대응 기본

1. 외부 노출 의심 시 즉시 서비스 접근 차단
2. 로그 수집 (backend/db/frontend)
3. 비밀값(JWT/DB/VPN) 교체
4. smoke + 핵심 시나리오 재검증
5. 변경 이력 traceability 문서 갱신
