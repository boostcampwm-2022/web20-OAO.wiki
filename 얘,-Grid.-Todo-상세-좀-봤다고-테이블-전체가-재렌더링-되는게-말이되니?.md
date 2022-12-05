Grid의 구조를 잘못 짜게 된다면 Table 뿐만 아니라 다른 컴포넌트 개발 시에도 영향을 끼칠 수 있다는 서론이 담길 예정이며,
이를 Table, flex로 개선하면서 Todo의 상세보기 렌더링 범위가 줄어드는 내용을 적을 예정입니다. 
관련 이슈 [feat: tableRowHeader 클릭 시 렌더링 범위 축소 #170
](https://github.com/boostcampwm-2022/web20-OAO/issues/170)

# 렌더링 성능 차이 : Todo List에 Todo 20개 기준
## 구조 변경 전
![image](https://user-images.githubusercontent.com/97649363/205690798-c4a45437-c3f0-4cc9-8573-b1b09ce5ce9a.png)
![image](https://user-images.githubusercontent.com/97649363/205690846-b1379586-d878-4379-9fc6-6781439b62ca.png)

## 구조 변경 후
![image](https://user-images.githubusercontent.com/97649363/205690752-b76dc859-f4b9-401f-8b99-adaeb61ddf2d.png)
![image](https://user-images.githubusercontent.com/97649363/205690771-be6814a3-7e3a-4879-87cb-d10102738d35.png)
