# Vue Router 페이지 전환 애니메이션과 배포 설정

## 페이지 전환 애니메이션

Vue의 `<Transition>` 컴포넌트로 페이지가 바뀔 때의 전환 애니메이션을 추가한다.

**`<Transition>`으로 `<RouterView />`를 감싸지 않는다.** 이전 페이지가 사라지는 효과 없이 바로 없어지고,
콘솔에 `VUE_ROUTER_R0060` 경고가 나온다. `<RouterView>`의 `v-slot`으로 페이지 컴포넌트를 꺼내고
그 안에서 `<Transition>`으로 감싼다.

**전제:** 페이지 컴포넌트의 루트는 항상 존재하는 요소 하나여야 한다. 루트가 여러 개이거나
루트의 `v-if`가 거짓이면 애니메이션이 적용되지 않는다. 기존 페이지가 이 전제에 맞는지 먼저 확인한다.

```vue
<!-- src/routes/layouts/LayoutProvider.vue -->
<script setup lang="ts">
import { RouterView, useRoute } from 'vue-router'
import Default from './DefaultLayout.vue'
import Empty from './EmptyLayout.vue'

declare module 'vue-router' {
  interface RouteMeta {
    layout?: keyof typeof layouts
  }
}

const layouts = {
  Default,
  Empty
} as const

const route = useRoute()
</script>

<template>
  <Component :is="layouts[route.meta.layout || 'Default']">
    <RouterView v-slot="{ Component: Page }">
      <Transition
        name="fade"
        mode="out-in">
        <component :is="Page" />
      </Transition>
    </RouterView>
  </Component>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
```

`mode="out-in"`은 기존 페이지가 완전히 사라진 뒤 새 페이지가 나타나게 한다.
빼면 두 페이지가 동시에 존재해 레이아웃이 흔들린다.

다음 두 경우에는 애니메이션이 나오지 않는다.

- **레이아웃이 다른 페이지로 이동할 때.** 레이아웃과 함께 `<Transition>`도 새로 만들어지기 때문이다.
- **같은 라우트에서 동적 경로 값만 바뀔 때**(`/movies/1` -> `/movies/2`). 컴포넌트를 재사용하기 때문이다.
  이때도 필요하면 `<component :is="Page" :key="...">`로 키를 지정한다. 단, 키가 바뀌면 컴포넌트가 새로 만들어져
  입력값 등의 상태를 잃으므로, 중첩 경로의 부모 페이지까지 키가 바뀌지 않는지 확인한다.

## 배포 설정

`createWebHistory`(HTML5 Mode)를 쓰는 프로젝트는 모든 요청을 `index.html`로
**재작성(Rewrite)** 하는 서버 설정이 필요하다. 주소를 다른 곳으로 돌리는 리다이렉트와 달리,
재작성은 사용자가 입력한 주소를 그대로 둔 채 서버가 응답할 파일만 바꾼다.

이 설정이 없으면 사용자가 URL을 직접 입력하거나 페이지를 새로고침할 때 404가 난다.

### Vercel

```json
// vercel.json (프로젝트 루트)
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

### Netlify

```plaintext
# public/_redirects
/*  /index.html  200
```

또는 프로젝트 루트에 `netlify.toml`:

```toml
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### Firebase

```json
// firebase.json (프로젝트 루트)
{
  "hosting": {
    "public": "dist",
    "rewrites": [
      {
        "source": "**",
        "destination": "/index.html"
      }
    ]
  }
}
```
