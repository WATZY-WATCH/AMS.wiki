## Project Workflow
1. `git pull` 로 현재 master branch 내용 로컬 저장소로 가져오기.
2. `git checkout -b [브랜치명]`으로 작업할 기능 브랜치 생성.
3. 작업 완료 후, push `git push origin [브랜치명]` -> merge -> delete branch
4. pull request `merge`할 때 제목 pull request와 동일하게 맞추기.

### 저장소에 잘못된 파일 / 디렉토리 올렸을 때
__`--cached` 옵션 제거 시 로컬에서도 삭제__
1. `git rm [파일명] --cached` - 파일 삭제
2. `gir rm -r [디렉토리명] --cached` - 디렉토리 삭제
3. `git add -u` 으로 삭제한 파일만 tracked로 변경
4. `git commit -a` 으로 삭제한 파일만 staged로 변경

### 깃 충돌시
**대부분의 충돌은 작업하던 브랜치를 master 브랜치에 머지하는 과정에서 발생하므로 이에 따라 설명**
1. 작업하던 브랜치에 checkout 되어있는 상태인지 확인.
2. `git pull origin master` 명령어로 리모트 레퍼지토리의 master 브랜치 내용을 가져오기.
3. pull 받는 과정에서 auto-merging이 되지 않은 conflict 된 파일들 확인.
4. eclipse 에서 빨간 동그라미로 충돌 표시난 파일에서 충돌내용 확인 및 수정.
5. git add, commit, push 로 다시 리모트 브랜치에 변경사항 저장 후, pull request 머지.

## Project Convention
|파일명|Java Code|SQL|
|------|---|---|
|Snake Case|Camel Case|Snake Case|

