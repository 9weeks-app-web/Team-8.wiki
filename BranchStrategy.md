# Branch strategy

## Overview

- github-flow를 기반으로 합니다.
- main 브랜치는 항상 배포 가능한 상태로 유지합니다.
- develop 브랜치를 중점으로 테스트 및 병합을 진행합니다.

## GitHub Flow

- issue 생성 : 작업 시작 전, issue 탭에서 이슈를 생성합니다.

- 새 branch 생성: 생성한 issue 화면에서 branch를 생성합니다. branch 명명은 다음과 같은 규칙을 따르며 작업 내용을 명확하게 반영해야 합니다.

  - Feature : 기능 추가
    `feature/<작업 내용> #<이슈번호>`
  - Bugfix : 버그 수정
    `bugfix/<작업 내용> #<이슈번호>`
  - Docs : 문서 작업
    `docs/<작업 내용> #<이슈번호>`
  - Refactoring : 리팩토링
    `refactor/<작업 내용> #<이슈번호>`
  - Test : 테스트 추가 또는 수정
    `test/<작업 내용> #<이슈번호>`
  - Hotfix : 핫픽스
    `hotfix/<작업 내용> #<이슈번호>`

- 변경 사항 커밋: 작업 중인 브랜치에 변경 사항을 가능한 자주 커밋합니다. 커밋 메시지는 변경 내용을 명확하게 설명해야 하며 [커밋 컨벤션](https://github.com/9weeks-app-web/Team-8/wiki/CommitConvention)을 준수해야 합니다.

- 풀 리퀘스트 열기: 작업이 완료되면, 변경 사항을 develop 브랜치로 병합하기 위해 풀 리퀘스트를 엽니다. PR은 한명 이상의 approve를 거쳐야 병합할 수 있습니다.

- 코드 리뷰: PR을 approve 하려는 팀원은 PR의 코드에 대해서 코드 리뷰를 진행합니다.

- 병합: 리뷰를 통과하면, 풀 리퀘스트를 develop 브랜치에 병합합니다.

- 배포: 주기적으로 develop 브랜치를 main 브랜치로 병합히며, main 브랜치는 배포가 가능한 안정적인 상태여야만 합니다.
