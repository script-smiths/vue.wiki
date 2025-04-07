## 4.1 라우팅이란?
클라이언트에서 url 주소에 따라 페이지가 전환되는 것.
vue 프로젝트 내부에서 미리 url 주소를 정의하고, 각 주소마다 vue 페이지를 연결해 놓음.
`사용자가 메뉴 클릭 -> 미리 정의된 url 주소에 해당하는 vue 페이지로 화면 전환`

## 4.2 Vue-Router 설치
```bash
vue add router
``` 
로 프로젝트에 플러그인 설치

### App.vue
```vue
<template>
  <nav>
    <router-link to="/">Home</router-link> |
    <router-link to="/about">About</router-link>
  </nav>
  <router-view/>
</template>
```

`router-link to=` 부분에 url 경로가 생긴다.

###  router/index.js
```js
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'

const routes = [
  {
    path: '/',
    name: 'home',
    component: HomeView
  },
  {
    path: '/about',
    name: 'about',
    // route level code-splitting
    // this generates a separate chunk (about.[hash].js) for this route
    // which is lazy-loaded when the route is visited.
    component: () => import(/* webpackChunkName: "about" */ '../views/AboutView.vue')
  }
]
```
- `path` : 브라우저에 접속하는 url 주소
- `component` : 지정된 path 로 들어왔을 때 보여줄 vue 컴포넌트. 구현할 vue 파일을 연결하고 해당 파일을 실행시킴.
  - ex) `import HomeView from '../views/HomeView.vue'` 
 - `about` 경로 처럼 `component: () => import(/* webpackChunkName: "about" */ '../views/AboutView.vue')` 이렇게 컴포넌트를 연결 할 경우 vue 파일이 지연로딩 되어 path 에 접근하기 전까지는 vue 파일에 대한 import 가 일어나지 않는다. (java 의 람다식과 같은 동작 방식) 또한 이 라우트에 대한 chunk 파일이 분리되어 생성됨. (비동기 컴포넌트 로드 시 문제가 될 수 있음)

## 4.3 Lazy Load 적용하기 (비동기 컴포넌트)
### vue cli 로 빌드 시 문제점
- 소스 코드가 하나의 파일로 합쳐지는데, 큰 프로젝트에서는 **전체 소스 코드가 매우 커짐.**
- 사용자가 웹사이트 처음 접속 시 큰 파일을 다운받느라 **초기 랜더링 시간 증가.**
- 사용자 페이지가 별로 없다면, 사용하지 않을 전체 페이지 코드를 다운받게 됨.

### Lazy Load 와 prefetch
- Lazy Load 는 리소스를 컴포넌트 단위로 분리하여 컴포넌트 혹은 라우터 단위로 **필요한 것들만 그때 그때 다운받을 수 있다.**
- 앞서 `about` 페이지 컴포넌트를 Lazy Load 연결 했는데, 이때 내부적으로 vue cli 의 prefetch 기능이 사용됨.
- prefetch 는 미래에 사용될 수 있는 리소스(`about` 같은 비동기 컴포넌트) 를 캐시에 저장한다. 문제는  **비동기 컴포넌트로 정의된 모든 리소스를 캐시에 담는 비용 발생함.**
- vue cli 에서 prefetch 기능은 기본값으로 <ins>**true**</ins>. 따라서 Lazy Load 가 적용된 컴포넌트는 모두 캐시에 저장된다. 이로 인해 request 요청 수가 증가하게 됨. 결과적으로 랜더링 시간을 줄이기 위해 Lazy Load 를 사용했는데 **오히려 랜더링 시간이 더 늘어날 수 있다.**
- 또한 prefetch 기능 사용 시, 첫 화면 접속 시 랜더링 속도가 느려질 수 있다. prefetch 는 아직 사용하지 않는 리소스를 모두 내려받고 첫 화면에 사용되는 리소스를 내려받음.

### 정리
- Lazy Load 를 사용하면 vue cli 가 chunk 단위로 프로젝트 리소스를 분리 생성한다. 
- 그러나 분리 생성된 리소스 또한 캐시에 저장 비용 발생함. -> 랜더링 속도에 영향을 준다.
- 따라서 어떤 경우에 prefetch 를 사용할 것인지가 중요하다.

### prefetch 사용 기준
- 사용자가 접속할 가능성이 :arrow_up: 컴포넌트 || 컴포넌트에서 사용하는 리소스가 :arrow_down: 경우 : prefetch 미사용
- 사용자가 접속할 가능성이 :arrow_down: 컴포넌트 || 컴포넌트에서 사용하는 리소스가 :arrow_up: 경우 : prefetch 사용 (Lazy Load)



> [!NOTE]
> Vue 가 업데이트 되면서 prefetch 기능의 기본값이 <ins>**false**</ins> 가 되었음. 따라서 더 이상 `vue.config.js` 파일에 `config.plugins.delete('prefetch')` 옵션은 필요없다. 만약 prefetch 가 필요한 리소스의 경우 `import(/* webpackChunkName: "about" */ /*webpackPrefetch: true*/  '../views/AboutView.vue')` 이렇게 사용해야 한다.