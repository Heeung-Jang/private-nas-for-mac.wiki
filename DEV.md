# DEV (개발자용) - 아주 쉬운 개발 가이드

이 문서는 코드를 수정하는 사람을 위한 문서예요.

---

## 1. 구조 이해

### Backend
- Java + Spring Boot
- 폴더 핵심:
  - `context/auth`
  - `context/file`
  - `context/system`

### Frontend
- React + TypeScript
- 상태/데이터:
  - React Query
  - Zustand

---

## 2. 개발 시작 루틴 (매번)

```bash
cd ~/Documents/private/nas
git checkout main
git pull
cp .env.example .env   # 처음 1회만
```

---

## 3. 테스트 기본 3종 세트

### Backend 테스트
```bash
cd backend
./gradlew test
```

### Frontend 빌드
```bash
cd ../frontend
npm ci
npm run build
```

### 통합 스모크
```bash
cd ..
bash scripts/smoke_e2e.sh
```

---

## 4. 코딩 규칙 (이 프로젝트)

1. DTO 바꾸면 frontend 타입도 같이 수정
2. query key는 `queryKeys`에서만 가져오기
3. 파일 액션은 TaskCenter typed event 계약 유지
4. 보안 관련 값은 코드 하드코딩 금지 (.env 사용)

---

## 5. PR 만들 때 체크리스트

- [ ] 이슈 번호 연결
- [ ] 계획 문서(plan/xx.md) 작성
- [ ] 테스트 결과 첨부
- [ ] README/문서 영향 있으면 함께 수정

---

## 6. 라우트 디스커버리와 스모크

경로 수집:
```bash
python3 scripts/discover_api_routes.py
```

스모크는 safe-method(GET) 중심으로 자동 점검.

---

## 7. 흔한 디버깅 포인트

- 빌드 되는데 런타임 실패: `.env` 값 먼저 확인
- 프론트 타입 에러: backend DTO 변경 누락 확인
- healthcheck 실패: compose 재빌드(`--build`) 후 재확인

---

## 8. 품질 게이트(CI)

자동으로 도는 것:
- backend test
- frontend build
- frontend audit
- main push 시 smoke

로컬에서도 CI와 같은 명령을 먼저 맞춰보는 게 가장 빠름.
