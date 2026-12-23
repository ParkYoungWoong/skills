# Vue 선택 기준과 함정

> 문법 전체는 https://www.heropy.dev/p/zDWwNL 참고

`<script setup lang="ts">`, Vue 3.5+ 기준. 문법 설명은 빼고, 방식이 여러 가지인 곳에서 무엇을 고르는지와
실행해 봐야 드러나는 함정만 적는다.

## 기본 형태

```vue
<!-- src/components/MovieSearch.vue -->
<script setup lang="ts">
import { ref, computed, useTemplateRef, onMounted } from 'vue'

const { titles, placeholder = '검색어' } = defineProps<{
  titles: string[]
  placeholder?: string
}>()
const emit = defineEmits<{
  select: [title: string]
}>()

const keyword = ref('')
const inputEl = useTemplateRef('inputEl')

const filtered = computed(() =>
  titles.filter(title => title.includes(keyword.value))
)

onMounted(() => inputEl.value?.focus())
</script>

<template>
  <section>
    <input
      ref="inputEl"
      v-model.trim="keyword"
      :placeholder="placeholder" />
    <ul>
      <li
        v-for="title in filtered"
        :key="title"
        @click="emit('select', title)">
        {{ title }}
      </li>
    </ul>
  </section>
</template>
```

## 선택 기준

| 상황 | 쓰는 것 | 쓰지 않는 것 |
|---|---|---|
| 반응형 상태 | `ref()`. 객체와 배열도 `ref()` | `reactive()` |
| 컴포넌트 정의 객체, 큰 외부 인스턴스(지도, 차트) | `shallowRef()` | `ref()`. 불필요하게 깊은 프록시가 만들어진다 |
| 다른 상태에서 나오는 값 | `computed()` | `watch()`로 `ref`를 갱신 |
| 저장, 요청처럼 값 바깥의 일 | `watch()` | `computed()` 안의 부수 효과나 비동기 |
| Props 기본값 | 구조 분해 기본값 | `withDefaults()`. Vue 3.5 미만에서만 쓰고, 참조형은 함수로 감싼다 |
| 자식이 부모 값을 바꿔야 할 때 | 양식 값이면 `defineModel()`, 그 밖에는 Emits | Props 직접 수정 |
| DOM 요소 접근 | `useTemplateRef()` | 같은 이름의 `ref(null)` |
| 자주 바뀌는 표시 여부 | `v-show` | `v-if` |
| 여러 화면이 공유하는 상태 | Pinia (`pinia-use` 스킬) | `provide` / `inject` |

`ref()`로 통일하는 이유: `reactive()`는 원시형을 담지 못하고 구조 분해하면 반응성이 끊어진다.
두 함수가 섞이면 어느 쪽 제약이 걸리는지 매번 판단해야 하고, 틀리면 화면이 갱신되지 않는 버그가 된다.

## 함정

### 반응성

- 구조 분해한 Props를 `watch`나 컴포저블에 **그대로 넘기지 않는다.** 그 시점의 값만 전달된다. 게터로 감싼다.

```ts
const { movieId } = defineProps<{ movieId: string }>()

watch(movieId, load) // 컴파일 에러
watch(() => movieId, load) // 올바름
useMovie(() => movieId) // 컴포저블에도 게터로 넘기고, 안에서 toValue()로 읽는다
```

- `ref`에 담은 객체는 속성만 바꾸면 `watch`에 감지되지 않는다. `() => user.value.name`처럼 게터로 좁히고, 전체가 필요할 때만 `deep: true`를 쓴다.
- 지역 변수 이름을 Prop 이름과 겹치게 짓지 않는다. 템플릿에서 지역 변수가 우선한다.

### 감시 안의 비동기

이전 요청을 취소하지 않으면 늦게 도착한 옛 응답이 새 결과를 덮어쓴다.
`onWatcherCleanup()`은 **첫 `await`보다 앞에서** 호출한다. 뒤에서 호출하면 등록되지 않는다.

```ts
watch(
  () => movieId,
  async id => {
    const controller = new AbortController()
    onWatcherCleanup(() => controller.abort())
    const res = await fetch(`/api/movies/${id}`, { signal: controller.signal })
    movie.value = await res.json()
  },
  { immediate: true }
)
```

### 템플릿

- `v-if`와 `v-for`를 같은 요소에 쓰지 않는다. `v-if`가 먼저 평가되어 순회 변수를 읽지 못한다. `computed()`로 거른 배열을 순회한다.
- `v-for`의 `:key`에는 인덱스가 아니라 데이터의 고유값을 쓴다.
- `v-html`에는 신뢰할 수 있는 값만 넣는다.
- 루트 요소가 여러 개인 컴포넌트는 부모가 넘긴 `class`나 `id`를 어디에 붙일지 정하지 못해 경고를 낸다. `v-bind="$attrs"`로 위치를 지정한다.
- 루트가 아닌 요소에 속성을 붙이려면 `defineOptions({ inheritAttrs: false })`와 `v-bind="$attrs"`를 함께 쓴다.

### `provide` / `inject`

레이아웃 수준에서만 쓰고, 문자열 대신 `InjectionKey<T>`로 만든 키를 쓴다. 문자열 키는 타입을 잃고 이름이 겹칠 수 있다.

```ts
// src/keys.ts
import type { InjectionKey, Ref } from 'vue'

export const themeKey = Symbol() as InjectionKey<Ref<string>>
```

## 컴포저블

- 위치는 `src/composables/useXxx.ts`, 반환은 필요한 것만 객체로 한다.
- 이벤트 리스너와 타이머는 컴포저블 안에서 `onUnmounted`로 정리한다. 쓰는 쪽에 맡기지 않는다.
- 컴포저블은 `<script setup>`의 최상위에서 호출한다. 이벤트 핸들러 안이나 비동기 함수의 `await` 뒤에서 호출하면 생명주기 훅이 등록되지 않는다.

```ts
// src/composables/useMouse.ts
import { ref, onMounted, onUnmounted } from 'vue'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)

  function update(e: MouseEvent) {
    x.value = e.pageX
    y.value = e.pageY
  }

  onMounted(() => window.addEventListener('mousemove', update))
  onUnmounted(() => window.removeEventListener('mousemove', update))

  return { x, y }
}
```
