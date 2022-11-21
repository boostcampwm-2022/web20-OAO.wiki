# CI
## 1. Codecov + Jest 적용
[typescript + jest codecov 적용 사전 테스트](https://kumsil1006.tistory.com/43)

### 도입 배경
그룹 프로젝트에서 TDD를 적용했고, 애자일 방법론을 채택했기 때문에 앞으로 release가 최소 2회 남아있었다. 그래서 기능 수정/리팩토링 시 **보다 견고한 프로젝트 환경을 구성**하고 싶었다.

codecov는 PR Review를 진행할 때마다 _해당 PR이 code coverage를 100% 만족했는지 시각적으로 확인_할 수 있다는 점이 가장 매력적이었던 것 같다.

다시 말해, **최소한 TDD를 적용한 core 알고리즘에 개발자가 할 수 있는 실수를 방지하고, release된 서비스가 보다 견고할 수 있도록** 도입하게 되었다.

다만, 현재 인터넷에 나와 있는 많은 정보들이 v1에 맞추어있지만, `v3`과는 조금 차이가 있는 것 같아 혼란을 겪긴 했었다..

현재는 v1이 deprecated되어, v3을 사용하였다.

<img width="600" alt="image" src="https://user-images.githubusercontent.com/97649363/202974860-3805ec29-21bf-4b39-aeb4-aa508e543658.png">

- 위에 사전 테스트한 결과를 참고하여 진행하되, 현재 OAO Project에서는 Client 파일에 알고리즘 TDD 소스가 들어가기 때문에 디렉토리를 바꾸어서 작업함.
  - client 디렉토리에 yarn이 설치되어 있기 때문에 `cd client`를 해줘야 한다.

- 또한, github actions yml 파일에 `paths: client/**`를 추가해서 클라이언트단 소스가 변경될 때만 돌아가도록 만들었다. (클라이언트 파일만 Test 대상이기 때문)


## 2. Docker 설정
[yarn+express docker 적용 테스트](https://kumsil1006.tistory.com/44)


# CD