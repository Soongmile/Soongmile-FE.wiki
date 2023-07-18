### Github Rule
1. Task마다 Issue 생성
   - [#이슈번호] [Task/Epic/Story] 할 일
2. Issue에 해당하는 branch 생성
3. 작업
4. Pull Request 작성하기
   - [#이슈번호] 한 일
5. 리뷰
6. Pull Request Merged
7. Issue Close

### PR Rule
- 기능 단위로 PR 날리기
- PR Template 사용
   - 타이틀
   - 작업사항
   - 변경로직
   - 필요한 후속 작업
   - 실행 화면
- 상호 리뷰 태그 걸면 1일 안에 해주기

### Commit Rule
- 커밋 컨벤션 사용
   - feat: 새로운 기능 추가
   - fix : 버그 수정
   - design : ui 디자인 변경 및 추가
   - style : 코드 포맷 변경, 세미콜론 누락, 코드 수정이 없는 경우
   - refactor : 코드 리팩토링
   - comment : 주석 추가 및 변경
   - remove : 파일 삭제 작업만
   - chore : 빌드 업무 수정, 패키지 매니저 수정 등등

### Branch Rule
- Git Flow
   1. Issue를 생성한다. // 작업의 단위, 번호 부여
   2. Issue의 Feature Branch를 생성한다. // ex - feat/#이슈번호
   3. Add - Commit - Push - Pull Request 의 과정
   4. Pull Request가 작성되면 다른 팀원이 Code Review를 한다.
   5. Code Review가 완료되고, 다른 팀원이 Approve 하면 Pull Request 작성자가 develop Branch로 merge 한다. // Conflicts 방지
   6. 다른 팀원은 merge된 작업물을 pull하고 다시 각자 맡은 작업을 이어나간다.
