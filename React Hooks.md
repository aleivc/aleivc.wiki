### useRef() 缓存变量
```javascript
import React from 'react';

export default function App() {
    // 一旦函数刷新，foo 的值就会被重置
    const foo = 0;
    console.log(foo);
    // 可以采用useRef()去缓存
    const pre = React.useRef(null);
    console.log(pre);
    
    const [counter, setCounter] = React.useState(0);
    return (
        <div>
            <p>当前的值: {counter}</p>
            <p>之前的值: {pre.current ? pre.current : 'not set'}</p>
            <button onClick={() => {pre.current = counter; setCounter(x => x + 1)}}>click me to add</button>
            <button onClick={() => {pre.current = counter; setCounter(x => x - 1)}}>click me to remove</button>
        </div>  
    )
}
```