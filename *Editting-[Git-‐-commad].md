Git command 활용

- origin(remote) 에서 branch 생성 후 
- local 에서 
  - $ git pull

- 
  - $ git branch -r

- 깃 설정 조회
git config --list

  - $ git log
  - $ git push

  - $ git branch
  - $ git branch -a
  - $ git checkout devlop
  - $ git pull
  - $ git branch -d 27-std-searchalgorithm

- 깃 커밋 diff 결과 같이 확인
  - `$ git log -p -2`
- 깃 커밋 수정내용 확인
  - `$ git log --stat`

- 커밋 누락 합치기
  - `$ git commit -m 'initial commit'`
  - `$ git add forgotten_file`
  - `$ git commit --amend`


- 깃 브랜치 명 변경
  - `$ git branch -m devlop develop`
  - `$ git fetch origin`
  - `$ git branch -u origin/develop develop`
  - `$ git remote set-head origin -a`
```
git rebase -i --rebase-merge 0b964de
git commit --amend
git rebase --continue
git push origin +develop
```