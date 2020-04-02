---
title: react-hook
category:
- 前端
tags:
- react
- hook
---

## react-hook

### 开始

我们知道之前用`state`保存组件的状态.但是必须在`class`里使用,现在有了`hook`就可以在函数组件里使用`state`.

> *Hook* 是 React 16.8 的新增特性。

示例:简单使用

```js
import React, { useState } from 'react';

function Example() {
  // 声明一个新的叫做 “count” 的 state 变量
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

这里使用了一个`useState`的函数来保存`state`.

### effect hook

可以替代 `class `中的有关生命周期的方法.