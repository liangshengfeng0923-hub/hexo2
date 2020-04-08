---
title: react-router
category:
  - 前端
tags:
  - react
  - react-router
date: 2020-04-03 16:02:07
---


## react-router

### 开始

react-router 是对你前端路由的管理配置.

#### <font color='#ef0522'>注意</font>

React项目的可用的路由库是`React-Router`,当然这也是官方支持的。它也分为：

- react-router 核心组件

- react-router-dom 应用于浏览器端的路由库（单独使用包含了react-router的核心部分）

- react-router-native 应用于native端的路由
<!-- more -->
我用的web端路由库:

```json
{
	"react-router-dom": "^5.1.2"
}
```

具体看[官方网站 https://reacttraining.com/react-router/web/guides/quick-start](<https://reacttraining.com/react-router/web/guides/quick-start>).

#### 安装

```shell
npm install --save react-router-dom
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

这里我们只讲前两种.

##### BrowseRouter

就是我们常见的url,history模式.

你可能也注意到了我们之前用得都是这个 Router,它得路径就是斜杠加路径完事.

但是它也有几个参数,

```json
{
    basename: '根路径',
    forceRefresh: '是否刷新',
}
```

```js
import React from 'react';
import { BrowserRouter, Route, Link } from 'react-router-dom';
import About from './About';

export default function App() {
  return (
    <BrowserRouter basename='/browser'>
      <nav>
        <Link to='/about'>to about</Link>
      </nav>
      <Route path='/about' component={About} />
    </BrowserRouter>
  );
}
```

此时设置的根路径是:/browser,

![react-router-3](react-router/assets/react-router-3-1585059032007.gif)

##### HashRouter

这种Router模式是hash模式.不像之前直接后面跟斜杠路径,而是hash值.

配置项:

```json
{
    basename: '根路径',
    hashType: '有三种选择:slash(default),noslash,hashbang'
}
```

示例: 默认 hashType

```js
import React from 'react';
import { HashRouter, Link, Route } from 'react-router-dom';
import About from './About';

export default function App() {
  return (
    <HashRouter basename='/root'>
      <nav>
        <Link to='/about'>to about</Link>
      </nav>
      <Route exact path='/about' component={About} />
    </HashRouter>
  );
}
```

默认 hashType模式 slash.

![react-router-hash-root](react-router/assets/react-router-hash-root.gif)

示例: noslash

![react-router-hash-root-2](react-router/assets/react-router-hash-root-2.gif)

两种类型区别就在于多了一个斜杠.

#### Route

The Route component is perhaps the most important component in React Router to understand and learn to use well. Its most basic responsibility is to render some UI when its `path` matches the current URL.

必须与Router一起使用,然后会在Router里去匹配地址,找到Route.

从之前例子中我们可以看出来,Route相当于二级路径.

##### props

对于Route的props有:

- match
- location
- history

首先match是有关路径上的参数:

```js
import React from 'react';
import { BrowserRouter as Router, Route } from 'react-router-dom';
import User from './User';

export default function App(props) {
  return (
    <Router>
      <Route path='/user/:username' component={User} />
    </Router>
  );
}
```

```js
import React from 'react';

export default function User(props) {
  return (
    <h2>hello {props.match.params.username}</h2>
  );
}
```

![1585065479312](react-router/assets/1585065479312.png)

其他信息:

![1585065659370](react-router/assets/1585065659370.png)

至于history,就是提供了历史前进后退得函数.

![1585065716751](react-router/assets/1585065716751.png)

- `push(path, [state])` - 跳转到指定路径
- `replace(path, [state])` - 直接替换路径
- `go(n)` - 历史前进几步
- `goBack()` - 历史后退几步
- `goForward()` - 相当于 go(1).

##### exact属性

路径匹配的严格程度.

|  path  | location.pathname |  exact  | matches? |
| :----: | :---------------: | :-----: | :------: |
| `/one` |    `/one/two`     | `true`  |    no    |
| `/one` |    `/one/two`     | `false` |   yes    |

##### **sensitive属性**

表示是否大小写敏感.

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

### Hook 钩子

react-router-dom 中提供了一些方法.

- useHistory
- useLocation
- useParams
- useRouteMatch

这些可以获取其对象,其实也可以通过props获取到.

示例:

```js
import { useHistory } from 'react-router-dom';
const history = useHistory();
```

