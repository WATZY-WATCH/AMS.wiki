## Project Workflow
1. `git pull` 로 현재 master branch 내용 로컬 저장소로 가져오기.
2. `git checkout -b [브랜치명]`으로 작업할 기능 브랜치 생성.
3. 작업 완료 후, push `git push origin [브랜치명]` -> merge -> delete branch
4. pull request `merge`할 때 제목 pull request와 동일하게 맞추기.

### 깃 충돌시
1. `git status`로 충돌난 파일 확인 (Unmerged paths: both modified : [파일명] 확인)
2. `git rm [파일명] --cached`
3. `git status`로 Unmerged paths가 없어졌는지 확인
4. `git add * -> commit -> push origin [브랜치명]` -> merge -> delete branch
5. `git checkout master` -> `git pull` 이후 제대로 머지됐는지 확인

### 팀원이 이미 merge 했을 때 (작업한 부분 겹칠 때)
1. `master` 브랜치로 이동한 뒤 `git pull` / `git push`에서 충돌난 [파일명] 확인
2. `git status`로 [파일명]확인후, `use "git [명령어] <file>..."`의 명령어로 해결
3. `git pull` 이후 `git checkout -b [브랜치명]`으로 브랜치 생성후 add , commit, push , merge

## Project Convention
|파일명|Java Code|SQL|
|------|---|---|
|Snake Case|Camel Case|Snake Case|

