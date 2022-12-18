
# 도입배경
## 혹시... 당신의 경로. 못생겼다는 생각해보셨습니까?
<img width="385" alt="image" src="https://user-images.githubusercontent.com/97649363/204144601-434dd988-cbe2-4d0c-9d61-673f821628e0.png">

개발을 하면서 import문은 당연히 작성하게 된다. 당신은 매번 폴더의 경로를 보면서 ..을 찍으며 현재 파일이 있는 디렉토리를 나가는게 일상이 되어 불편함을 못느꼈을 수도 있다. 하지만 편안함과 자동화에 미쳐버린 나는 폴더 경로를 보는 행위조차 귀찮아졌다. 귀찮음, 가독성뿐만 아니라 절대경로를 사용하면 경로를 잘못 입력하거나 계산하고 있는 일이 없어질 것이다!
&nbsp;
&nbsp;
&nbsp;
# 경로가 예뻐지는 법
## vite configuration에서 alias를 만들어주기
```javascript
# vite.config.ts
import { defineConfig } from 'vite';
import { resolve } from 'path';

// https://vitejs.dev/config/
export default defineConfig({
...
  resolve: {
    alias: {
      '@components': resolve(__dirname, './src/components'),
      '@container': resolve(__dirname, './src/container'),
      '@core': resolve(__dirname, './src/core'),
      '@images': resolve(__dirname, './src/images'),
      '@page': resolve(__dirname, './src/page'),
      '@util': resolve(__dirname, './src/util'),
    },
  },
});
```
vite 환경설정 파일(vite.config.ts)에서 resovle 옵션을 지정해주어 alias를 만들어주자.
node에서 기본으로 제공해주는 path모듈의 resolve를 사용해주어 절대경로로 만들어 지정해주자!

여기까지 해주고 yarn으로 실행해주면... 페이지가 잘 뜬다 성공!!!

<img width="964" alt="image" src="https://user-images.githubusercontent.com/97649363/204145477-233155e8-1c55-4137-a0c3-432972c90e1c.png">

...? 어?

## 타스도 알려줘... 당신의 경로...
```json
// tsconfig.json
{
  "compilerOptions": {
    ...
    "baseUrl": ".",
    "paths": {
      "@": ["src/*"],
      "@components/*": ["src/components/*"],
      "@container/*": ["src/container/*"],
      "@core/*": ["src/core/*"],
      "@images/*": ["src/images/*"],
      "@page/*": ["src/page/*"],
      "@util/*": ["src/util/*"]
    }
  },
...
}
```
typescript는 컴파일단계에서 에러를 검출하는데, alias에 대한 설명을 말해주지 않는다면 해당하는 모듈을 찾을 수 없다고 에러를 뱉는다. 그까이꺼 typescript의 configuration에서도 알려주면 해결된다.

# 🚨주의 : 더 깊은 경로 일 수록 상단에 넣어주세요🚨

<img width="823" alt="스크린샷 2022-12-18 오후 11 33 21" src="https://user-images.githubusercontent.com/97649363/208304064-cd699d43-9bd4-4b36-a649-3b4ea3013b4d.png">

해당 글을 작성한 이후, VSCode에서 모듈 자동완성 기능이 정상 작동하지 않는 것을 확인했다... `src/components` 경로에 해당한다면 `@components` alias가 떠야하는데 `@`가 떠버린 것이다! VSCode는 `tsconfig.json`의 paths의 위부터 탐색해 맞는 경로가 있다면 바로 추천해준다. 현재 `tsconfig.json`의 최상단에 `src`경로를 가진 `@`가 있었기에 더 깊은 경로가 있어도 `@`로 처리해버렸던 것이다.

<img width="714" alt="스크린샷 2022-12-18 오후 11 30 29" src="https://user-images.githubusercontent.com/97649363/208303942-729bc121-dfd0-4aa4-a291-ce2629954bf0.png">

따라서  depth가 깊은 alias를 상단으로 올려주었다.

# 최종 경로 모습
<img width="399" alt="스크린샷 2022-11-28 오전 1 18 26" src="https://user-images.githubusercontent.com/97649363/204145864-7e482384-0b10-4e41-a24e-3adc02f983a1.png">

이제야 좀 이쁘고 멋져보이네😎 간단한 설정으로 당신의 경로를 이쁘게 만들어보세요!

# 참고자료
[vite 공식 문서-resolve-alias](https://vitejs-kr.github.io/config/shared-options.html#resolve-alias)

[Import Aliases in Vite](https://vueschool.io/articles/vuejs-tutorials/import-aliases-in-vite/)