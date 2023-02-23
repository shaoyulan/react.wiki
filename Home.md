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
    // 執行setNum後就會觸發重新渲染
    setNum(num + 1)
  }

  return <>
    <h1>計數器：{num}</h1> 
    <Btn currentNum={num} onClickHandler={btnClickHandler} />
  </>
}
```

## 使用useEffect來監聽特定資料
```typescript
 const [score, setScore] = useState(0)

  useEffect(() => {
    // 至少會執行一次
    const currentScore = getCurrentScore() + getScoreByBoardName(boardName)
    setScore(currentScore)
  }, [ /*當放在這裡的變數發生改動時，就執行*/ ])
```

## 使用useState的set函式有2種寫法
```typescript
const [counter, setCounter] = useState(0);

// 傳入function
setCounter(function(prev: number){
   // 回傳新的值
   return prev + 1
});

// 傳入新的值
setCounter(counter + 1)
```

## 生命週期寫法只存在於Class component
```typescript
class ScoreBoardB extends React.Component<BProps, BState> {
  // 組件被安裝時 (這種寫法只有class有)
  componentDidMount() {
    // this.setState({
    //   totalScore: getCurrentScore() + getScoreByBoardName('boardB')
    // })
  }
}
```

## useState需要避免造成無窮迴圈
```typescript
import React, { useEffect, useState } from 'react' 

const App: React.FC = () => {

   const [text, setText] = useState('偶數')
   
   // setText 會讓本元件重新喧染，導致setText再次執行，然後又重新渲染，造成迴圈
   setText("xxx")
}

```

## 元件下次渲染之前要執行的邏輯，可透過在useEffect返回function來達成
```typescript
const App: React.FC = () => {

  const [counter, setCounter] = useState(0)

  useEffect(() => {
    interval = setInterval(() => {
      num++
      console.log(num)
    }, 1000)
    
    // 這裡返回的函式，會在元件下次選染前先執行
    return () => {
      // TODO del
      console.log('pre re-render')
      if (interval !== null) {
        clearInterval(interval)
        num = 0
      }
    }
  }, [counter])

}
```