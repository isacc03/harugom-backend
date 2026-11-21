# 하루곰 백엔드

사용자의 일기와 곰의 성장을 연결하는 GDG 팀 프로젝트입니다. 이 저장소는 백엔드 개발을 시작할 수 있는 Spring Boot 기본 프로젝트입니다.

## 로컬 실행

JDK 21을 설치한 뒤 프로젝트 최상위 폴더에서 실행합니다. IntelliJ IDEA나 STS에서는 이 폴더를 Gradle 프로젝트로 열고 프로젝트 JDK와 Gradle JVM을 모두 21로 지정합니다.

```bash
./gradlew build
./gradlew bootRun
```

Windows에서는 `gradlew.bat build`와 `gradlew.bat bootRun`을 사용합니다. 첫 빌드는 Gradle과 의존성을 내려받습니다. 서버는 기본 포트 8080에서 시작합니다. 현재 등록된 HTTP API는 없으며 터미널의 `Started HarugomBackendApplication` 로그로 기동을 확인할 수 있습니다.

## 브랜치와 PR

3~4명이 한 저장소에서 작업하는 것을 기준으로 `main`과 짧게 쓰는 작업 브랜치를 사용합니다. 기능과 버그는 먼저 이슈에 완료 기준을 적습니다. 최신 `main`에서 `유형/이슈번호-작업명` 브랜치를 만들고 이슈 하나에 해당하는 변경을 PR로 보냅니다.

```bash
git switch main
git pull --ff-only
git switch -c feat/12-diary-create
```

PR 본문에 `Closes #12`를 적으면 기본 브랜치에 병합할 때 이슈가 닫힙니다. 팀원 한 명이 변경을 리뷰하고 CI의 `build`가 통과하면 **Squash and merge**로 병합합니다. PR 제목도 커밋 형식에 맞춰 최종 커밋 제목으로 사용합니다. 병합 후 작업 브랜치를 정리합니다.

## 커밋 메시지

`유형: 한국어로 변경 내용`을 사용합니다. 관련 이슈는 PR에 연결합니다.

| 유형 | 용도 | 예시 |
| --- | --- | --- |
| feat | 기능 추가 | `feat: 일기 작성 API 추가` |
| fix | 오류 수정 | `fix: 일기 수정 시 먹이 중복 지급 방지` |
| refactor | 동작을 유지하는 코드 개선 | `refactor: 먹이 지급 조건을 메서드로 분리` |
| test | 테스트 추가·수정 | `test: 같은 날 두 번째 일기의 보상 검증` |
| docs | 문서 변경 | `docs: 로컬 실행 방법 추가` |
| style | 서식 변경 | `style: 서비스 클래스 들여쓰기 정리` |
| chore | 빌드·설정 변경 | `chore: Gradle 빌드 환경 설정` |

## 코드 컨벤션

Java 코드는 공백 4칸으로 들여씁니다. 클래스는 `DiaryService`, 메서드와 필드는 `createDiary`, `bearName`, 상수는 `DAILY_REWARD` 형식으로 작성합니다. import는 사용할 타입을 개별적으로 적습니다.

편집기의 기본 서식은 `.editorconfig`에, Java 검사 규칙은 `config/checkstyle/checkstyle.xml`에 있습니다. `./gradlew check`로 테스트와 Checkstyle을 함께 실행합니다. GitHub에서는 `main` 대상 PR과 `main`에 반영된 변경을 `.github/workflows/build.yml`로 빌드합니다.

## 이슈 및 PR 템플릿

GitHub의 **New issue**에서 기능 제안과 버그 신고 양식을 선택할 수 있습니다. PR을 열면 관련 이슈, 변경 내용, 확인 방법, 리뷰 요청 사항이 본문에 표시됩니다.
