# Git 에서 자주 사용하는 명령어 모음

## git configuration 확인
```
   > git config --global user.name
   > git config --global user.email
```

## git 원격 저장소 확인
```
   > git remote -v
```

## git 원격 저장소 추가
```
   > git remote add origin {깃헙 리포지토리 url}
```
간단하게 요약하자면 아래 세줄? 하단에 자세히 써놨습니다.
```
 git fetch origin --prune
 git merge origin/develop
 git commit -m "~" 
``` 
 또는 git commit 하고 엔터 후 첫 줄에 ## EDIT~
 (# 두개 하시면 # 하나로 들어가는 거 같아요 제 기억에 ㅋㅋ)
 다음줄부터 쓰시는거는 description으로 들어갑니다.


## git branch 
 - 브랜치 생성
 `git branch {브랜치 이름}`
 - 브랜치 확인
 `git branch`
 - 브랜치 변경
 `git checkout {변경할 브랜치 이름}`
 - 로컬 환경에서 변경된 파일 확인

## 파일 
 git add -i
 - 변경된 파일 스테이징
 * 전체를 한번에
 git add .
 * 일부 파일만 (git add -i 사용 말고)
 git add {파일 path/파일명}
 Ex) Git add lib/ui/main/main.dart
 * 일부 파일만 (git add -i 사용 해서)
 git add -I
 2 (또는 4)
 원하는 파일 스테이징

## 커밋

  - git 상태확인
 git status
 - 스테이징 된 파일 커밋
 * 커밋에 제목만 쓸 거라면,
 git commit -m "~"
 * 커밋에 디스크립션도 달 거라면,
 git commit [엔터 치면 vi 입력창 뜹니다]
   i (치자마자 insertion 모드로 변경되며 원하는 문구 넣을 수 있습니다)
   첫줄에 ## ADD - 무슨 파일 추가
   다음줄부터
   - 메인 페이지 추가
   - 상세보기 추가
 다 입력하셨으면, 키보드에서 esc키 누르고, :x 입력하고 엔터치시면 됩니다.

## Fetch
 git fetch origin --prune

## Merge
 git merge origin/develop
 여기서 충돌난다면, 충돌난 파일들 확인하고, 고치고, 다시 add 후 commit
 - 커밋을 푸시 (내부저장소에서 원격저장소로 코드 업로드)
 git push origin {feature/브랜치명}
 - 푸시하셨으면 github 오셔서 pull request 하시고, merge 하시면 됩니다.
 - Merge 후, 내부 저장소로 돌아와,
 - Develop 브랜치로 이동
 git checkout develop
 - 풀 (원격 저장소에서 내부저장소로 코드 가져옴)
 git pull origin develop
 - 기존 브랜치 삭제
 git branch -d {feature/삭제할 브랜치 명}
 - 새로운 기능을 담당할 브랜치 생성
 git branch {feature/브랜치 명}
 - 브랜치 이동
 git checkout {feature/새로 만든 브랜치 명}
 열심히 코딩 후 해당 과정 반복하시면 됩니다.