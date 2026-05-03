# Commit Convention

## 개요
이 프로젝트는 Conventional Commits 규칙을 따릅니다. 일관된 커밋 메시지는 코드 리뷰, 히스토리 추적, 자동 변경로그 생성을 용이하게 합니다.

## 커밋 메시지 형식

```
<type>(<scope>): <subject>

<body>

<footer>
```

## 프로젝트 고유 규칙
이 프로젝트에서는 다음의 추가 규칙을 따릅니다.

### 한글 메시지 사용
- Commit 메시지는 **한글(한국어)**로 작성합니다.
- Header는 `<type>` 형식의 부등호(< >)를 사용합니다.
- 형식: `<type> 메시지`

### 예시
- `<feat> 새로운 로그인 기능 추가`
- `<fix> 긴급 Fix`
- `<docs> README 업데이트`

## Type (필수)
커밋의 유형을 나타냅니다.

- **feat**: 새로운 기능 추가
- **fix**: 버그 수정
- **docs**: 문서 변경
- **style**: 코드 포맷팅, 세미콜론 추가 등 (기능 변화 없음)
- **refactor**: 코드 리팩토링
- **perf**: 성능 개선
- **test**: 테스트 추가 또는 수정
- **chore**: 빌드, 의존성, CI/CD 설정 변경

## Scope (선택)
변경이 영향을 미치는 부분을 지정합니다.

예: `feat(auth)`, `fix(api)`

## Subject (필수)
- 명령형으로 작성 (added가 아닌 add)
- 첫 글자는 소문자로 시작
- 마침표(.)로 끝내지 않기
- 50자 이내

## Body (선택)
- 변경의 이유와 배경을 설명
- 어떤 것이 아니라 왜 변경했는지 설명
- 각 줄은 72자 이내

## Footer (선택)
- 이슈 추적: `Closes #123`
- Breaking Changes: `BREAKING CHANGE: description`

## 예시

### 예시 1: 새로운 기능
```
feat(login): add remember me functionality

Implement persistent login session for users.
This allows users to stay logged in across browser sessions.

Closes #456
```

### 예시 2: 버그 수정
```
fix(api): correct response status code for invalid requests

Changed HTTP status from 200 to 400 when API receives
malformed JSON payload.
```

### 예시 3: 문서
```
docs: update README with installation instructions
```

## 팁
- 작은 논리적 단위로 커밋하기
- 한 번에 여러 기능을 섞지 않기
- 원본 이야기를 유지하기: 과거형이 아닌 명령형 사용
