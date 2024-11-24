## 목표

- react를 처음 접하는 만큼, 기본적인 개념을 학습하고 프론트엔드의 기본적인 프로토타입을 만들어 보기

# React 학습

## 개요

> 웹 및 사용자 인터페이스를 위한 라이브러리
> 

## 주요 개념

### 컴포넌트

- 고유한 로직과 모양을 가진 UI(사용자 인터페이스)의 일부
- 대부분 편의성을 위해 jsx 문법을 사용
- 컴포넌트는 여러개의 jsx 태그를 반환할 수 없기 때문에, 여러 요소들을 반환해야하는 경우 `<div></div>` 태그로 감싸거나 `<></>` 와 같이 fragment로 감싸야 한다.
- 이전에는 class 문법을 사용하기도 하였으나, 현재는 전부 함수로 작성되고 있다

기본적인 구조

```jsx
function MyButton() {
  return (
    <button>I'm a button</button>
  );
}
```

### jsx

- JSX에서는 항상 태그를 닫아야 한다.
- 중괄호를 사용하면 안에 자바스크립트 코드를 작성할 수 있다.
- 주요 문법
    - class를 넣고 싶을 때는 className 사용
    - 변수와 같은 데이터를 넣거나 자바스크립트 코드를 쓰고 싶다면 중괄호(`{}`) 사용
    - style을 넣고 싶을 때는 style = `{{스타일명: ‘값’}}` 과 같이 이중 중괄호 사용

### State

- 변경되는 데이터에 따라 html을 자동으로 재랜더링 하고싶을 때 사용한다.
    - 변경되는 일이 없거나, html에 표기할 필요가 없는 데이터는 일반적인 js 변수에 저장해도 된다.
- 주로 부모 컴포넌트, 즉 상위에서 선언해서 사용하는 경우가 많다.

기본적인 사용구조

```jsx
const [count, setCount] = useState(0);
```

### Hook

- useState()와 같이 use로 시작하는 함수를 Hook이라고 한다.
- Hook은 다른 함수보다 더 제한적이다. 컴포넌트(또는 다른 Hook)의 상단에서만 Hook을 호출할 수 있다.
- 대표적인 내장 Hook들
    - useState()
    - useEffect()

### Props

- 자식 컴포넌트에서 부모 컴포넌트의 state를 가져와서 사용하고 싶을 때 props(~=파라미터)로 전달받아서 사용할 수 있다.

## 핵심 사용 케이스

### **동적인 UI를 만드는 step**

1. html css로 미리 UI 디자인을 다 해놓고

2. UI의 현재 상태를 state로 저장해두고

3. state에 따라서 UI가 어떻게 보일지 조건문 등으로 작성

### 리액트 라우터

- 라우팅을 간편하게 만들어주는 외부 라이브러리

### useEffect()

- 컴포넌트의 life cycle
    -  mount
        - 컴포넌트가 페이지에 장착된다
    - update
        - 컴포넌트가 업데이트 된다
    - unmount
        - 컴포넌트가 제거된다

- 컴포넌트 life cycle이 바뀔 때 간섭을 할 수 있다.
    - useEffect() 훅
        ```js
        useEffect(() => {
            // 실행할 코드(mount, update시 실행됨)
        }, [의존성 배열]);
        ```

- useEffect를 쓰는 이유
    - 실행 시점이 다르다
    - useEffect 안에 있는 코드는 html 렌더링이 다 된 후에 실행된다.

- useEffect를 쓰면 좋은 상황들(시간이 오래 걸리는 작업에 유리)
    - 어려운 연산
    - 서버에서 데이터 가져오기
    -  타이머 장착하기


# React-Flow를 이용한 프로토타입

### 개발 환경

- react + vite
- javascript

### 프로토타입

- docker 환경 정보를 기반으로 커스텀 아이콘 노드 그려주기

![frontend-prototype](https://github.com/user-attachments/assets/8d777c29-c2fa-4407-90bb-4cbe58881dbc)
