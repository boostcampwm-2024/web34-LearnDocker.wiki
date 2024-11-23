# 개발용 React-Vite 서버와 Nestjs 서버 동시에 띄우기

## 문제 상황

### 프론트엔드를 개발하는데 Nestjs 서버를 띄워 확인해야 하는 불편함

현재 프론트엔드 workspace에서는 Vite로 ts 트랜스파일링 및 번들링을 수행하고 있다.

`pnpm dev` 명령어(`vite`)를 입력하면 hot-reload로 프론트엔드 전용 서버를 띄운다.

빌드만 필요한 경우, `pnpm dev` 명령어(`vite build`)를 입력하고 있다.

그래서 개발 중에는 보통 `pnpm dev` 명령어를 사용한다. 코드를 변경하면 Vite 서버가 변경된 부분을 즉시 전달 및 렌더링해주기 때문에, 변경 사항이 잘 적용되었는지 확인하기 편하기 때문이다.

그러나 문제는, 백엔드 서버 API를 가지고 작업해야 할 때에 발생한다.

서버가 제공한 데이터를 바탕으로 화면을 구성하는 작업을 할 때, 백엔드 서버를 실행시키고 있어야 한다. 그렇게 하려면, 터미널을 2개 열고 한 쪽에서는 `pnpm -F frontend dev` 를, 다른 한 쪽에서는 `pnpm -F backend start` 를 입력해야 한다. **터미널을 하나 더 열고, backend 서버의 npm script를 실행시키는 과정이 번거롭다.**

**심지어, 현재 상황으로는 `pnpm -F frontend dev` 를 실행시키고 `pnpm -F backend start` 를 실행시켰을 때 Vite 서버가 제공한 웹 페이지에서 nestjs 서버로 요청을 보낼 수가 없다.** CORS에 걸리기 때문이다.

![image (13)](https://github.com/user-attachments/assets/8d27e5c5-3b43-4ecd-9dd5-32c9a6d57556)

※ Nestjs 서버에서 API 요청도 받고, JS script도 받는 경우

![image](https://github.com/user-attachments/assets/e16c917d-2d2d-4a62-8536-3810884eb0b5)

※ Vite 서버에서 JS script를 받고, Nestjs 서버에서 API 요청을 처리하는 경우)

![image](https://github.com/user-attachments/assets/f8cabd80-2a79-4e45-bffe-f47a41d67c66)

## 해결 과정

### 1) CORS 해결하기

vite.config.ts에서 UserConfig.server.proxy 옵션을 사용하여 `localhost:5173` (Vite 서버)으로 향하는 API 요청을 `localhost:3000` (Nestjs 서버)으로 우회시킬 수 있다. 브라우저에서는 origin이 다른 곳으로의 요청을 보낼 수 없지만, 서버에서 서버로 보낼 땐 CORS 정책에 걸리지 않는다.

```tsx
import { defineConfig, loadEnv } from 'vite';
import react from '@vitejs/plugin-react-swc';

// https://vite.dev/config/
export default defineConfig(({ mode }) => {
    const env = loadEnv(mode, '../');

    const apiHost = env.VITE_PROXY_HOST || 'localhost';
    const apiPort = env.VITE_PROXY_PORT || '3000';
    const apiUrl = `http://${apiHost}:${apiPort}`;

    return {
        plugins: [react()],
        server: {
            proxy: {
                '/api': {
                    target: apiUrl,
                    changeOrigin: true,
                },
            },
        },
    };
});

```

※ Vite Proxy를 사용하여 API 요청을 우회한 경우

![image](https://github.com/user-attachments/assets/2c51b0b4-9e9f-4a83-a79b-2ff0a2c9bf74)

### 2) Vite 서버와 Nestjs 서버 한번에 실행시키기

1. `&&` 사용해보기
    - Nestjs 서버 실행 이후, Vite 서버를 실행시키기 위해 다음과 같은 script를 만들어 실행시켰다.
        - pnpm -F backend start:dev && pnpm -F frontend dev
    - 실패했다.
    - `&&` 왼쪽의 서버 프로세스가 종료되지 않아 오른쪽의 서버 프로세스가 시작될 수 없었다.
2. `concurrently` 사용해보기
    - 여러 개의 명령어를 하나의 터미널에서 동시에 실행시키게 도와주는 NPM 패키지이다.
    - 다음과 같은 npm script를 만들어 실행시켰다.
        - concurrently --raw "pnpm -F backend start:dev" "pnpm -F frontend dev”
        - raw 옵션이 없으면 vite의 hot reload가 동작하지 않는다.
    - 성공했다.

## 결과

Vite proxy와 Concurrently로 프론트엔드와 백엔드 개발 서버를 동시에 실행시킬 수 있게 되었다!