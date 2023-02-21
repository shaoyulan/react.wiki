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