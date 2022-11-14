# OaO 환경설정 A to Z

## 선행학습자료
### Package Manager
- Yarn

> **참고자료** - [참고](https://heropy.blog/2017/11/25/yarn/)

### Essential for React Build
- TypeScript
- React
- Vite

> **Vite에서 Asset과 Public 폴더의 차이는?** <br> Asset은 번들링 시에 loader를 거쳐갈 파일들이 위치한다. Public은 그냥 해당 폴더에 위치한 상태 그대로 제공될 파일들이 위치한다.

> **Vite는 빌드시 TypeScript 타입 체크를 별도로 수행하지 않는다.** <br> 원한다면 빌드 이전에 `tsc --noEmit` 명령어로 별도의 타입체크  과정을 거쳐야한다.

> **Vite에서는 Babel을 안쓰나요?** <br> 쓸 수 있고, 하위호환성이 필요하다면 여전히 Babel을 사용해야한다. 다만 Vite가 기본적으로 ESmodule을 지원하는 브라우저를 상정하고 있어서, 그런 사례가 많이 보이지는 않고, 별도의 plugin을 사용해서 Babel을 적용시킬 수 있다.

> **참고자료** <br>- [공식문서: vite](https://vitejs-kr.github.io/guide/) <br> - [참고1](https://chanyeong.com/blog/post/7)<br> - [참고2](https://velog.io/@choi-ju12g/Photorage-2-1.-React-TypeScript%EB%A5%BC-Vite%EB%A1%9C-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0%EC%8A%A4%ED%86%A0%EB%A6%AC%EB%B6%81-%EC%B6%94%EA%B0%80)<br> - [참고3](https://www.youtube.com/watch?v=cchqeWY0Nak)

### Linter and Formatter
- ESLint
- Prettier

> **참고자료** <br> - [공식문서: eslint](https://eslint.org/docs/latest/user-guide/configuring/configuration-files) <br> - [참고](https://www.daleseo.com/eslint-config/)

### Testing
- jest
- ts-jest

> **참고자료** <br> - [공식문서: ts-jest](https://kulshekhar.github.io/ts-jest/) <br> - [참고](https://jforj.tistory.com/252)

### State Management
- Jotai

### Styling
- Styled-component
- Tailwind CSS
- twin.macro [(참고)](https://blog.songc.io/react/how-to-use-tailwind/)
- Tailwind-Styled-Component

> **고민이 필요한 영역** <br> 무엇이 정답이다 할 수 없지만, `twin.macro`와 `tailwind-styled-component` 각각 70,000과 10,000의 주간 다운로드 수를 가지고 있다. 패키지 치고는 대중적이라고 하기는 어렵다. 또한, 애초에 tailwind css의 철학 자체가 css-in-js의 철학과 어느정도 충돌한다는 관점도 꽤나 있는 듯 하다. 

### Backend
- Express.js