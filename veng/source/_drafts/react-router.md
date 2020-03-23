---
title: react-router
category:
- 前端
tags:
- react
- react-router
---

## react-router

### 开始

react-router 是对你前端路由的管理配置.

#### <font color='#ef0522'>注意</font>

我用的是目前的最新版的`react-router`,网上许多都是以前的版本,现在的版本对以前版本兼容性并不是很好,注意到有关`react-router`标签组件的都转移到`react-router-dom`里,因为路由可以通过配置对象来配置或者通过标签来配置,以下是我所用的版本:

```json
{
    "react-router": "^5.1.2",
	"react-router-dom": "^5.1.2"
}
```

具体看[官方网站 https://reacttraining.com/react-router/web/guides/quick-start](<https://reacttraining.com/react-router/web/guides/quick-start>).

#### 安装

```shell
npm install --save react-router react-router-dom
```

#### 简单使用

示例:比如一个页面有导航栏跟内容.

`index-router.js`: 主页面

```js
import React, { Component } from 'react';
import { Link, Router, Switch, Route } from 'react-router-dom';
import About from './About';
import Inbox from './Inbox';

class IndexRouter extends Component {
  render() {
    return (
      <Router>
        <h1>app</h1>
        <nav>
          <ul>
            <li><Link to='about'>to About</Link></li>
            <li><Link to='inbox'>to Inbox</Link></li>
          </ul>
        </nav>
        <Switch>
          <Route path='/about' component={About} />
          <Route path='/inbox'>
            <Inbox />
          </Route>
        </Switch>
      </Router>
    );
  }
}

ReactDOM.render(<IndexRouter/>, document.getElementById('root'));
```

现在我们主页有一个导航栏,Link标签是来自`react-router-dom`.

这样形成的效果为:

![react-router-0](react-router/assets/react-router-0.gif)

这里用到了 Link, Switch, Router,Route.

### react-router-dom组件

#### Link

替代了`<a/>`标签,而且比其更多的扩展.

属性`to`来指向要跳转的地方,可以是字符串,可以是对象,可以是一个function.

当是字符串的时,字符串要指向跳转的地址location,第一个斜杠加不加结果都一样.

```html
<Link to='about'/>
<!-- or -->
<Link to='/about'/>
```

当是对象的时候,与字符串的时候有了更多的扩展,对象结构有:

```json
{
    pathname: '表示链接的地址,跟字符串时一样',
    search: '表示地址query的参数,如 ?sort=name',
    hash: '表示地址的hash,如 #about',
    state: '保存状态到该地址 官方:State to persist to the location',
}
```

示例:

```js
import React from 'react';
import { BrowserRouter as Router, Switch, Route } from 'react-router-dom';
import { Link } from 'react-router-dom';
import About from './About';

export default function App(props) {
  const location = {
    pathname: 'about',
    search: '?to=about',
    hash: '#a',
    state: {
      test: 'value'
    }
  };
  return (
    <Router>
      <nav>
        <Link to={location} >to about</Link>
      </nav>
      <Switch>
        <Route path='/about' component={About} />
      </Switch>
    </Router>
  );
}
```



效果:

![react-router-1](react-router/assets/react-router-1.gif)

对于`state`,关于官方的解释我也是一知半解,总之它会把该数值传给`About`组件,在`props`的`location`中存着:

![1584986174433](react-router/assets/1584986174433.png)

从图可知,to中的对象都在location里存着.

#### Router

The common low-level interface for all router components. Typically apps will use one of the high-level routers instead.

就是说Router只是一个所有router组件的公共接口,要使用则用它的实现类组件:

- `<BrowserRouter>`
- `<HashRouter>`
- `<MemoryRouter>`
- `<NativeRouter>`
- `<StaticRouter>`

##### BrowseRouter

就是我们常见的url.

你可能也注意到了我们之前用得都是这个 Router,它得路径就是斜杠加路径完事.

但是它也有几个参数,

```json
{
    basename: '根路径',
    forceRefresh: '是否刷新'
}
```



#### Switch

Renders the first child `<Route>` or `<Redirect>`that matches the location.

就是说如果有多个路由匹配一样,那么只会渲染第一个`route`.

示例:

**不用switch**:

```js
import React from 'react';
import { Route, BrowserRouter as Router } from 'react-router-dom';
import About from './About';
import Inbox from './Inbox';

export default function App() {
  return (
    <Router>
        <Route path='/about' component={About} />
        <Route path='/about' component={Inbox} />
    </Router>
  );
}
```

这里同一个地址,我们有两个组件,我们没有用 `Switch `结果会是这样,两个都显示:

![1584987506035](react-router/assets/1584987506035.png)

**使用 switch:**

```js
import React from 'react';
import { Route, BrowserRouter as Router, Switch } from 'react-router-dom';
import About from './About';
import Inbox from './Inbox';

export default function App() {
  return (
    <Router>
      <Switch>
        <Route path='/about' component={About} />
        <Route path='/about' component={Inbox} />
      </Switch>
    </Router>
  );
}
```

结果会是这样,只会渲染第一个:

![1584988002294](react-router/assets/1584988002294.png)