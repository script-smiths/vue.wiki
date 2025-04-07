## 5.1 컴포넌트란?
- view, data, code 의 세트
- import 로 재사용 가능
- 페이지 자체가 될 수도 있고, 페이지 내 특정 기능 요소일 수도 있다.
- 다음과 같이 물리적으로 프로젝트 폴더를 구분한다.
  - view 폴더 : 화면에 해당하는 component (페이지 전체를 이루는 vue 파일)
  - component 폴더 : 재사용을 위한 화면의 일부 기능 요소

## 5.2 컴포넌트 기본 구조
```vue
<template> 
  <div></div>
</template>
<script>
export default {
  name: '',   // 컴포넌트 이름
  components: {},   // 다른 컴포넌트 import, 배열로 저장
  data() {     // html 과 자바스크립트 코드에서 사용할 데이터 변수 선언, this 를 통해 접근
    return {
      sampleData: ''
    };
  },
  setup() {},    // 컴포지션 API
  created() {},   // 컴포넌트 생성되면 실행
  mounted() {},   // template에 정의된 html 코드가 랜더링된 후 실행
  unmounted() {},   // 컴포넌트에서 빠져나갈때 실행
  methods: {}  // 컴포넌트 내에서 사용할 메소드 정의, this 를 통해 접근
}
</script>
```

## 5.3 Lifecycle Hooks

![image](https://github.com/user-attachments/assets/5099255a-086a-4601-9ec9-ca1edca44ef7)


>[!NOTE]
> 라이프사이클 훅을 잘 이용하면 사용자가 느끼는 체감 속도를 높일 수 있다.
> 사용자가 특정 화면에 접속했을 때, 화면에서 제일 먼저 보여줘야 하는 데이터 영역의 경우 created() 에 정의해서 서버에서 미리 받아오고, 화면 로딩 이후에 삽입되어도 되는 데이터 혹은 HTML 부분은 mounted() 에 정의