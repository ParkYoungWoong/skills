---
name: vue-vite-scaffold
description: (heropy) Use when initializing a new Vite + Vue 3 project or when an existing Vite Vue project needs missing configuration (ESLint, Prettier, Tailwind CSS, VSCode settings, path aliases, typecheck/lint scripts, oxlint). Also use when Vue component code in such a project must follow the project-wide coding conventions (script setup, ref over reactive, composables, scoped styles). 사용자가 "Vue 프로젝트 만들어 줘", "뷰 프로젝트 생성", "Vue 초기 설정", "Vue ESLint 설정", "Vue 컴포넌트 만들어 줘", "컴포저블"을 언급할 때도 이 스킬을 따른다.
model: sonnet
effort: high
metadata:
  author: ParkYoungWoong
  version: 1.2.0
---

# Vite Vue Project Scaffold

> 참고: https://www.heropy.dev/p/aBLqC5
> 코딩 규칙 참고: https://www.heropy.dev/p/EzuOg2

Vite 기반 Vue 3 프로젝트를 스캐폴딩하거나, 기존 프로젝트의 누락된 설정을 자동 보완하는 스킬.
Vue 컴포넌트만 작성하는 요청이라면 아래 단계를 건너뛰고 "Vue 코딩 규칙"만 따른다.

## 필수 실행 체크리스트 (MANDATORY)

**아래 항목을 순서대로 진행한다. 건너뛰기 금지.** 할 일 목록 도구(Claude Code의 `TaskCreate` 등)가 있으면 1:1로 등록하고, 없으면 순서만 지킨다.

1. 프로젝트 상태 감지 (1단계)
2. 모드 결정: 스캐폴딩 모드 vs 보완 모드 (2단계)
3. 프로젝트 생성 및 데모 코드 정리 [스캐폴딩 모드일 때만] (3단계)
4. Tailwind CSS 설치 및 구성 [tailwindcss 미설치 시] (4단계)
5. 경로 별칭 구성 [vite.config/tsconfig에 alias 미설정 시] (5단계)
6. ESLint + Prettier 구성 [eslint.config.* 파일이 없을 때] (6단계)
7. Prettier 구성 파일 [Prettier 구성 파일이 없을 때 생성, 공식 스타터의 .prettierrc.json에는 병합, Oxfmt 프로젝트는 skip] (7단계)
8. .vscode/settings.json 생성 [파일 없을 때] (8단계)
9. 검증 스크립트 구성 [typecheck(TypeScript) 또는 lint 스크립트가 없을 때] (9단계)
10. **최종 검증**: 1단계 감지 표를 다시 돌며 모든 구성이 충족됐는지 확인하고 실제로 실행해 본다 (10단계)

각 항목은 조건 충족 시 "skipped"로 완료 처리하되, **조건 판단 근거(파일/패키지 존재 여부)를 명시**한 뒤 넘어간다.

## 동작 흐름

### 1단계: 프로젝트 상태 감지

다음 파일들을 확인하여 현재 프로젝트 상태를 판별한다:

| 확인 대상 | 감지 방법 |
|-----------|-----------|
| 새 프로젝트 여부 | `package.json`이 없고, 있는 파일이 `.claude`, `.agents`, `.git`, `.gitignore`, `CLAUDE.md`, `AGENTS.md`, `README.md`, `skills-lock.json` 같은 설정과 문서뿐임 |
| Vite 프로젝트 | `vite.config.ts` 또는 `vite.config.js` 존재 |
| Vue | `package.json`의 dependencies에 `vue` 존재 |
| TypeScript | `tsconfig.json` 또는 `tsconfig.app.json` 존재 |
| 공식 스타터 여부 | `.oxlintrc.json` 또는 `eslint.config.ts` 존재 |
| Tailwind CSS | `package.json`에 `tailwindcss` 존재 |
| 전역 CSS 파일 | `src/main.ts`(또는 `src/main.js`)가 import하는 `.css` 파일 경로. 없으면 4단계에서 만든다 |
| ESLint 구성 | `eslint.config.js`, `eslint.config.ts`, `eslint.config.mjs` 중 하나 존재 |
| 포매터 종류 | `.oxfmtrc.json` 존재 -> Oxfmt, `.prettierrc*` 파일 또는 `package.json`의 `prettier` 키 존재 -> Prettier, 둘 다 없음 -> 없음 |
| VSCode 설정 | `.vscode/settings.json` 파일 존재. `.vscode/extensions.json`만 있는 경우는 미설정으로 본다 |
| 스크립트 | `package.json`의 `typecheck` 또는 `type-check`, `lint`, `format` 스크립트 존재 여부 |
| 패키지 매니저 | `pnpm-lock.yaml` -> `pnpm`, `yarn.lock` -> `yarn`, `bun.lockb` 또는 `bun.lock` -> `bun`, `package-lock.json` 또는 lock 파일 없음 -> `npm` |

> 아래 명령의 `{pm}`은 위 표에서 판별한 패키지 매니저로 대체한다.

`package.json`이 없는데 소스 코드로 보이는 다른 파일이 있으면, 이 폴더에 만들어도 되는지 사용자에게 먼저 확인한다.

### 2단계: 분기 처리

**새 프로젝트인 경우 (스캐폴딩 모드):**

1. 3단계 A(Vite 최소 템플릿)로 생성한다. 사용자가 "공식 스타터", "Official Vue Starter", "create-vue"를 언급한 경우에만 B로 생성한다. 어느 쪽인지 묻지 않는다.
2. 아래 설정 전부 자동 적용

**기존 Vite Vue 프로젝트인 경우 (보완 모드):**

1. 위 감지 기준으로 설치 상태 자동 판별
2. 누락된 설정만 식별하여 질문 없이 자동 생성
3. 이미 존재하는 설정 파일은 덮어쓰지 않는다. 같은 역할의 파일이 다른 이름으로 있으면(`eslint.config.ts`, `.prettierrc.json`) 새 파일을 만들지 않고 그 파일을 기준으로 병합한다
4. 기존 소스 코드는 고치지 않는다. 새 구성에서 나온 ESLint 오류는 파일별 개수만 보고한다

### 3단계: 프로젝트 생성

요구사항: Node.js 20.19+ (22.x를 쓴다면 22.13+). 공식 스타터(B)는 Node.js 22.18+ (24.x를 쓴다면 24.12+).

**현재 폴더에 바로 생성하지 않고, 하위 폴더에 생성한 뒤 옮긴다.** 이유는 두 가지다.

- `create-vite`는 `.git` 말고 다른 파일이 하나라도 있으면(스킬을 설치하면 생기는 `.claude` 포함) 아무것도 만들지 않고 `Operation cancelled`로 끝난다. 이때도 종료 코드는 0이다.
- **`--overwrite`는 절대 쓰지 않는다.** `.claude`와 `CLAUDE.md`까지 지운다.

`<이름>`은 현재 폴더 이름을 소문자로 바꾸고, 영문자와 숫자가 아닌 글자는 하이픈으로 바꿔 쓴다. 한글 폴더처럼 영문자가 없으면 `vue-app`으로 한다. 새 프로젝트의 패키지 매니저는 `npm`이다.
사용자가 다른 것을 원하면 중간의 `--`를 빼고 `pnpm create vite <이름> --template vue-ts --no-interactive`처럼 쓴다.
`pnpm`에서 `--`를 남기면 `--template`이 무시되어 Vue가 아닌 프로젝트가 만들어진다.

**A. Vite 최소 템플릿** (기본값. 이 스킬이 나머지 구성을 채운다)

```bash
npm create vite@latest <이름> -- --template vue-ts --no-interactive
```

JavaScript 프로젝트라면 `--template vue`를 쓴다.

**B. Official Vue Starter** (사용자가 명시적으로 요청했을 때만. 라우터, Pinia, 테스트, 린터, 포매터를 한 번에 포함)

```bash
npm create vue@latest <이름> -- --ts --router --pinia --vitest --eslint --prettier --bare
```

`--bare`는 데모 화면과 스타일을 뺀다. `src/stores/counter.ts` 예시는 남는데, 그대로 둔다. 이어서 아래 "공식 스타터 추가 처리"를 본다.

**옮기기** (A, B 공통)

```bash
# macOS, Linux
mv -n <이름>/.[!.]* <이름>/* . ; rmdir <이름>
```

```powershell
# Windows PowerShell
Get-ChildItem -Force <이름> | Move-Item -Destination . ; Remove-Item <이름>
```

이름이 겹치는 파일은 옮겨지지 않고 하위 폴더에 남는다. `.gitignore`는 두 파일의 내용을 합치고, `README.md`는 기존 것을 남긴 뒤 하위 폴더를 지운다.
`package.json`이 현재 폴더에 있는지 확인하고 `npm install`을 실행한다.

**데모 코드 정리** (A에서만)

데모 `src/style.css`에는 `h1`, `body`, `#app` 등의 스타일이 레이어 없이 들어 있어서 Tailwind 클래스보다 우선한다.
남겨 두면 `<h1 class="text-sm">`이 무시되므로, **방금 이 스킬로 만든 프로젝트라면** 다음과 같이 비운다. 기존 프로젝트에서는 하지 않는다.

- `src/style.css`의 내용을 모두 지운다 (4단계에서 Tailwind를 넣는다)
- `src/components/HelloWorld.vue`와 `src/assets/`의 데모 이미지를 지운다
- `src/App.vue`를 아래 내용으로 바꾼다

```vue
<!-- src/App.vue -->
<template>
  <h1>Hello Vue!</h1>
</template>
```

### 4단계: Tailwind CSS 설치 [조건: tailwindcss 미설치 시]

```bash
{pm} add -D tailwindcss @tailwindcss/vite
```

`vite.config.ts`의 기존 `plugins` 배열 끝에 `tailwindcss()`를 추가한다.
`vue()`, `vueDevTools()`, `resolve.alias` 등 기존 항목은 그대로 유지한다.

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [vue(), tailwindcss()]
})
```

1단계에서 감지한 전역 CSS 파일 최상단에 추가한다. 뒤따르는 기존 `@import`는 유지한다.
전역 CSS 파일이 없으면(`--bare`로 만든 공식 스타터) `src/assets/main.css`를 만들고 `src/main.ts`의 `App` import 앞에서 import한다.

```css
@import 'tailwindcss';
```

### 5단계: 경로 별칭 구성 [조건: vite.config 또는 tsconfig에 `@` alias 미설정 시]

`vite.config.ts`에 `resolve.alias` 설정을 추가한다. 기존 `plugins`는 그대로 유지한다.

```ts
// vite.config.ts
import { fileURLToPath, URL } from 'node:url'
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [vue(), tailwindcss()],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url))
    }
  }
})
```

**`'/src'`처럼 짧게 쓰지 않는다.** 스크립트의 import는 동작하지만, Tailwind 플러그인이 `<style>`의
`@import '@/...'`를 컴퓨터의 최상위 경로에서 찾다가 `ENOENT`로 빌드가 실패한다.

패키지의 CSS는 별칭 없이 패키지 이름으로 가져온다. (`@import 'swiper/swiper.css'`)

TypeScript 프로젝트라면 `tsconfig.app.json`에 경로 별칭을 추가한다.
Vite가 만든 `tsconfig.json`은 다른 구성 파일을 참조만 하므로 거기에 넣으면 동작하지 않는다.

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

> TypeScript v5 이하(`tsc --version`으로 확인)인 경우, `"baseUrl": "."` 을 `paths` 위에 추가한다.

### 6단계: ESLint + Prettier 구성 [조건: eslint.config.* 파일이 없을 때]

`eslint.config.js`, `eslint.config.ts`, `eslint.config.mjs` 중 하나라도 있으면(공식 스타터 포함) 이 단계 전체를 건너뛴다.
ESLint는 `.js`를 `.ts`보다 먼저 읽으므로, 새 파일을 만들면 기존 구성이 통째로 무시된다.

Vite의 Vue 템플릿에는 ESLint가 포함되지 않는다. 전부 직접 설치한다.

TypeScript 프로젝트:

```bash
{pm} add -D eslint @eslint/js eslint-plugin-vue @vue/eslint-config-typescript prettier eslint-config-prettier eslint-plugin-prettier
```

JavaScript 프로젝트:

```bash
{pm} add -D eslint @eslint/js globals eslint-plugin-vue prettier eslint-config-prettier eslint-plugin-prettier
```

Tailwind를 설치했다면 클래스 정렬 플러그인도 함께 추가한다:

```bash
{pm} add -D prettier-plugin-tailwindcss
```

포매터가 Oxfmt(`.oxfmtrc.json` 존재)인 프로젝트에서는 `prettier`, `eslint-config-prettier`, `eslint-plugin-prettier`,
`prettier-plugin-tailwindcss`를 설치하지 않고, 아래 구성에서 `prettierRecommended`를 뺀다.

프로젝트 루트에 `eslint.config.js`를 생성한다.

TypeScript 프로젝트:

```js
// eslint.config.js
import js from '@eslint/js'
import pluginVue from 'eslint-plugin-vue'
import {
  defineConfigWithVueTs,
  vueTsConfigs
} from '@vue/eslint-config-typescript'
import prettierRecommended from 'eslint-plugin-prettier/recommended'
import { globalIgnores } from 'eslint/config'

export default defineConfigWithVueTs(
  { files: ['**/*.{vue,ts,mts,tsx}'] },
  globalIgnores(['**/dist/**']),
  js.configs.recommended,
  pluginVue.configs['flat/recommended'],
  vueTsConfigs.recommended,
  prettierRecommended
)
```

JavaScript 프로젝트:

```js
// eslint.config.js
import js from '@eslint/js'
import globals from 'globals'
import pluginVue from 'eslint-plugin-vue'
import prettierRecommended from 'eslint-plugin-prettier/recommended'
import { defineConfig, globalIgnores } from 'eslint/config'

export default defineConfig([
  { files: ['**/*.{vue,js,mjs,jsx}'] },
  globalIgnores(['**/dist/**']),
  { languageOptions: { globals: globals.browser } },
  js.configs.recommended,
  pluginVue.configs['flat/recommended'],
  prettierRecommended
])
```

> TypeScript에서 `defineConfigWithVueTs`를 쓰는 이유는 `*.vue` 파일의 `<script lang="ts">`
> 내부를 분석할 파서까지 함께 연결해 주기 때문이다. `typescript-eslint`를 직접 나열하면
> 파서가 연결되지 않아 `Parsing error`가 발생한다.
> `vueTsConfigs.recommended`는 TypeScript 규칙만 포함하므로, `no-empty` 같은 ESLint
> 기본 추천 규칙까지 쓰려면 `js.configs.recommended`를 함께 넣는다.

**순서:** 프리셋 중에서는 `prettierRecommended`가 마지막이다. 앞에 두면 뒤따르는 프리셋이 포맷 규칙을 다시 켠다.
사용자가 요청한 커스텀 규칙은 그보다 **뒤에** 둔다. 앞에 두면 `vue/html-self-closing` 같은 규칙을 Prettier 구성이 꺼 버린다.

사용자가 Vue 커스텀 규칙을 요청하면 `prettierRecommended` 뒤에 아래 객체를 추가한다.

```js
{
  rules: {
    'vue/html-closing-bracket-newline': ['error', {
      singleline: 'never',
      multiline: 'never'
    }],
    'vue/html-self-closing': ['error', {
      html: { void: 'always', normal: 'never', component: 'always' },
      svg: 'always',
      math: 'always'
    }],
    'vue/comment-directive': 'off',
    'vue/no-v-html': 'off'
  }
}
```

### 7단계: Prettier 구성 파일 [조건: Prettier 구성 파일이 없을 때 생성. 공식 스타터의 .prettierrc.json에는 병합]

포매터가 Oxfmt인 프로젝트에서는 이 단계를 건너뛴다. `.oxfmtrc.json`과 `format` 스크립트는 건드리지 않는다.

Prettier 구성 파일이 전혀 없으면 프로젝트 루트에 `.prettierrc`를 생성한다.
Tailwind를 설치하지 않았으면 `plugins` 항목을 뺀다.

```json
{
  "semi": false,
  "singleQuote": true,
  "singleAttributePerLine": true,
  "bracketSameLine": true,
  "endOfLine": "auto",
  "trailingComma": "none",
  "arrowParens": "avoid",
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

공식 스타터의 `.prettierrc.json`이 있으면 새 파일을 만들지 않고 그 파일에 위 옵션을 병합한다.
`$schema`는 유지하고, 스타터가 넣은 `printWidth`는 삭제해 두 스캐폴드(react-vite-scaffold, vue-vite-scaffold)의 규칙을 같게 맞춘다.
`prettier-plugin-tailwindcss`가 설치되어 있지 않으면 `{pm} add -D prettier-plugin-tailwindcss`로 추가한다.

### 8단계: .vscode/settings.json [조건: 파일 없을 때]

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode"
}
```

포매터가 Oxfmt인 프로젝트에서는 `editor.defaultFormatter`를 `oxc.oxc-vscode`로 둔다.

Vite 템플릿의 `.gitignore`는 `.vscode/*`를 제외하므로, 이 설정을 팀과 공유하도록 `!.vscode/extensions.json` 아래에 `!.vscode/settings.json`을 추가한다.

사용자에게 아래 VS Code 확장 설치를 안내한다.

- `Vue.volar` (Vue - Official): Vue 프로젝트에 필수
- `dbaeumer.vscode-eslint` (ESLint)
- `esbenp.prettier-vscode` (Prettier - Code formatter)

### 9단계: 검증 스크립트 [조건: typecheck(TypeScript) 또는 lint 스크립트가 없을 때]

`package.json`에 **없는 스크립트만** 추가한다. 이미 있으면(공식 스타터의 `type-check`, `run-s "lint:*"` 등) 건드리지 않는다.
`typecheck`는 TypeScript 프로젝트에만 넣는다.

```json
{
  "scripts": {
    "typecheck": "vue-tsc --build",
    "lint": "eslint ."
  }
}
```

`lint`에는 `--fix`를 넣지 않는다. 넣으면 검증하려고 실행한 명령이 요청받지 않은 파일까지 고친다.

`<template>` 안의 타입 오류는 편집기를 열지 않으면 드러나지 않는다.
존재하지 않는 속성 참조, 문자열 자리에 들어간 `ref` 객체, 잘못 쓴 Props 이름이 모두 `typecheck`에서 걸린다.
**AI가 작성한 Vue 코드를 검증하는 가장 중요한 수단이다.**

`vue-tsc`나 `typescript`가 없으면 설치한다. **`typescript`는 버전을 6으로 지정한다.**
2026년 12월 기준으로 `vue-tsc`(3.4)와 `typescript-eslint`(8.76)는 TypeScript 7에서 실행되지 않는데, 버전을 생략하면 7이 설치된다.

```bash
{pm} add -D vue-tsc typescript@6
```

### 10단계: 최종 검증 (MANDATORY)

스캐폴딩 모드라면 먼저 템플릿이 만든 파일의 포맷을 한 번 맞춘다. A는 `npx eslint . --fix`, B는 ESLint가 포맷을 검사하지 않으므로 `npx prettier --write src "*.{ts,json}"`를 실행한다.
`prettier --write .`은 `.claude`와 `CLAUDE.md`까지 고치므로 쓰지 않는다.
보완 모드에서는 실행하지 않는다.

모든 단계 수행 후, 1단계의 감지 표를 **다시 한 번 스캔**하고 실제로 명령을 실행해 확인한다.

- [ ] 생성 전에 있던 파일(`.claude`, `CLAUDE.md` 등)이 그대로 남아 있고, 생성용 하위 폴더는 없음
- [ ] `tailwindcss`, `@tailwindcss/vite` 설치됨 + `vite.config.ts`에 플러그인 등록됨(기존 플러그인 유지) + 전역 CSS에 `@import 'tailwindcss'`가 있고 그 파일을 `src/main.ts`가 import함
- [ ] [스캐폴딩 모드 A] `src/style.css`에 데모 스타일이 남아 있지 않음
- [ ] `vite.config.ts`와 `tsconfig.app.json`(TypeScript) 모두에 `@` 경로 별칭 존재
- [ ] [이 스킬이 eslint.config.*를 만든 경우] 프리셋 중 `prettierRecommended`가 마지막이고, 그 뒤에는 사용자가 요청한 커스텀 규칙만 있음
- [ ] Prettier 구성 파일(`.prettierrc*`) 존재. Tailwind 설치 시 `plugins`에 `prettier-plugin-tailwindcss` 포함 (Oxfmt 프로젝트 제외)
- [ ] [Oxfmt 프로젝트] `.oxfmtrc.json`과 `format` 스크립트가 변경되지 않음
- [ ] `.vscode/settings.json` 존재
- [ ] 이 스킬이 생성하거나 수정한 `.vue` 파일이 "Vue 코딩 규칙"을 지킨다
- [ ] [TypeScript] `{pm} run typecheck` (공식 스타터는 `type-check`) 통과
- [ ] `{pm} run lint` 통과. 보완 모드에서 기존 코드 때문에 실패하면 고치지 않고 파일별 개수만 보고한다
- [ ] `{pm} run build` 통과

**누락 항목이 있으면 해당 단계로 돌아가 즉시 보완한다.** 검증 통과 전에는 작업 종료 금지.

## 공식 스타터 추가 처리

3단계에서 공식 스타터로 생성했거나, 기존 프로젝트에 `.oxlintrc.json`이나 `eslint.config.ts`가 있으면 아래를 확인한다.

- 경로 별칭, ESLint 구성, `.vscode/settings.json`, 검증 스크립트를 이미 포함하므로 **5, 6, 8, 9단계를 건너뛴다.** Tailwind는 없으므로 4단계는 수행하고, 7단계는 `.prettierrc.json`에 병합한다.
- `.vscode/settings.json`이 이미 있어도 `.gitignore`가 제외하므로, 8단계의 `.gitignore` 예외 한 줄은 추가한다.
- `src/router/index.ts`와 `src/stores/`가 이미 있다. `vue-router-use`와 `pinia-use` 스킬은 이 폴더와 선언 형식(셋업 스토어)을 그대로 따른다.
- oxlint와 ESLint를 함께 쓴다. oxlint는 `eslint-plugin-vue`의 Vue 전용 규칙을 대신하지 못하므로 ESLint를 빼지 않는다. 겹치는 규칙은 `eslint.config.ts`의 `buildFromOxlintConfigFile`이 꺼 주므로 이 호출을 지우지 않는다.
- 설치가 `ERESOLVE`로 실패하고 메시지에 `peer oxlint`가 있으면, `package.json`의 `oxlint`와 `eslint-plugin-oxlint`를 **같은 버전으로** 맞추고 다시 설치한다.
- 사용자가 VS Code의 파일 중첩이 불편하다고 하면, `.vscode/settings.json`의 `explorer.fileNesting.enabled`를 지우지 말고 `false`로 바꾼다.

## Vue 코딩 규칙

생성한 프로젝트에서 Vue 코드를 작성할 때 따르는 규칙이다.
프로젝트에 `CLAUDE.md`나 `.claude/rules/vue.md`가 있으면 그 내용이 이 스킬보다 우선한다. 기존 코드가 있으면 파일 위치, 이름, 선언 형식을 먼저 확인하고 같은 스타일로 만든다.

- 모든 Vue 컴포넌트는 `<script setup lang="ts">`를 사용한다. Options API는 쓰지 않는다. (JavaScript 프로젝트는 `lang="ts"`만 뺀다)
- 반응형 상태는 `ref()`를 기본으로 쓴다. `reactive()`는 특수한 상황이 아니면 쓰지 않는다.
- 파생 값은 `computed()`로 만든다. `watch()`로 다른 상태를 갱신해 파생 값을 만들지 않는다.
- 로직 재사용은 컴포저블로 한다. 믹스인(mixin)은 쓰지 않는다.
- 컴포저블 파일은 `src/composables/useXxx.ts`에 두고, 함수 이름은 `use` 접두사로 시작한다.
- `<style>`에는 항상 `scoped`를 붙인다. 전역 스타일은 전역 CSS 파일 한 곳에만 작성한다.
- 컴포넌트 파일 이름은 PascalCase 다중 단어로 짓는다. (`MovieCard.vue`)
- 상대 경로는 같은 폴더 안의 파일을 가져올 때만 쓴다. 다른 폴더의 파일은 `@/` 별칭으로 가져온다.
- Props는 `defineProps<T>()` 형태의 타입 기반 선언만 쓴다.
- 컴포넌트 사이 통신은 Props와 Emits로 한다. `provide` / `inject`는 레이아웃 수준에서만 쓴다.

컴포넌트나 컴포저블을 작성하거나 고칠 때는 [references/patterns.md](references/patterns.md)를 읽는다.
위 규칙의 이유와, 타입 검사에 걸리지 않는 Vue의 함정을 정리한 문서다.

## 함께 보는 스킬

| 필요한 것 | 스킬 |
|---|---|
| 라우팅 (Vue Router) | `vue-router-use` |
| 전역 상태 (스토어) | `pinia-use` |
| 성능, 접근성, SEO 측정 | `lighthouse` |
