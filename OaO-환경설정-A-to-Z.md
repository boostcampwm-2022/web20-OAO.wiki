[개발 환경 설정 notion](https://windy-armchair-4e7.notion.site/3d6913f269e74b458cf4cedfa976ff93)

# 💡 React-Typescript 프로젝트 생성

```bash
npm i -g yarn # yarn global 설치
yarn create vite client --template react-ts
cd client
```

![image.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3114e13e-4d30-4742-ace4-d02ffbff87e3/image.png)

```bash
yarn # client 내 패키지 설치
```

![image (1).png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0d15dac1-980d-4795-846c-25dd8c843e23/image_(1).png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8a3bef11-2ed8-4085-afd0-7c70c4776bcb/Untitled.png)

# 💡 기본 템플릿 파일 수정

하위 내용은 `client` 폴더 안에서 진행함

## ✔️ 파일 내용 수정

### `index.html`

```html
<!DOCTYPE html>
<html lang="kr">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>OaO</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

### `src/App.tsx`

```tsx
// src/App.tsx

function App() {
  return <div>Hello World!</div>
}

export default App;
```

## ✔️ 파일 내용 비우기

`src/index.css` 내용 삭제 : *! 파일은 삭제하지 않음*

## ✔️ 파일 삭제

`src/App.css` 파일 삭제

`src/assets` 폴더 비우기

`public` 폴더 비우기

## ✔️ 결과 사진

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2299a5f5-4d28-4419-bea9-a43fdad610da/Untitled.png)

# 💡 eslint, prettier 설정

## ✔️ eslint 추가

```bash
yarn add eslint -D
yarn eslint --init

? How would you like to use ESLint?
❯ To check syntax, find problems, and enforce code style

? What type of modules does your project use?
❯ JavaScript modules (import/export)

? Which framework does your project use?
❯ react

? Does your project use TypeScript?
❯ Yes

? Where does your code run?
❯ browser

? How would you like to define a style for your project? ❯ Answer questions about your style

? What format do you want your config file to be in?
JavaScript

? What style of indentation do you use?
❯ space

? What quotes do you use for strings?
❯ single

? What line endings do you use? … 
❯ Unix

? Do you require semicolons? 
❯ Yes

✔ Would you like to install them now?
❯ Yes

✔ Which package manager do you want to use?
❯ yarn
```

## ✔️ airbnb eslint

[[eslint-config-airbnb](https://www.npmjs.com/package/eslint-config-airbnb)](https://www.npmjs.com/package/eslint-config-airbnb)

```bash
npx install-peerdeps --dev eslint-config-airbnb

It seems as if you are using Yarn. Would you like to use Yarn for the installation? (y/n)
=> y
```

[[eslint-config-airbnb-typescript](https://www.npmjs.com/package/eslint-config-airbnb-typescript)](https://www.npmjs.com/package/eslint-config-airbnb-typescript)

```bash
yarn add -D eslint-config-airbnb-typescript
```

### `.eslintrc.cjs`

- **root 추가**
    - oao 작업영역에서 lint 사용을 위해서 `"root": true` 추가
- **extends** : *순서유의*
    - `"airbnb"`, `"airbnb-typescript"`, `"airbnb/hooks"`추가
    - `"eslint:recommended"`를 제거
- **parserOptions**
    - `tsconfigRootDir: __dirname`, // 추가
    - `project: "./tsconfig.json"`를 추가
- **rules**
    - `indent: ["error", 2]`4에서 2로 수정

```json
// .eslintrc.cjs
module.exports = {
  root: true, // 추가
  env: {
    browser: true,
    es2021: true,
  },
  extends: [
    "airbnb", // 추가
    "airbnb-typescript", // 추가
    "airbnb/hooks", // 추가
// **** 삭제 "eslint:recommended" ****
    "plugin:react/recommended",
    "plugin:@typescript-eslint/recommended",
  ],
  overrides: [],
  parser: "@typescript-eslint/parser",
  parserOptions: {
    ecmaVersion: "latest",
    sourceType: "module",
    tsconfigRootDir: __dirname, // 추가
    project: "./tsconfig.json", // 추가
  },
  plugins: ["react", "@typescript-eslint"],
  rules: {
    indent: ["error", 2], // 4에서 2로 수정
    "linebreak-style": "off",
    quotes: ["error", "single"],
    semi: ["error", "always"],
  },
};
```

### `tsconfig.json`

- **include**
    - `"./.eslintrc.cjs"`추가

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ESNext",
    "useDefineForClassFields": true,
    "lib": ["DOM", "DOM.Iterable", "ESNext"],
    "allowJs": false,
    "skipLibCheck": true,
    "esModuleInterop": false,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "ESNext",
    "moduleResolution": "Node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": ["./.eslintrc.cjs", "src"], // 추가
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

## ✔️ prettier 설정

```bash
yarn add -D prettier eslint-config-prettier eslint-plugin-prettier
```

### `.prettierrc.cjs` 파일 생성 및 수정

[[Configuration File · Prettier](https://prettier.io/docs/en/configuration.html)](https://prettier.io/docs/en/configuration.html)

```jsx
//.prettierrc.cjs custom
module.exports = {
  trailingComma: 'all',
  tabWidth: 2,
  semi: true,
  singleQuote: true,
  printWidth: 120,
  useTabs: false,
  bracketSpacing: true,
  endOfLine: 'auto',
  arrowParens: 'always',
  proseWrap: 'never',
};
```

### `.eslintrc.cjs`

- **plugins**에 `'prettier'` 추가
- **extends**에 `'plugin:@prettier/recommended'` 추가
- **rules** custom

```jsx
// .eslintrc.cjs
module.exports = {
  root: true,
  env: {
    browser: true,
    es2021: true,
  },
  extends: [
    'airbnb',
    'airbnb-typescript',
    'airbnb/hooks',
    'plugin:react/recommended',
    'plugin:@typescript-eslint/recommended',
    'plugin:prettier/recommended', // 추가
  ],
  overrides: [],
  parser: '@typescript-eslint/parser',
	parserOptions: {
    project: './tsconfig.json',
    tsconfigRootDir: __dirname,
    sourceType: 'module',
  },
plugins: ['react', '@typescript-eslint', 'prettier'], // 추가
rules: {
  indent: ['error', 2],
  'linebreak-style': 'off',
  quotes: ['error', 'single'],
  semi: ['error', 'always'],
  'react/react-in-jsx-scope': 0,
  'prettier/prettier': ['error', { endOfLine: 'auto' }],
}, // custom
};
```

# 💡 Jest

```jsx
// client 폴더에 jest 설치
yarn add -D jest @types/jest
```

### ✔️ `package.json`

- test script 추가 작성

```jsx
// package.json
...
"scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "test" : "jest"
  },
...
```

```bash
yarn add -D ts-jest
yarn ts-jest config:init
```

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d5b6a6da-8669-48f3-9829-e1c5b063a6eb/Untitled.png)

`jest.config.js` 파일이 생성된다. 

### ✔️ **파일 이름 일치하지 않을 경우 describe, it 등 jest 함수 찾지 못하는 문제 발생**

- *Error log*
    
    ```bash
    ReferenceError: module is not defined in ES module scope
    This file is being treated as an ES module because it has a '.js' file extension and '/Users/sby/Desktop/MEMBERSHIP/web20-OAO/client/package.json' contains "type": "module". To treat it as a CommonJS script, rename it to use the '.cjs' file extension.
        at file:///Users/sby/Desktop/MEMBERSHIP/web20-OAO/client/jest.config.js:2:1
        at ModuleJob.run (node:internal/modules/esm/module_job:193:25)
        at async Promise.all (index 0)
        at async ESMLoader.import (node:internal/modules/esm/loader:530:24)
        at async importModuleDynamicallyWrapper (node:internal/vm/module:438:15)
        at async requireOrImportModule (/Users/sby/Desktop/MEMBERSHIP/web20-OAO/client/node_modules/jest-util/build/requireOrImportModule.js:55:32)
        at async readConfigFileAndSetRootDir (/Users/sby/Desktop/MEMBERSHIP/web20-OAO/client/node_modules/jest-config/build/readConfigFileAndSetRootDir.js:112:22)
        at async readInitialOptions (/Users/sby/Desktop/MEMBERSHIP/web20-OAO/client/node_modules/jest-config/build/index.js:396:13)
        at async readConfig (/Users/sby/Desktop/MEMBERSHIP/web20-OAO/client/node_modules/jest-config/build/index.js:147:48)
        at async readConfigs (/Users/sby/Desktop/MEMBERSHIP/web20-OAO/client/node_modules/jest-config/build/index.js:417:26)
    ```
    

<aside>
💡 **해결 :** type이 **module**이기 때문에 확장자를 `js`가 아닌 `cjs`로 수정해준다
`jest.config.js` ⇒ `jest.config.cjs`

</aside>

### ✔️ lint error : include error

- `jest.config.cjs`를 **include**하라는 에러가 뜨기 때문에 `tsconfig.json` 의 **include**에`jest.config.cjs` 파일을 넣어준다

### ✔️ `tsconfig.json`

```jsx
{
  "compilerOptions": {
    "target": "ESNext",
    "useDefineForClassFields": true,
    "lib": ["DOM", "DOM.Iterable", "ESNext"],
    "allowJs": false,
    "skipLibCheck": true,
    "esModuleInterop": false,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "ESNext",
    "moduleResolution": "Node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": [".eslintrc.cjs", "src", "jest.config.cjs"], // 추가
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

# 💡 .gitignore 하나로 병합

[[FIX: .gitignore 파일 하나로 병합 by n-ryu · Pull Request #10 · boostcampwm-2022/web20-OAO](https://github.com/boostcampwm-2022/web20-OAO/pull/10)](https://github.com/boostcampwm-2022/web20-OAO/pull/10)

# 💡 최종 결과물

## ✔️ 폴더 및 파일

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ebf8e1c3-67bd-4ae9-ad0a-5f6270bbce54/Untitled.png)

## ✔️ `package.json`

```json
{
  "name": "client",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "test": "jest"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "@types/jest": "^29.2.3",
    "@types/react": "^18.0.24",
    "@types/react-dom": "^18.0.8",
    "@typescript-eslint/eslint-plugin": "^5.43.0",
    "@typescript-eslint/parser": "^5.43.0",
    "@vitejs/plugin-react": "^2.2.0",
    "eslint": "^8.2.0",
    "eslint-config-airbnb": "19.0.4",
    "eslint-config-airbnb-typescript": "^17.0.0",
    "eslint-config-prettier": "^8.5.0",
    "eslint-plugin-import": "^2.25.3",
    "eslint-plugin-jsx-a11y": "^6.5.1",
    "eslint-plugin-prettier": "^4.2.1",
    "eslint-plugin-react": "^7.31.10",
    "eslint-plugin-react-hooks": "^4.3.0",
    "jest": "^29.3.1",
    "prettier": "^2.7.1",
    "ts-jest": "^29.0.3",
    "typescript": "*",
    "vite": "^3.2.3"
  }
}
```

## ✔️ `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "useDefineForClassFields": true,
    "lib": ["DOM", "DOM.Iterable", "ESNext"],
    "allowJs": false,
    "skipLibCheck": true,
    "esModuleInterop": false,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "ESNext",
    "moduleResolution": "Node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": [".eslintrc.cjs", "src", "jest.config.cjs"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

## ✔️  `tsconfig.node.json`

```json
{
  "compilerOptions": {
    "composite": true,
    "module": "ESNext",
    "moduleResolution": "Node",
    "allowSyntheticDefaultImports": true
  },
  "include": ["vite.config.ts"]
}
```

## ✔️ `.eslintrc.cjs`

```jsx
module.exports = {
  root: true,
  env: {
    browser: true,
    es2021: true,
  },
  extends: [
    'airbnb',
    'airbnb-typescript',
    'airbnb/hooks',
    'plugin:react/recommended',
    'plugin:@typescript-eslint/recommended',
    'plugin:prettier/recommended',
  ],
  overrides: [],
  parser: '@typescript-eslint/parser',
  parserOptions: {
    project: './tsconfig.json',
    tsconfigRootDir: __dirname,
    sourceType: 'module',
  },
  plugins: ['react', '@typescript-eslint', 'prettier'],
  rules: {
    indent: ['error', 2],
    'linebreak-style': 'off',
    quotes: ['error', 'single'],
    semi: ['error', 'always'],
    'react/react-in-jsx-scope': 0,
    'prettier/prettier': ['error', { endOfLine: 'auto' }],
  },
};
```

## ✔️ `.prettierrc.cjs`

```jsx
module.exports = {
  trailingComma: 'all',
  tabWidth: 2,
  semi: true,
  singleQuote: true,
  printWidth: 120,
  useTabs: false,
  bracketSpacing: true,
  endOfLine: 'auto',
  arrowParens: 'always',
  proseWrap: 'never',
};
```

## ✔️ `jest.config.cjs`

```jsx
/** @type {import('ts-jest').JestConfigWithTsJest} */
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'node',
};
```


***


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