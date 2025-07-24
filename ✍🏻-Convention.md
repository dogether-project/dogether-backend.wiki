# 문서 소개
백엔드 팀 컨벤션 내용을 정리하는 공간입니다! 앞으로 하나씩 채워갑시다. ☺️

# Git & Github Convention
## Branch & Commit
### Branch 종류
- `main` : 운영 환경 코드
- `dev` : 개발 환경 코드 (default branch)
- `feature` : 일반 작업 진행
  - `dev`브랜치를 베이스로 생성해 작업 후 `dev`브랜치에 머지
- `hotfix` : 긴급 대응 진행
  - `main`브랜치를 베이스로 생성해 작업 후 `main`브랜치에 머지

### Branch 생성 전략
- #{이슈 번호}-{이슈 요약}
  - ex) `#4-todo_crud`

### Commit label 종류
- `feat` : 비즈니스 관련 작업
- `chore` :  비즈니스 외 작업
- `test` : 테스트 코드 관련 작업
- `fix` : 버그 정정

### Commit 작성 전략
- {commit label}: #{이슈 번호} {작업 내용}
  - ex) `feat: #4 투두 삭제 기능 구현

## Github Issue & PR
### Issue 작성
- 작업 이슈는 [팀 프로젝트 보드](https://github.com/orgs/dogether-project/projects/2/views/1)에서 `BE Issue Template` 양식에 맞춰 제목 & 본문 입력 후 적절한 태그 설정
- Issue 작성 옵션
  - `Assignee` : 이슈 작업자
  - `Issue` : 이슈 유형
    - `Task` : 일반 작업
    - `Bug` : 버그 조치 작업

### PR 작성 전략
- PR 작성 화면에 미리 설정된 Template에 맞춰서 제목 & 본문 입력 후 적절한 태그 설정
  - `Assignee` : 이슈 작업자
- 작업 이슈를 닫지 않을 예정이면 `연관 이슈` → `Resolves` 키워드 제거
- 개발 서버에 배포를 진행할 PR이면 Labels에 `deploy` 라벨 설정

# Code Convention
## 패키지 구조
- 패키지 구조는 도메인 기준으로 배치
  - ex) member.controller
  - ex) dailytodo.repository
- 각 도메인 패키지 하위는 레이어드를 기준으로 배치
```
- controller
  - v0
    - dto
      - request
      - response
  - v1
- service
  - dto
    - request
    - response
- repository
- domain
- exception
  - handler
- util
- config
```
- 특정 도메인에 속하지 않는 객체는 `common` 패키지 하위에 배치
- API 문서 관련 객체는 `docs` 패키지 하위에 위치
  - `src/docs`
  - `src/test/docs`

## 객체 네이밍
- 기본 규칙은 각 객체가 속한 레이어드를 객체 이름 끝에 붙이기
  - ex) `xxxController`
  - ex) `xxxService`
- `util`패키지에 속한 객체는 객체 역할에 맞춰 네이밍
  - ex) `RandomGenerator`
- 예외 처리 핸들러 객체는 끝에 `ExceptionHandler` 붙이기
  - ex) `MemberExceptionHandler`
- `controller` 객체 네이밍은 버전 명시
  - ex) `member.controller.MemberControllerV0`
- `controller.dto.request` & `controller.dto.response` 내부 객체는 네이밍은 컨트롤러 메서드 이름 + + "Api" + dto 타입 + API 버전으로 명명
  - ex) `member.controller.dto.request.SaveMemberApiRequestV0`
- `service.dto.request`와 `service.dto.response` 내부 객체 네이밍은 서비스 메서드 이름 + dto 타입 + "Dto"로 명명
  - ex) `member.service.dto.request.SaveMemberRequestDto`
  - ex) `member.service.dto.response.SaveMemberResponseDto`

## Code Style
- 기본적으로 [Google Java Style Guild](https://google.github.io/styleguide/javaguide.html)를 따름
  - [Google Java Style Guide 번역본](https://drive.google.com/file/d/1vhtLxi2B0gdPV8qNS8jNsKyZujVPo8PG/view?usp=sharing)
- 그밖에 팀에서 정한 코드 스타일 컨벤션은 아래 내용 참고

### 애노테이션
- 애노테이션 순서는 관련도가 높을수록 밑에 배치

```java
@ToString
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Table(name = "daily_todo")
@Entity
public class DailyTodo extends BaseEntity {
...
}
```

## Logging
### Logging Level
- `info` : 개발자가 당장 개입할 필요가 없는 상황에 사용
  - ex) 데일리 투두 문자열 길이 검증 예외 발생 로깅
  - ex) 회원 탈퇴 처리 로깅
- `warn` : 개발자가 당장 개입할 필요는 없지만 예의주시가 필요한 상황에 사용
  - ex) 인증 실패로 인한 예외 발생 로깅 (악의적인 사용자가 다른 사용자 인증을 지속적으로 시도하는 상황일 수도 있기 때문에)
  - ex) 특정 로직 실행 시간 측정 (종종 실행 시간이 너무 느린 로직이 발생할 경우)
- `error` : 개발자의 즉시 개입이 필요한 상황에 사용
  - ex) 푸시 알림 전송 실패 로깅
  - ex) DB 작업 실패 로깅