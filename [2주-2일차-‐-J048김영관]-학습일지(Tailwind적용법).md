# Tailwind란?

- HTML을 벗어나지 않고도 최신 웹사이트를 빠르게 구축 가능한 스타일링 기술이다.
- **개발자가 앱을 더 빠르고 쉽게 만들 수 있도록 설계된 `유틸리티 우선 프레임워크` 이다.**

## 유틸리티 우선 프레임워크?

### 유틸리티란?

- 작고 단순한 기능을 수행하는 도구나 기능을 의미한다.
- 특정 작업을 수행하도록 설계된 작은 기능단위이며, 하나의 특정 목적이나 속성을 처리하는데 집중한다.

Tailwind는 utility class를 활용하여 `class` 속성의 값들을 제공하고, 각각의 값들에 따라 스타일을 다르게 입힐 수 있는 기능을 제공한다.

즉, class의 값을 `utility` 하게 사용함으로써  개발자가 디자인 개발을 편하게 할 수 있도록 제공한다.

## React + Tailwind적용법

- Tailwind 공식문서에 따르면, Tailwind의 적용 방법은 프레임워크 별로 적용법이 다르다.

[[Framework Guides - Tailwind CSS](https://tailwindcss.com/docs/installation/framework-guides)](https://tailwindcss.com/docs/installation/framework-guides)

`Nuxt` , `Next.js` , `Angular`  등등 적용법을 위의 공식 사이트에서 확인할 수 있다.

현재는 `React` 라이브러리와 `Tailwind` 를 함께 사용할 예정이기 때문에 프레임 워크 부분은 볼 필요가 없다.

React는 단순히 라이브러리로 분류되기 때문에 공식문서에 의하면, Tailwind를 적용할 때 `Tailwind CLI` 를 활용하면 된다.

[[Installation - Tailwind CSS](https://tailwindcss.com/docs/installation)](https://tailwindcss.com/docs/installation)

위의 공식문서 기반 순서이다.

### 1. Tailwind 설치

터미널에서 아래와 같이 입력하여 `tailwindcss` 를 설치한다.

`npm install -D tailwindcss`

### 2. tailwind 초기화

`npx tailwindcss init` 

위의 명령어를 입력하면, 프로젝트에 `tailwind.config.js` 파일이 생긴다. (tailwind설정파일)

### 3. tailwind.config.js파일 설정

```jsx
module.export = {
	content: ['./src/**/*.{js,jsx,tsx,ts}],
	theme: {
		extend: {},
	},
	plugins: [],
}
```

위와 같이 `content` 부분을 변경한다.

해당 설정은 `tailwind` 가 적용되는 파일들의 경로를 적은 것이다.

`./src`  : `tailwind.config.js` 파일이 존재한 현재 경로의 `src` 디렉토리를 의미한다.

`**/*.{js,jsx,tsx,ts}` : 모든 디렉토리와 확장자(js, jsx, tsx, ts)를 만족하는 모든 파일을 찾는다.

**tailwind는 위에 설정한 경로에 해당하는 파일들에 대해서 `클래스 유틸리티` 를 찾고, 해당 유틸리티가 사용된 부분에 스타일이 입혀지는 형식이다.**

### 4. CSS파일에 tailwind적용하기

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

위의 코드는  `index.css` 파일에 넣은 것으로 추가하면, `@tailwind` 부분에 노란 밑줄이 그어졌는데 사실 신경쓰지 않아도 무관하다.

왜 `index.css` 파일에 넣어 줄까?

`index.css` 파일은 `index.js` 파일에 적용되는 CSS파일로, React에서 최상위 페이지라고 볼 수 있다. 따라서, 최상위 페이지에 `tailwind` 를 적용하기만 하면, 하위 컴포넌트에서는 위와 같은 설정 없이  `tailwind` 를 적용할 수 있다.

### TailWind개발 시 참고사항

Tailwind컴포넌트 디자인 코드

[[Tailwind CSS Components - Tailwind UI](https://tailwindui.com/components)](https://tailwindui.com/components)