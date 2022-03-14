# 팀규칙

- 정해진 스케줄 잘 지키기

  | Time | Work |
  | --- | --- |
  | 9:00 ~ 9:30 | 회의 및 Ice Breaking |
  | 9:30 ~ 12:00 | Task 진행 |
  | 12:00 ~ 13:00 | 점심 시간 |
  | 13:00 ~ 17:00 | Task 진행 |
  | 17:00 ~ 18:00 | 코드 리뷰 및 merge |
  | 18:00 ~ 20:00 | 저녁 시간 |
  | 20:00 ~ 22:00 | - DevLog or Error Handling 작성 <br> - (Optional) 태스크 추가 진행 |

- 각자 할당한 Task가 완료 후, 가능하면 다른 팀원의 태스크에도 도움을 줄 수 있게 노력하기

- 휴식 시간
  - Task 진행 시간 30분마다 휴식시간 5분 누적
  - 개인: 누적된 휴식시간 동안은 자율로 휴식
  - 포지션 / 팀 단위로 휴식 시간 공유
      
- DevLog & Error Handling
  - DevLog
    - 오늘 뭐했는지 내일 할일은 무엇인지 다른 사람들도 알아볼 수 있게 적기
    - 간단하게 작성해도 되나, 정해진 카테고리에 맞춰서 되도록이면 내용을 채울 것
  - Error
    - 에러 해결이 됐다면 라벨에 Completed 그렇지 않다면 In Progress 라벨 붙이기
    - 다른 팀원이 봐도 상황 파악, 핸들링한 방법에 대해 인지할 수 있게 작성하기

# Lint(코드작성) 및 네이밍 규칙

- **Prettier** Extension을 기준으로 작업
- space는 두 칸
- `var`는 사용하지 않기
- 키워드 다음엔 스페이스 한 칸
- 문장 끝에는 세미 콜론 마무리
- 괄호 및 줄 띄움 등은 merge 시 다같이 보면서 진행  
  
  > [https://standardjs.com/rules.html](https://standardjs.com/rules.html) 참조

- **네이밍 규칙**  
  - 변수명  
    - camelCase  
  - 컴포넌트 파일명 / 클래스  
    - PascalCase 
  - 컴포넌트가 아닌 파일명  
    - camelCase 

# 커밋 메시지 규칙

- Pascal Case, 띄어쓰기 허용
- 포지션, Tag 내용에 맞추고 Task 부분은 간단명료하게 작성
  - 예시 : `[Front]_(Tag)_Task(내용)`
- Tag  

  | 태그이름 | 설명 |
  | --- | --- |
  | Feat | 새로운 기능을 추가할 경우 |
  | Fix | 버그를 고친 경우 |
  | HotFix | 급하게 치명적인 버그를 고치는 경우 |
  | Refact | 코드 리팩토링 |
  | Comment | 필요한 주석 추가 및 변경 |
  | Docs | 문서를 수정한 경우 |
  | Env | 환경 설정 관련 (패키지, 모듈 수정) |
  | Rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만 하는 경우 |
  | Remove | 파일 혹은 폴더를 삭제하는 작업만 수행한 경우 |
  |  |  |

# 브랜치 이름 형식

  |종류|사용패턴|특징|
  |------|---|---|
  |main|main|가장 최신의 배포된 버전|
  |dev|dev|
  |feature|feature|
  |hotfix|hotfix|

# PR 규칙  

<pre>[Front / Back / Deploy] feature </pre>

<pre><code>### PR 타입
- [ ] 기능 추가
- [ ] 기능 삭제
- [ ] 기능 수정 
- [ ] 의존성, 환경 변수, 빌드 업데이트

### 반영 브랜치
- [ ] feature/기능별 -> dev

### 변경 사항

</pre>

# node & npm 버전 통일
- Node v16.14.0
- NPM v8.3.1
- 나머지 필요한 스택은 Package 업데이트 상태에서 설치되는 최신 버전으로 유지