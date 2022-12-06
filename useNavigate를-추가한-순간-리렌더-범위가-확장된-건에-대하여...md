## 문제를 직감하게 된 계기
<image width="300" src="https://user-images.githubusercontent.com/39304306/203799003-70c37356-6cbb-4f09-b84f-dff7d42fa7fa.png">
<img width="300" alt="스크린샷 2022-11-24 오후 10 42 01" src="https://user-images.githubusercontent.com/39304306/203799213-5865e465-f3cc-45f3-881b-55e9c1371e82.png">

### 🧐 리렌더 범위가 다른 것이 보이십니까

## 1번 코드
```tsx
const Header = (): ReactElement => {
  const [login, setUserLogin] = useAtom(loginStateAtom);

  return (
    <Wrapper>
      <FlexGrow3>
        <Button context={<img src={LongLogo} />} />
      </FlexGrow3>
      {!login && (
        <Button
          context={<Text text={'Sign in'} fontFamily="roboto" />}
          onClick={() => setUserLogin(!login)}
          margin={'0 3vw 0 0'}
        />
      )}
      {!login && <Button context={<Text text={'Sign up'} fontFamily="roboto" />} />}
      {login && (
        <Button context={<Text text={'Sign out'} fontFamily="roboto" />} onClick={() => setUserLogin(!login)} />
      )}
    </Wrapper>
  );
};

```
## 2번 코드
```tsx
const Header = (): ReactElement => {
  const [login, setUserLogin] = useAtom(loginStateAtom);
  const navigate = useNavigate();

  return (
    <Wrapper>
      <FlexGrow3>
        <Button context={<img src={LongLogo} />}/>
      </FlexGrow3>
      {!login && (
        <Button
          context={<Text text={'Sign in'} fontFamily="roboto" />}
          onClick={() => setUserLogin(!login)}
          margin={'0 3vw 0 0'}
        />
      )}
      {!login && <Button context={<Text text={'Sign up'} fontFamily="roboto" />} />}
      {login && (
        <Button context={<Text text={'Sign out'} fontFamily="roboto" />} onClick={() => setUserLogin(!login)} />
      )}
    </Wrapper>
  );
};

```

#### 차이가 보이시나요..?

- `const navigate = useNavigate();` 코드를 추가한 순간부터 리렌더 범위가 확장되었습니다.
  - Header 컴포넌트 내부가 리렌더되지 않았는데, 갑자기 `Header` 컴포넌트가 리렌더 되기 시작했어요..

### 이유를 아시는 분 제보 부탁드립니다..
  ㄴ 범인 찾았습니다. [useNavigate custom하기](https://shallowdepth.online/posts/2022/04/why-usenavigate-hook-in-react-router-v6-triggers-waste-re-renders-and-how-to-solve-it/?utm_source=devto&utm_medium=canonical)


### Link Element 사용 시 리렌더 범위 축소되는 것 확인
_- 감사합니다 준태님_

```tsx
const Header = (): ReactElement => {
  const [login, setUserLogin] = useAtom(loginStateAtom);

  return (
    <Wrapper>
      <FlexGrow3>
        <Link to="/">
          <Button context={<img src={LongLogo} />} />
        </Link>
      </FlexGrow3>
      {!login && (
        <Button
          context={<Text text={'Sign in'} fontFamily="roboto" />}
          onClick={() => setUserLogin(!login)}
          margin={'0 3vw 0 0'}
        />
      )}
      {!login && <Button context={<Text text={'Sign up'} fontFamily="roboto" />} />}
      {login && (
        <Button context={<Text text={'Sign out'} fontFamily="roboto" />} onClick={() => setUserLogin(!login)} />
      )}
    </Wrapper>
  );
};

```

- `react-router-dom`의 Link도 FE 상태가 날아가지 않음.
```
A <Link> is an element that lets the user navigate to another page by clicking or tapping on it.
In react-router-dom, a <Link> renders an accessible <a> element with a real href that points to the resource it's linking to.
This means that things like right-clicking a <Link> work as you'd expect.
You can use <Link reloadDocument> to skip client side routing and let the browser handle the transition normally (as if it were an <a href>).
```
- Link Component는`<a href>`처럼 페이지 이동을 할 수 있도록 하며, **상태가 유지됨!**
- 다만, 페이지 이동 시 검증 등 추가 로직이 들어가거나, 어떤 함수의 결과로 페이지 이동이 발생해야 하면 `useNavigate`, 아닌 경우에는 `Link` Component를 사용하는 것이 좋다.

<img width="500" alt="스크린샷 2022-11-25 오후 4 00 19" src="https://user-images.githubusercontent.com/39304306/203920734-62b6fc96-3de7-456b-a97d-7502cec0d779.png">


- 참고자료
  - https://reactrouter.com/en/main/components/link
  - https://velog.io/@seokkitdo/React-Link-useNavigate