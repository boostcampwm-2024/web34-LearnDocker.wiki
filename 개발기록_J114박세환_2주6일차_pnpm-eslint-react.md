# pnpm 마이그레이션

- 이전 상황
    - npm, yarn, pnpm 기술 조사 이후, 제일 익숙한 npm을 사용하기로 결정
- 문제 상황
    - J114_박세환 컴퓨팅 리소스 이슈
        - `npm i` 시 설치 완료까지 4분 소요됨.
        - package-lock.json과 node_modules/가 존재할 때도 패키지 하나 설치하면 1분 이상 걸렸음.
    - 더 빠르고 효율적인 패키지 매니저의 필요성을 체감함.
- 해결 과정
    - pnpm 적용
        1. pnpm 설치
            - `npm install -g pnpm`
        2. node_modules/ 삭제
            - `npx npkill`
        3. package-lock.json 삭제
        4. 모노레포를 위한 workspaces 설정
            - pnpm-workpace.yaml
                
                ```yaml
                packages:
                  - 'frontend/'
                  - 'backend/'
                ```
                
        5. pnpm으로 패키지 설치
            - root dir에서 `pnpm install`
        6. pnpm-lock.yaml을 git ignore 처리
            - 빠른 협업을 위해 개발 단계에서 .gitignore 처리하기로 합의한 것에 따른 조치
- 결과
    - J114_박세환 로컬 환경 기준, 패키지 전체 설치 시간이 4분에서 30초로 감소

# React ESLint 설정 추가

- 이전 상황
    - react를 위한 eslint 설정과 nestjs를 위한 eslint 설정을 eslint.config.mjs로 관리하고 있음
    - For Frontend:
        
        ```jsx
            {
                files: ['frontend/**/*.{ts,tsx}'],
                ignores: ['dist'],
                languageOptions: {
                    ecmaVersion: 2020,
                    globals: globals.browser,
                },
                plugins: {
                    'react-hooks': reactHooks,
                    'react-refresh': reactRefresh,
                },
                rules: {
                    ...reactHooks.configs.recommended.rules,
                    'react-refresh/only-export-components': ['warn', { allowConstantExport: true }],
                    '@typescript-eslint/naming-convention': [
                        'error',
                        {
                            selector: 'function',
                            format: ['PascalCase', 'camelCase'],
                        },
                    ],
                },
        ```
        
- 문제 상황
    - react JSX에서 map을 사용하여 반복되는 컴포넌트를 반환할 때, `key 속성이 있어야 한다`는 경고와 `key는 배열 인덱스가 될 수 없다` 는 경고가 발생하지 않음
- 해결 과정
    - `key 속성이 있어야 한다` 는 lint는 eslint-plugin-react의 **`react/jsx-key`** 에 정의되어 있음을 확인.
    - `key는 배열 인덱스가 될 수 없다` 는 lint는 eslint-plugin-react의 **`react/no-array-index-key`** 에 정의되어 있음을 확인.
    - `eslint-plugin-react` 를 설치, recommended configs를 적용
        - `{ extends: [react.configs.flat.recommended, react.configs.flat['jsx-runtime']] }`
        - react +17을 위한 `jsx-runtime` config도 추가
    - **`react/no-array-index-key`** 는 recommended config에 포함되지 않으므로, rules에 직접 추가
- 결과
    
    ```jsx
        {
            files: ['frontend/**/*.{ts,tsx}'],
            ignores: ignoreList,
            languageOptions: {
                ecmaVersion: 2020,
                globals: globals.browser,
            },
            settings: {
                react: { version: 'detect' },
            },
            extends: [react.configs.flat.recommended, react.configs.flat['jsx-runtime']],
            plugins: {
                'react-hooks': reactHooks,
                'react-refresh': reactRefresh,
            },
            rules: {
                ...reactHooks.configs.recommended.rules,
                'react-refresh/only-export-components': ['warn', { allowConstantExport: true }],
                '@typescript-eslint/naming-convention': [
                    'error',
                    {
                        selector: 'function',
                        format: ['PascalCase', 'camelCase'],
                    },
                ],
                'react/no-array-index-key': 'error',
                'react/function-component-definition': ['error', { namedComponents: 'arrow-function' }],
            },
        },
    ```