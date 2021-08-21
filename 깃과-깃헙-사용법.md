## 아모모 프로젝트를 위한 깃과 깃헙 사용하는 방식

- 다른 분들과 실제로 협업하며 꼬이고 브랜치 섞이는 과정들을 담을 수가 없어서 최대한 그런 상황들을 가정하고 했습니다.   
- 그래도 실제로 일어나는 일들과는 달리 굉장히 이상적일 수 밖에 없는 사용법이에요  
- 깃 사용하시면서 문제생기시면 언제든 말해주세용 같이해결해요!  
- [📺 유튜브 영상](https://youtu.be/R5W9xl_wTnE)

---

지금부터 프로젝트를 생성하고,
깃, 깃헙을 연결하는 과정을 기록할 거에요

먼저 vscode를 열어주시고
프로젝트를 생성해주세요!

저는 vue 프로젝트를 생성할게요

이미 git-test라는 폴더를 만들어놨고 여기에 프로젝트를
생성할거에요 ㅋㅋ

vue-cli가 안깔려있어서 설치중입니다. ㅋㅋ
그러고 이제 vue로 프로젝트 만들고 있는 거겠죠
꽤 오래걸리네요? ㅜㅜ

이제 vue 프로젝트가 완성됐어요
vue는 자체적으로 git 을 지원하기 때문에,
프로젝트가 생성과 동시에 .gitignore 파일이 생성되네요 ㅋㅋㅋ

이제 git initialize 해줄게요

이제 프로젝트 폴더에서 .git 파일을 확인 할 수 있을거에요

그러고 깃 설정해줄게요

git config —global user.name {user name}
git config —global user.email {user email}

자 이정도 설정하면 됐을 거 같아요?


그러고 이제 브랜치 분리를 해야돼요

1. develop (default, 나무를 큰 프로젝트로 생각하면 나무의 몸통이 될 브랜치로, 오류가 없이 기능이 완료된 브랜치들이 합쳐지는 브랜치 입니다)
2. feature (각 기능별로 추가/삭제할 브랜치)
3. master (배포시에만 사용할 develop보다 더 안전하고, 기능 검사가 완료된 브랜치로, 검증된 코드만 올라갈거에요)


프로젝트 생성후에는 커밋 한번해줘야 돼요

git 상태 확인 => git status
git branch 확인 => git branch

현재 master 밖에 없죠
하지만 저희는 검증된 코드는 develop 브랜치에 올릴거기에
develop 브랜치를 생성해줍니다

안전하게 branch 이동 => Git checkout {branch 명}

저희는 이제 develop 로컬 브랜치로 이동했어요
이제 원격저장소(github)과 연결해야 겠죵?


— 원격 저장소 url 확인
> git remote -v

암것도 없으니 추가해줄게요
> git remote add {별칭, 주로 origin 씀} {repo url}
ex) > git remote add origin https://github.com/amomo-dev/git-test.git

이제 저장소 확인이 아주 잘 되네요!

commit 한 내용을 원격저장소에 올려줄(push) 할 거에요
> git push {별칭 , 저는 origin으로 했네요} {branch}
ex) > git push origin develop

아앗 git 위치를 잘못 잡았었네요 ㅋㅋ
git init을 다시 설정할게요


자 이제 github(remote 저장소)에 프로젝트가 예쁘게 들어온 모습이에용

이제 여기서
만들 기능을 추가하고 develop에 머지하는 과정을 같이할게용


— git 기능용 branch 생성
> git branch feature/{원하는 기능 명}
ex) > git branch feature/home-ui


변경사항 적용 후 확인
> git status

git add 를 통해 home.vue파일을 staging 시켰어요
이제 여기서 commit 을 해주고 push 를 통해 원격저장소에 올리면 돼요.

————————————————————————

커밋할 때 커밋메시지 작성방법이 여러가지인데 
그 중 3개를 소개할게요

1. git commit
   - 바로 vi창으로 들어가지며 해당 화면에서 commit title 과 commit description을 작성할 수 있어요

2. git commit -m "# ADD - 홈 화면"
   - 간략하게 타이틀만 작성할 수 있어요

3. git commit -m "# EDIT - 홈 버튼 추가" "홈 우측상단에 로그인을 위한 버튼 추가"
 - 간략하게 타이틀과 description을  작성할 수 있어요
- 이게 지금 제 mac에서는 안먹히네요 ㅋㅋ

————————————————————————



흠 git 창에서 #이 주석처리가 되니 일단 여기서 안할래요 ㅋㅋ

원하는 홈기능이 아직 온전히 완성이 안됐으면
PR(pull request)를 올리지 않고,
계속 해당 브랜치에서 작업하셔도 돼요.

일단 저는 바로 pr 올려볼게요

코드 리뷰어를 설정할 수 있어요.
코드 리뷰를 원하시면 저희 멤버를 설정해놓고
리뷰 후에 develop과 머지를 완료할 수 있어요

하지만 저희는 그 과정을 진행할지 안할지 모르니
일단 넘어갈게요



이제 기능이 완료됐으니 사실 저 브랜치가 필요가 없어요
delete 해줄건데
자동화 해놓을게요 (했어요)


자 이제 로컬에서 다른 브랜치를 파서 작업할건데
다른 팀원분들이 작업한게 develop에 올라와 있을 수 있어요


흠 원래 아까 feature/home-ui branch PR 하기 전에 했어야 하는 일련의 과정을 해볼게요

> Git fetch origin —prune
> git checkout develop
> git merge origin/feature/home-ui

현재 머지할게 없다고 나오는 것 진짜 없기 때문이에요 가장 최신 코드이기 때문에 ㅋㅋ

하지만 머지하다가 conflict가 발생하면
conflict 를 해결하고
> git merge —continue를 해주시면 됩니다.

그러고 
> git checkout feature/home-ui
로 넘어오셔서
> git add .
> git commit -m "# MERGE - 홈 화면"
> git push origin feature/home-ui

해주시면 돼요

————————————————————————

저는 변경사항이 없기 때문에 새로운 브랜치를 파서 할거에요

일단 다시 feature/home-ui 브랜치에서 작업이 끝나고 github에서 develop 브랜치로 코드까지 합친 상태라고 가정할게요.

> git checkout develop
> git pull origin develop
 (pull 은 fetch+merge라고 생각하시면 돼요)

그럼 로컬 브랜치 develop 또한 GitHub develop 브랜치의 가장 최신코드로 업데이트 되게 됩니다.

여기서 브랜치를 새로 팔거에요
그전에 기존 브랜치를 지워줍니다

> git branch -d feature/home-ui

브랜치 확인
> git branch

잘 지워졌죵?

> git branch {새 기능}
ex) > git branch feature/login

> git checkout feature/login

하 또 깜빡했는데 pr 올리기 전에 develop 브랜치에서 최신 코드를 받아와야해요 ㅋㅋ

암턴 깃과 깃헙은 이렇게 사용하시면 됩니다.

사용하시면서 모르시는거 있으시면 말씀해주세요!!!!!

기존 깃헙 프로젝트를 로컬로 가져오는 것은!
> [git clone](https://technote.kr/352)을 확인하세요!

