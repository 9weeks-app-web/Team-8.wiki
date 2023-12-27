# 개발 가이드

## [Agile Process](https://github.com/9weeks-app-web/Team-8/wiki/Agile)

### [Daily Scrum](https://github.com/9weeks-app-web/Team-8/wiki/DailyScrum)

- 매일 정해진 시간에 짧게 팀 상태를 공유합니다.
- 각 팀원은 어제 한 일, 오늘 할 일, 그리고 장애물에 대해 이야기합니다.

### [Weekly Retrospective](https://github.com/9weeks-app-web/Team-8/wiki/WeeklyRetrospective)

- 매주 금요일, 주간 회고를 진행합니다.
- 팀원들은 지난 주의 성취, 개선점 및 다음 주의 목표에 대해 논의합니다.

### Sprint Planning

- 스프린트 시작 시, 목표와 이번 스프린트에서 해야 할 작업을 정합니다.
- 작업은 이슈 트래커를 통해 관리하고, 각 이슈는 해당 스프린트 목표에 기여해야 합니다.

### Continuous Improvement

회고와 피드백을 바탕으로 지속적인 개선을 추구합니다.
팀 프로세스와 개발 방법론에 대해 지속적으로 개선 아이디어를 고민합니다.

## [Branch Strategy](https://github.com/9weeks-app-web/Team-8/wiki/BranchStrategy)

### GitHub Flow

- Issue 생성: 작업 전에 Issue 탭에서 이슈를 생성합니다.
- Branch 생성: 이슈에 맞춰 새 Branch를 생성합니다. 형식: [유형]/<작업 내용> #<이슈번호>, 여기서 유형은 feature, bugfix, docs, refactor, test, hotfix 등이 될 수 있습니다.
- Commit: 변경 사항을 자주 커밋하며, [커밋 컨벤션](https://github.com/9weeks-app-web/Team-8/wiki/CommitConvention)을 따릅니다.
- Pull Request: 작업 완료 후 develop 브랜치로 병합하기 위해 PR을 생성하고, 한 명 이상의 승인을 받습니다.
- Code Review: PR에 대한 코드 리뷰를 진행합니다.
- Merge: 리뷰를 통과한 PR을 develop에 병합합니다.
- Deployment: develop 브랜치는 정기적으로 main으로 병합되며, main은 항상 배포 가능해야 합니다.

## [Code Convention](https://github.com/9weeks-app-web/Team-8/wiki/CommitConvention)

### Code Style

- const는 기본 변수 선언으로 사용하고, 필요시 let 사용.
- 주석은 간결하게, 상단에 작성.
- img 태그에는 한글 alt 속성 필수.
- 약어보다는 명시적인 표현 사용.
- 함수는 표현식으로 선언, 콜백에는 화살표 함수 사용.
- 컴포넌트는 export default, 다른 요소는 export로 내보냄.

### Naming

- 컴포넌트 파일: PascalCase. 예: Header.jsx.
- 비컴포넌트 파일: camelCase. 예: fetchApi.js.
- 속성명과 변수명: camelCase.
- 상수: 영문 대문자, snake_case. 예: MAX_HEIGHT.
- 이름은 직관적이고 20자 미만.
- 함수명은 동사+명사 구조.
- boolean 변수: is 또는 has 접두사 사용.
