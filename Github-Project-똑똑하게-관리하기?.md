## 편한듯 편하지 않은 Github Project 사용. 어떻게 하면 편하게 만들 수 있을까?

### 문제점

1. Github Issue 생성시 자동으로 프로젝트와 연동할 수 없음. (라벨, 프로젝트, 마일스톤을 수동으로 추가 해야 함)
2. Github Issue의 task list 기능으로 Issue 신규 생성 시, Issue template를 사용할 수 없음.

### 가능한 해결법

1. Github Issue 생성시 자동으로 프로젝트와 연동할 수 없음. (라벨, 프로젝트, 마일스톤을 수동으로 추가 해야 함)
    1. 라벨은 template에 미리 넣어 두는 것이 가능함.
    2. 이슈의 프로젝트 자동 추가 + 기본 필드 삽입은 github action으로 가능 ([marketplace](https://github.com/marketplace/actions/add-to-github-projects) 존재)
2. Github Issue의 task list 기능으로 Issue 신규 생성 시, Issue template를 사용할 수 없음.


[참고](https://www.cloudwithchris.com/blog/automate-adding-gh-issues-projects-beta/)