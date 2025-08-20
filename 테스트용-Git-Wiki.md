# Ground Rule

## :white_check_mark: Clean Code

1. 코드의 의도가 드러나야 한다
2. 가독성이 좋아야 한다
3. 유지보수성과 확장성을 고려한다

---

1. The intent of the code should be clear
2. The code should be readable
3. Maintainability and scalability should be considered


## :white_check_mark: Commit Convention

| 커밋 메시지                    | 설명                    |
|---------------------------|-----------------------|
| [ADD] 로그인 페이지 UI 구현       | 새로운 기능 추가             |
| [CHANGE] 로그인 실패 시 UX 개선   | 기존 기능 변경              |
| [FIX] 회원가입 시 중복 이메일 오류 수정 | 버그 수정                 |
| [REFACTOR] 유틸 함수 구조 개선    | 코드 리팩토링               |
| [TEST] 회원가입 유닛 테스트 추가     | 테스트 코드 추가             |
| [DOCS] README 설치가이드 수정    | 문서 변경                 |
| [DEPS] react-query 설치     | 패키지, dependency 설치/제거 |

---

| Commit Message                                | 	Description                            |
|-----------------------------------------------|-----------------------------------------|
| [ADD] add login page UI                       | 	Add a new feature                      
| [CHANGE] update UX on login failure           | 	Modify an existing feature             
| [FIX] fix duplicate email error during signup | 	Fix a bug                              
| [REFACTOR] improve utility function structure | 	Refactor code                          
| [TEST] add unit tests for signup	             | Add test code                           
| [DOCS] update README installation guide       | 	Update documentation                   
| [DEPS] install react-query	                   | Install/uninstall package or dependency 


## :white_check_mark: Branch

1. `feature` 브랜치는 `Jira` 를 통해서 생성한다
2. `feature` 브랜치에서 작업 후, `gdcv-main` 브랜치로 merge 한다
3. `gdcv-main` 브랜치에서 `main` 브랜치로 병합한다
4. `feature` 브랜치는 개발이 종료된 후 삭제한다
5. `gdcv-main` 브랜치는 삭제하지 않는다

---

1. `feature` branches are created through `Jira`
2. After working on the `feature` branch, merge it into `gdcv-main`
3. Merge from `gdcv-main` into `main`
4. Delete the `feature` branch after the work is completed
5. Do not delete the `gdcv-main` branch


## :white_check_mark: PR template

- Title should contain Task Number 
- ex) [HSONE-2513] Update UI on login failure

`.github/PULL_REQUEST_TEMPLATE.md`

```text
## Related Task
ex) HSONE-2513, GHVSONE-3322

## Task Description
Briefly describe the work done in this PR.

## Review Requirements (Optional)
If there are specific parts you would like the reviewer to pay attention to, please write them here.
```



## :white_check_mark: PR & Review

1. PR 은 적어도 하나의 리뷰를 받아야 승인된다
2. 리뷰는 명확한 근거를 가지고 한다. 단순히 "좋다" "나쁘다" 라고 리뷰하지 않는다
3. 깃 이모지와 같은 도구를 사용하여 친절하게 리뷰한다

---

1. A PR must have at least one review, and merging is only possible when approved
2. Reviews should be based on clear reasoning, not just "good" or "bad."
3. Use tools like Git emojis to review kindly [gitmoji](https://gitmoji.dev/) :fire: :bug: :sparkles: :green_heart:


