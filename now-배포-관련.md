1. `now` 명령으로 배포된 것은 `little-jesus.now.sh` 도메인에 바인딩이 되지 않는다
1. 깃헙의 master 브랜치로 푸시된 것들만 배포가 되는 것 같은데.. 간혹 배포가 안되는 경우도 있다.
    - 특별히 터미널에서 `git push origin master` 로 올리면 배포가 잘 안되는 것 같다
1. vscode 에서 푸시를 하는 경우에는 배포가 잘 되는 거 같음
1. 깃헙에서 develop 브랜치로 PR을 올리고 머지하면 해당 develop 브랜치만 배포가 되고 기존 `little-jesus.now.sh` 도메인은 기존 master 배포 버젼을 바라보더라
1. 로컬 develop 을 원격develop 으로 푸시했는데 해당 브랜치가 배포되고, master쪽은 머지하고 푸시했는데 master 브랜치는 배포가 안되었다. 모냐 이거 거지같네; 일관성이 없어.. 아무래도 now 쪽 버그 같은데 이거는.. 😭 
1. 다시 좀 보니, 두개의 브랜치가 조금? 겹쳐져서 올라갈 경우 한발 늦은? 브랜치는 배포가 안되는 것 같음. 그냥 별도로 다른 시간에 각 브랜치를 하나만 푸시를 하면 해당 브랜치만 배포가 잘 되는 거 같음. 
    - 가장최근 푸시가 이전 배포와 겹치면 최신 푸시의 배포는 자동으로 취소된다고 여기 써있네 https://zeit.co/docs/configuration/#git-integrations/github-autojobcancelation