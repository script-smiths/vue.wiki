## 5.8 computed, watch

둘 다 vue 인스턴스 내 정의된 데이터 값의 변경이 일어났는지를 감시한다. 변경될 때마다 정의된 함수가 실행됨.

### 🔖 computed

```vue
<template>
  <div>
    <p>원래 이름: {{ firstName }} {{ lastName }}</p>
    <p>전체 이름 (computed): {{ fullName }}</p>

    <input v-model="firstName" placeholder="이름" />
    <input v-model="lastName" placeholder="성" />
  </div>
</template>

<script>
export default {
  data() {
    return {
      firstName: '홍',
      lastName: '길동'
    }
  },
  computed: {
    fullName() {
      return `${this.firstName} ${this.lastName}`;
    }
  }
}
</script>
```

- 반응형 데이터 기반으로 계산된 값을 정의할 때 사용하는 속성
- 주로 methods처럼 동작하지만, 종속된 반응형 데이터가 변경될 때만 재계산된다는 점에서 차이가 있다.
- 화면 내에서 여러군데 fullName 이 사용된다고 해도, 이에 대한 연산은 한 번만 일어난다. (기존에 계산된 값은 캐싱된다.)
  - 만약 methods 를 사용해 구현한다면 화면에서 fullName 을 호출하는 수만큼 실행된다.

### 🔖  computed 의 getter/setter
computed 는 기본적으로 getter 전용으로 사용된다. 따라서 계산된 속성에 새 값을 할당하려고 하면 런타임 에러가 발생한다. 드물게 수정 가능한 계산된 속성이 필요한 경우를 위해 getter 와 setter 를 모두 제공하여 속성을 만들 수 있다.

```vue
<template>
  <div>
    <p>Full Name: {{ fullName }}</p>
    <input v-model="fullName" placeholder="전체 이름 입력" />
  </div>
</template>

<script>
export default {
  data() {
    return {
      firstName: '홍',
      lastName: '길동'
    }
  },
  computed: {
    fullName: {
      // getter
      get() {
        return `${this.firstName} ${this.lastName}`;
      },
      // setter
      set(newValue) {
        const names = newValue.split(' ');
        this.firstName = names[0] || '';
        this.lastName = names[1] || '';
      }
    }
  }
}
</script>
```
- computed 속성은 getter/setter를 가진 객체로 등록되며, Vue가 내부적으로 get()과 set()을 자동으로 호출해준다.
-  `{{ fullName }}` → 내부적으로 get() 호출
- `<input v-model="fullName" />` → 사용자 입력 시 자동으로 set() 호출

> [!CAUTION]
> getter 안에서 다른 상태를 변형시키거나, 비동기 요청을 하거나, DOM 을 변경하는 행위는 사이드 이펙트를 유발한다. 또한 computed 속성에서 반환된 값은 언제든 변할 수 있는 스냅샷에 불과하다 따라서 그 반환 값을 변경하는 것은 의미가 없다. (읽기 전용)

### 🔖 watch
watch 는 computed 처럼 변화를 감지한다는 측면에서는 비슷하지만 목적과 사용 방식이 완전히 다르다.

|항목|computed|watch|
|-----|---|---|
|목적|파생된 값을 계산할 때 사용|데이터 변화에 따른 작업 할 때 사용|
|반환|값을 반환(ex. 템플릿에서 쓰임)|아무것도 반환하지 않아도 됨|
|캐싱|O (데이터 안바뀌는 경우)|X (데이터 바뀔 때마다 실행)|
|언제 사용?|다른 데이터를 기반으로 새로운 값을 만들 때|데이터가 바뀔 때 어떤 "일"을 해야 할 때 (API 호출, 콘솔 출력 등)|

```vue
<template>
  <input v-model="age" type="number" />
</template>

<script>
export default {
  data() {
    return {
      age: 18
    }
  },
  watch: {
    age(newValue) {
      if (newValue >= 19) {
        console.log('성인입니다!');
      }
    }
  }
}
</script>
```
- age 값이 바뀌면 자동으로 감지된다.
- 위에서 watch 내부에 있는 age() 함수의 이름은 데이터에 있는 변수 중 <ins>**변화를 감지하고자 하는 변수**</ins>와 같아야 한다. (data : `age`)

#### 🧪 computed 와 watch 를 함께 사용하는 시나리오
> 사용자가 이름(firstName, lastName)을 입력하면
> computed로 전체 이름을 표시하고,
> 이름이 변경될 때마다 서버에 로그를 남기고 싶다 (watch).

```vue
<template>
  <div>
    <input v-model="firstName" placeholder="이름" />
    <input v-model="lastName" placeholder="성" />

    <p>전체 이름: {{ fullName }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      firstName: '',
      lastName: ''
    }
  },

  // ✅ 파생된 값: fullName
  computed: {
    fullName() {
      return `${this.firstName} ${this.lastName}`;
    }
  },

  // ✅ fullName이 바뀔 때 API 호출 또는 로그 출력
  watch: {
    fullName(newValue, oldValue) {
      console.log(`이름이 '${oldValue}'에서 '${newValue}'로 바뀌었습니다.`);

      // 가상의 API 호출 (실제로는 axios 사용 가능)
      // axios.post('/api/log', { fullName: newValue });
    }
  }
}
</script>
```