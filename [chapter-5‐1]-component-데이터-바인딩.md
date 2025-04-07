## 5.4 데이터 바인딩
- 양방향 데이터 바인딩 지원 : Model 에서 데이터 정의 후 View 와 연결하면 둘 중 한쪽에 변경이 일어났을 때 다른 한쪽에 자동으로 반영됨.

### 문자열 데이터 바인딩
```vue
<template>
  <H1>
    Hello, {{title}}!
  </H1>
</template>
<script>
export default {
  data() {
    return {
      title: 'world',
    };
  }
}
</script>
```
- 문자열 데이터 바인딩의 경우 data 에 정의된 title 이 template 의 {{title}} 부분에 바인딩 된다.

### raw HTML 데이터 바인딩
```vue
<template>
<div>
  <div>{{htmlString}}</div>
  <div v-html="htmlString"></div>
</div>
</template>
<script>
export default {
 data() {
   return {
     htmlString: '<p style="color:red;">This is a red string.</p>'
   };
 }
}
</script>
```
- 실제 HTML 로 출력하려면 v-html 디렉티브를 사용해야 한다.

![image](https://github.com/user-attachments/assets/5bcc4a63-333a-409f-bf91-e25441b702db)

### Form 입력 데이터 바인딩
#### 🔖 input type=text
```vue
<template>
  <div>
    <input v-model="message" placeholder="메시지를 입력하세요" />
    <p>입력한 메시지: {{ message }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      message: ''
    }
  }
}
</script>
```
- data 에 정의된 데이터 변수를 v-model 에 넣어주면 모델인 data 와 뷰인 input type=text 의 value 속성이 서로 양방향으로 데이터 바인딩 된다.

#### 🔖 input type=number
```vue
<template>
  <div>
    <input type="number" v-model.number="age" />
    <p>입력한 나이: {{ age }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      age: null
    }
  }
}
</script>
```
- v-model.number → 자동으로 입력 값을 숫자로 형변환해 준다.
(기본 v-model은 문자열로 입력값을 바인딩함.)
- age 값은 null, 10, 20 이런 식으로 숫자형 데이터로 유지됨.

> [!IMPORTANT]
> 만약 .number 수식어를 빼고 그냥 v-model="age"만 쓰면 입력값이 문자열로 들어와서
typeof age는 "string"이 된다. 숫자 연산이 필요한 경우 .number를 꼭 붙이는 것이 좋다.

#### 🔖 Textarea
```vue
<template>
  <div>
    <textarea v-model="content" placeholder="내용을 입력하세요" rows="5" cols="30"></textarea>
    <p>입력한 내용:</p>
    <pre>{{ content }}</pre>
  </div>
</template>

<script>
export default {
  data() {
    return {
      content: ''
    }
  }
}
</script>
```

#### 🔖 Select
```vue
<template>
  <div>
    <select v-model="selected">
      <option disabled value="">선택하세요</option>
      <option>사과</option>
      <option>바나나</option>
      <option>체리</option>
    </select>
    <p>선택한 과일: {{ selected }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      selected: ''
    }
  }
}
</script>
```

#### 🔖 Checkbox
```vue
<template>
  <div>
    <input type="checkbox" v-model="checked" />
    <p>체크 상태: {{ checked }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      checked: false
    }
  }
}
</script>
```
- 체크박스의 경우 input type=text, select 와 다르게 value 속성이 아닌, checked 속성을 이용한다!
- ⚠️ 만약 value 속성에 데이터 바인딩을 하려면 `v-bind:value` 를 사용해야 한다.

#### 🔖 Multi Checkbox
```vue
<template>
<div>
   <label><input type="checkbox" value="서울" v-model="checked"> 서울</label>
   <label><input type="checkbox" value="부산" v-model="checked"> 부산</label>
   <label><input type="checkbox" value="제주" v-model="checked"> 제주</label>
   <br>
   <span>체크한 지역: {{ checked }}</span>
</div>
</template>
<script>
export default {
 data() {
   return {
     checked: []
   };
 }
}
</script>
```
- 여러 개의 체크박스를 사용할 때는 배열을 이용해 데이터를 바인딩해 한 번에 처리 가능!

#### 🔖 Radio
```vue
<template>
  <div>
    <label><input type="radio" v-bind:value="radioValue1" v-model="picked"> 서울</label>
    <label><input type="radio" v-bind:value="radioValue2" v-model="picked"> 부산</label>
    <label><input type="radio" v-bind:value="radioValue3" v-model="picked"> 제주</label>
    <br>
    <span>선택한 지역: {{ picked }}</span>
  </div>
</template>
<script>
export default {
  data() {
    return {
      picked: '',
      radioValue1: '서울',
      radioValue2: '부산',
      radioValue3: '제주',
    };
  }
}
</script>
```
- 라디오 역시 체크박스와 마찬가지로 value 속성이 아닌 checked 속성과 바인딩 된다.
- ⚠️ 만약 value 속성에 데이터 바인딩을 하려면 `v-bind:value` 를 사용해야 한다.

### 속성
value 를 제외한 HTML 객체의 속성(attribute)에 데이터를 바인딩 하기 위해서 `v-bind:`(`:`) 디렉티브를 사용한다.

#### 🔖 Img src
```vue
<template>
  <div>
    <img v-bind:src="imageUrl" alt="고양이" width="200" />
    <p>이미지 경로: {{ imageUrl }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      imageUrl: 'https://placekitten.com/200/300'
    }
  }
}
</script>
```

#### 🔖 button disabled
특정 조건이 만족되었을 때 버튼이 클릭되게 할 수 있다. disabled 속성이 true 이면 버튼이 비활성화 된다.

```vue
<template>
  <div>
    <input type="text" v-model="textValue" />
    <button type="button" v-bind:disabled="textValue===''">Click</button>
  </div>
</template>
<script>
export default {
  data() {
    return {
      textValue: ""
    };
  }
}
</script>
```

### 클래스 바인딩
기존 HTML 클래스 속성도 사용할 수 있고 `v-bind:class` 로 조건에 따라 추가적으로 적용할 수 있다.

```vue
<template>
  <div
      class="container"
      v-bind:class="{ active: isActive, 'text-red': hasError }"
  >Class Binding</div>
</template>
<script>
export default {
  data() {
    return {
      isActive: true,
      hasError: false
    };
  }
}
</script>
<style scoped>
.container {
  width: 100%;
  height: 200px;
}

.active {
  background-color: yellow;
  font-weight: bold;
}

.text-red {
  color: red;
}
</style>
```
- 바인딩 할 클래스(`.active`, `.text-red`)를 key 로, true/false 를 나타낼 값(`isActive`, `hasError`)을 value 로 v-bind:class 에 매핑한다.
- 위 예제에서는 `class="container active"` 이 적용되고, hasError 가 true 가 되면 `class="container active text-red"` 가 적용된다.

다음과 같이 배열로 클래스를 바인딩 할 수 있다. 이 경우에는 true/false 로 조절할 수 없다.
```vue
<template>
  <div
      class="container"
      v-bind:class="[activeClass, errorClass]"
  >Class Binding</div>
</template>
<script>
export default {
  data() {
    return {
      activeClass: 'active',
      errorClass: 'text-red'
    };
  }
}
</script>
<style scoped>
.container {
  width: 100%;
  height: 200px;
}

.active {
  background-color: yellow;
  font-weight: bold;
}

.text-red {
  color: red;
}
</style>
```

### 인라인 스타일 바인딩
```vue
<template>
  <div v-bind:style="styleObject">인라인 스타일 바인딩</div>
</template>
<script>
export default {
  data() {
    return {
      styleObject: {
        color: 'red',
        fontSize: '13px'
      }
    };
  }
}
</script>
```
- 데이터를 오브젝트로 선언해 바인딩 할 수 있다.

```vue
<template>
  <div :style="[baseStyle, emphasisStyle]">
    스타일 배열 바인딩 예제입니다!
  </div>
</template>

<script>
export default {
  data() {
    return {
      baseStyle: {
        color: 'white',
        backgroundColor: 'steelblue',
        padding: '10px'
      },
      emphasisStyle: {
        fontWeight: 'bold',
        fontSize: '20px'
      }
    }
  }
}
</script>
```
- 위 클래스 배열 바인딩과 마찬가지로 배열로 바인딩 가능하다.