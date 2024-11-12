## 체크 포인트
- [x] 좌측 sidebar 컴포넌트에 Docker Image 학습, Docker Container 학습 항목을 제공하고, dropdown 버튼을 눌러 하위 항목을 드러내고, 하위 항목에 링크를 넣는다.
  - [x] 기반이 되는 html 만들기
  - [x] 기반이 되는 html을 가지고 map 이용해서 정리해보기
  - [x] dropdown 요소 추가
  - [x] css로 꾸미기
- [x] 좌측 sidebar 컴포넌트에 Home, Docker란?, 학습법 항목을 제공하고 링크를 넣는다.
- [x] 좌측 sidebar 컴포넌트 하단에 학습 시작하기 버튼을 제공한다.

## 개발과정
### 좌측 sidebar 컴포넌트에 Docker Image 학습, Docker Container 학습 항목을 제공하고, dropdown 버튼을 눌러 하위 항목을 드러내고, 하위 항목에 링크를 넣는다.
일단 이 태스크를 쪼개보자
- 지금 어려운 것은 고정 사이드바를 어떻게 만들지 잘 모르겠다는 것
- 헤더 컴포넌트, 사이드바 컴포넌트, 메인 설명 컴포넌트를 나열하면 되지 않을까?
  - 그리고 각각 flex로 구분하면 되지 않을까?
- ![랜딩페이지_컴포넌트](https://github.com/user-attachments/assets/a485463d-be20-4951-be84-97e352707c00)
- 일단 그러면 html부터 만들어보자
#### sidebar component를 무엇으로 감쌀 것인가(div, nav)
- 후보군
  - `div`, `nav`
- 결론
  - 탐색을 위한 컴포넌트이므로 `nav`가 적절하다고 생각
  - 또한 `nav`을 사용하면 웹페이지의 접근성을 개선할 수 있다.

#### sidebar 내용의 구분은 무엇으로?
- 후보군
  - ol, li

```html
<nav>
   <ol>
      <li><a href="#About">About</a></li>
      <li><a href="#Contact">Contact</a></li>
   </ol>
</nav>
```
  - ul 없이

```html
<nav>
   <a href="#About">About</a>
   <a href="#Contact">Contact</a>
</nav>
```
- 결론
  - `ol`, `li` (학습 순서가 있으니 `ul`말고 `ol`로)
  -  본질적으로 nav는 링크 `목록`이라서
  1. 즉, `<nav>`가 어떤 것의 목록을 나타낸다는 것을 분명히 함
  2. 웹페이지의 접근성을 향상 시킬 수 있음 스크린 리더는 목록(`<ul>` 또는 `<ol>`)에서 항목의 총 개수를 읽은 후, 각 항목을 읽음 네비게이션 섹션 내에서 이것은 사용자가 네비게이션 섹션의 총 링크 수를 즉시 알 수 있도록 함
- 이 내용을 그대로 html 뼈대를 만들어 보면
- 일단 앵커 요소로 이동한다고 가정(나중에 react-router)로 수정

```html
<nav>
  <a href="/">Home</a>
<nav/>
```

```html
const Sidebar = () => {
    return (
        <nav>
            <p>
                <a href='/'>Home</a>
            </p>
            <p>
                <a href='/what-is-docker'>Docker란?</a>{' '}
            </p>
            <p>Docker Image 학습</p>
            <ol>
                <li>
                    <a href='/what-is-docker-image'>Docker image란?</a>
                </li>
                <li>
                    <a href='/image/quiz/1'>image 가져오기</a>
                </li>
                <li>
                    <a href='/image/quiz/2'>Docker image란?</a>
                </li>
                <li>
                    <a href='/image/quiz/3'>image 목록 확인하기</a>
                </li>
                <li>
                    <a href='/image/quiz/4'>image 삭제하기</a>
                </li>
            </ol>
            <p>Docker Container 학습</p>
            <ol>
                <li>
                    <a href='/what-is-docker-container'>Docker Container란?</a>
                </li>
                <li>
                    <a href='/what-is-container-lifecycle'>Container의 생명주기</a>
                </li>
                <li>
                    <a href='/container/quiz/1'>Container 생성하기</a>
                </li>
                <li>
                    <a href='/container/quiz/2'>Container 실행하기</a>
                </li>
                <li>
                    <a href='/container/quiz/3'>Container 생성 및 실행하기</a>
                </li>
                <li>
                    <a href='/container/quiz/4'>Container 목록 확인하기</a>
                </li>
                <li>
                    <a href='/container/quiz/5'>Container 중지하기</a>
                </li>
                <li>
                    <a href='/container/quiz/6'>Container 삭제하기</a>
                </li>
            </ol>
        </nav>
    );
};

export default Sidebar;
```

- html 간단한 뼈대
- react map으로 정리해보자

```jsx
const links = [
    { title: 'Home', path: '/' },
    { title: 'Docker란?', path: '/what-is-docker' },
];

const imageLinks = [
    { title: 'Docker image란?', path: '/what-is-docker-image' },
    { title: 'image 가져오기', path: '/image/quiz/1' },
    { title: 'Docker image란?', path: '/image/quiz/2' },
    { title: 'image 목록 확인하기', path: '/image/quiz/3' },
    { title: 'image 삭제하기', path: '/image/quiz/4' },
];

const containerLinks = [
    { title: 'Docker Container란?', path: '/what-is-docker-container' },
    { title: 'Container의 생명주기', path: '/what-is-container-lifecycle' },
    { title: 'Container 생성하기', path: '/container/quiz/1' },
    { title: 'Container 실행하기', path: '/container/quiz/2' },
    { title: 'Container 생성 및 실행하기', path: '/container/quiz/3' },
    { title: 'Container 목록 확인하기', path: '/container/quiz/4' },
    { title: 'Container 중지하기', path: '/container/quiz/5' },
    { title: 'Container 삭제하기', path: '/container/quiz/6' },
];

type SidebarSectionProps = {
    title: string;
    links: Array<{
        title: string;
        path: string;
    }>;
};

const SidebarSection = ({ title, links }: SidebarSectionProps) => (
    <>
        <p>{title}</p>
        <ol>
            {links.map((link, index) => (
                <li key={index}>
                    <a href={link.path}>{link.title}</a>
                </li>
            ))}
        </ol>
    </>
);

const Sidebar = () => {
    return (
        <nav>
            {links.map((link, index) => (
                <p key={index}>
                    <a href={link.path}>{link.title}</a>
                </p>
            ))}
            <SidebarSection title='Docker Image 학습' links={imageLinks} />
            <SidebarSection title='Docker Container 학습' links={containerLinks} />
        </nav>
    );
};

export default Sidebar;

```

- key에 인덱스를 넣어도 되나?
- ![키_인덱스](https://github.com/user-attachments/assets/0a011fde-328d-4294-8127-dfbf47517eb3)
- 리액트 공식 홈페이지에서는 주의하라고 나와 있음
- 왜 주의 해야할까?
  - 리액트는 키를 기준으로 가상돔의 재조정을 하기 때문에
  - 예를 들어서 배열에 요소가 추가 되면 인덱스가 달라진다
  - 즉 단지 순서만 변경 됐지만 다시 연산이 필요해진다
  - 이런 불필요한 연산을 막기 위해 중복 되지 않고 고유한 값으로 지정하는 것이 좋다
  - 참고주소: https://yozm.wishket.com/magazine/detail/2634/

- 위의 경우는 어떤것을 key 값으로 하는게 좋을까?
- 후보군: id를 생성, title, path
- 일단 지금으로서는 동적으로 사이드바를 추가하거나 그런일은 없다
- 즉 인덱스로 해도 괜찮지만 title 보다 고유한 값인 path로 결정

### 좌측 sidebar 컴포넌트 하단에 학습 시작하기 버튼을 제공한다.

- 왜 시작하기 버튼이 안 내려갈까
<img src="https://github.com/user-attachments/assets/2a3855db-4eb4-4202-b780-cba4d4e47fc6" width="100" height="400"/>

- 시작 버튼을 밑으로 내리고 싶다
- flex으로 감싸고 버튼을 제외한 목록에 grow: 1을 부여해서 해결

#### 사이드바의 높이 관련 문제들
- 1. 사이드바의 빈 공간이 있었음
<img src="https://github.com/user-attachments/assets/4052376a-44d0-46c5-aef2-cff356b7ed78" width="400" height="400"/>

- 해결법
  - h-screen으로 화면 높이 만큼 차지하게 함

- 2. 시작버튼 스크롤
<img src="https://github.com/user-attachments/assets/b935932a-3481-4f52-9a75-b53962ede761" width="400" height="400"/>

- 헤더가 고정이 되어 있기 때문에 그 공간만큼 스크롤을 해야함

- 해결법
  - 헤더의 길이 만큼 계산해서 해결
  - `h-[calc(100vh-4rem)]` 화면 높이에서 - 64px을 함
  - 헤더 컴포넌트의 크기에 따라 이 값은 변경 될 수 있음

- 결과
<img src="https://github.com/user-attachments/assets/56532e49-f389-45c2-908f-95ff99208421" width="400" height="400"/>


