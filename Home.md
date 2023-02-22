## React Component 2種寫法

1. Function
```typescript
const App: React.FC = () => {
  return <h1>Hello Function</h1> 
}
```

2. Class
```typescript
class App2 extends React.Component {
  // 這邊是一個render function
  render(): React.ReactNode {
      return <h1>Hello Class</h1>
  }
}
```

## 使用useState來動態更新畫面
```typescript
import React, { useState } from 'react';

// props state
const App: React.FC = () => {
  // const num = 0

  const [num, setNum] = useState(0)

  function btnClickHandler() {
    setNum(num + 1)
  }

  return <>
    <h1>計數器：{num}</h1> 
    <Btn currentNum={num} onClickHandler={btnClickHandler} />
  </>
}
```
