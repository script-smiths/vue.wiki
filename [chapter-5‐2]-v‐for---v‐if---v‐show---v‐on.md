## 5.5 리스트 랜더링(v-for)

- 주로 select의 option, table 의 tr 데이터 등 반복되는 객체를 처리할 때 사용함.
- `v-for="(item, index) in items`

```vue
<template>
  <div>
    <table>
      <thead>
      <tr>
        <th>제품명</th>
        <th>가격</th>
        <th>카테고리</th>
        <th>배송료</th>
      </tr>
      </thead>
      <tbody>
      <tr :key="i" v-for="(product,i) in productList">
        <td>{{product.product_name}}</td>
        <td>{{product.price}}</td>
        <td>{{product.category}}</td>
        <td>{{product.delivery_price}}</td>
      </tr>
      </tbody>
    </table>
  </div>
</template>
<script>
export default {
  data() {
    return {
      productList: [
        {"product_name":"기계식키보드","price":25000,"category":"노트북/태블릿","delivery_price":5000},
        {"product_name":"무선마우스","price":12000,"category":"노트북/태블릿","delivery_price":5000},
        {"product_name":"아이패드","price":725000,"category":"노트북/태블릿","delivery_price":5000},
        {"product_name":"태블릿거치대","price":32000,"category":"노트북/태블릿","delivery_price":5000},
        {"product_name":"무선충전기","price":42000,"category":"노트북/태블릿","delivery_price":5000}
      ]
    };
  }
}
</script>
<style scoped>
table {
  font-family: arial, sans-serif;
  border-collapse: collapse;
  width: 100%;
}

td, th {
  border: 1px solid #dddddd;
  text-align: left;
  padding: 8px;
}
</style>
```

## 5.6 랜더링 문법(v-if, v-show)
### 🔖  v-if
- v-if : 디렉티브가 true 를 리턴할 경우에 랜더링한다.

```vue
<template>
  <div>
    <h1 v-if="type==='A'">A</h1>
    <h1 v-else-if="type==='B'">B</h1>
    <h1 v-else>C</h1>
  </div>
</template>
<script>
export default {
  data() {
    return {
      type: 'A'
    };
  }
}
</script>
```

### 🔖 v-show 와 v-if 차이점
- v-if : 조건을 만족하면 그 순간에 html 블록이 생성되고, 조건에 만족하지 않으면 html 블록은 삭제된다. 
- v-show : 조건 만족 여부에 상관없이 html 블록이 생성되며, 조건을 만족하면 css display 를 이용해 화면에 나타내거나 숨긴다. 조건 만족 여부와 상관없이 무조건 랜더링 된다.

#### :notebook:  정리
- v-if : html 블록이 조건에 따라 <ins>**생성**</ins> 또는 <ins>**제거**</ins>된다.
- v-show : html 블록이 <ins>**무조건 생성**</ins>된다. 보이고 안보이고는 css 로 조정한다.

>[!TIP]
> v-if 의 경우 toggle 이 일어날 때, 실제로 블록을 생성했다가 삭제했다가 하기 때문에 더 많은 자원을 사용하게 된다. 따라서 해당 html 블록이 화면 내에서 자주 toggle 되는 경우에는 v-show 를 사용하는 것이 좋다.

## 5.7 이벤트 처리(v-on)
vue 컴포넌트에서 이벤트를 처리할 때는 v-on (@) 디렉티브를 사용한다.

### 🔖  클릭 이벤트(v-on:click)
- `@click="메소드명"` 으로 사용한다.
- 클릭 이벤트 발생 시 여러 개의 함수를 호출하고 싶다면 `@click="one, two()"` 이렇게 사용하면 된다.

```vue
<template>
  <div>
    <button type="button" @click="increaseCounter">Add 1</button>
    <p>The counter is : {{counter}} </p>
  </div>
</template>
<script>
export default {
  data() {
    return {
      counter: 0
    };
  },
  methods: {
    increaseCounter(){
      this.counter = this.counter + 1;
    }
  }
}
</script>
```

### 🔖  Change 이벤트
- `@change="메소드명"` 으로 사용한다.
- html select 태그에서 자주 사용함.
  - option 이 변경될 때마다 change 이벤트가 발생한다.

```vue
<template>
  <select v-model="selectedValue" @change="changeSelect">
    <option value="서울">서울</option>
    <option value="부산">부산</option>
    <option value="제주">제주</option>
  </select>
</template>
<script>
export default {
  data() {
    return {
      selectedValue: ''
    };
  },
  methods: {
    changeSelect(){
      alert(this.selectedValue);
    }
  }
}
</script>
```

### 🔖  Key 이벤트
- 사용자로부터 키가 입력되었는지 감지하는 이벤트

다음과 같이 엔터키가 입력되었을 때 이벤트를 적용할 수 있다.

`<input @keyup.enter="submit" />`

엔터키 이외에도 다음과 같은 key 이벤트를 제공한다.
|key|
|------|
|`.enter`|
|`.tab`|
|`delete`|
|`.esc`|
|`.space`|
|`.up`|
|`.down`|
|`.left`|
|`.right`|
