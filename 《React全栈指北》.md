## 作者
*[下午茶溢栈](http://me.zpm.wiki)*  
励志成为一名兴趣使然的Hacker

-----------
## 题谢
#### 献给兴趣使然的人
#### Live in the future, then build what is missing.   --《黑客与画家》  
-----------
## 致谢
- 感谢自己的兴趣使然
- 感谢家人的无私帮助
- 感谢小徐的灵魂慰藉
- 感谢同事的旁听激励
- 感谢公司的鞭策支持

  要是没有大家的支持和帮助，此书将荡然无存。  
-----------
## 前言
随着智能移动终端的普及和分布式互联网技术的发展，人们越来越多的通过浏览器进行学习，工作，娱乐。  
而这种正向的反馈反过来又促进了互联网软硬件的发展，这使得Web开发领域每天都充斥着变化和挑战。  
但总的来说，Web的发展是循序渐进，有理有据的。个人浅显的认识是Web领域可按年代划分为如下大致的几个阶段：  

- 1980 年代 太古代
  > Web的概念还没有出现，但无论是Linux还是开源的思想都将会在未来影响着Web的发展
- 1990 年代 元古代
  > HTML、URL和HTTP Web的三大基石出现了  
  > 各种浏览器层出不穷    
  > W3C组织诞生  
  > HTML的多样渲染强化：Javascript1.0/CSS1.0  
  > 动态网页技术的出现：CGI/PHP/ASP/JSP  
- 2000 年代 古生代
  > 三大件(Html，Css，Js)逐渐成熟  
  > 遍地动态页面  
  >分布式框架出现：J2EE/.Net  
  >框架横飞的年代：MVC，ORM  
  >REST模式与JSON的诞生(前后端分离的基础)  
  >AJAX/JQuery诞生（性能/易用性）  
- 2010 年代 中生代
  > 前后端分离的Web应用遍地开花
  > 前端组件化的技术出现（React/Vue/Angula）  
  > JavaScript不断升级换代  
  > 自动化测试/运维技术出现 （DevOps等）  
  > 分布式框架逐步成熟  （SpringBoot/Cloud和其生态圈）
  > 云的概念诞生（降低了Web行业的门槛）  
  > 各种跨平台技术出现  
  > 开源的Chrome内核逐步占领市场
- 2020 年代 新生代  
  > React/Vue/Angula如火如荼  
  > 云存储和云服务体系越来越完备  
  > 5G诞生
- 2030 年代 ???

如此看来Web邻域从诞生到现在其实发展了30年，Web技术的迭代速度可以说是前所未有的，这30年间所谓沧海变了桑田。  
对此，Web的世界里，我自己总结了一句话：**五年出新，十年换代。**

-----------
## 目录
第零章. 前端发展趋势  
> 0.1 组件化  
> 0.2 工程化  
>0.3 跨平台  
>0.4 跟上节奏  

第一章. React设计哲学  
>1.1 设计模式之组合模式  
>1.2 万物皆组件  
>1.3 数据驱动UI  
>1.4 组件与Hooks
>1.5 JSX
>1.6 SPA  
>1.7 视图分割的艺术   
>1.8 进阶指南

第二章. React生态圈  
>2.1 ECMAScript6+  
>>2.1.1 常见语法  
>>2.1.2 进阶指南  

>2.2 强大的Typescript  
>>2.2.1 常见语法  
>>2.2.2 进阶指南  

>2.3 组件库  
>>2.3.1 material-ui  
>>2.3.2 进阶指南  

>2.4 路由  
>>2.4.1 react-router
>>2.4.2 进阶指南  

>2.5 状态管理  
>>2.5.1 Redux核心概念  
>>2.5.2 [RTK](https://redux-toolkit.js.org/)  
>>2.5.3 进阶指南  

>2.6 Redux中间件  
>>2.6.1 redux-thunk  
>>2.6.2 redux-saga  
>>2.6.3 redux-persist  

>2.7 服务器通信  
>>2.7.1 fetch  
>>2.7.2 axios  
>>2.7.3 react-query/swr  
>>2.7.4 Apollo  

>2.8 编译器  
>>2.8.1 babel  
>>2.8.2 进阶指南   

2.9 打包器  
    2.9.1 webpack  
    2.9.2 进阶指南  
2.10 代码风格检查  
    2.10.1  eslint  
    2.10.2  pitterc  
    2.10.3 进阶指南   
2.11 本地持久化  
    2.11.1 轻量持久化：Cookie 与SessionStorage 、LocalStorage    
    2.11.2 重量持久化：indexDB  
    2.11.3 封装库：localForage引擎  
2.12 国际化  
    2.12.1 react-i18next  
    2.12.2 进阶指南  
2.13 组件展示  
    2.13.1 storybook  
    2.13.2 进阶指南  
2.14 自动化测试  
    2.14.1 Jest  
    2.14.2 testing-libary  
    2.14.3 puppeteer  
    2.14.4 进阶指南   
2.15 自动化构建  
    2.15.1 gulp  
    2.15.2 进阶指南   
2.16 静态网站生成  
    2.16.1 Gatsby.js  
    2.16.2 进阶指南   
2.17 服务器渲染    
    2.17.1 Next.js  
    2.17.2 进阶指南   
2.18 脚手架    
    2.18.1 creact-react-app  
    2.18.2 creact-react-fullstack-app  
    2.18.3 进阶指南   
2.19 神级仓库推荐  
    2.19.1 拖放 reat-dnd/reat-b-dnd  
    2.19.2 时间处理 moment.js/day.js  
    2.19.3 富文本编辑器 darft  
    2.19.4 表格/数据网格 React-Table  
    2.19.5 无限滚动 react-virtualized    
    2.19.6 图表库 echarts  
    2.19.7 动画库 react-motion    
    2.19.7 展览板   
    2.19.8 CRA注入库 @craco/craco  
2.20 ReactNative技术栈  
    2.20.1 移动跨平台开发   
    2.20.2 环境搭建  
    2.20.3 基础构建  
    2.20.4 打包部署  
2.21 Electron技术栈  
    2.21.1 桌面端跨平台开发   
    2.21.2 Electron技术架构    
    2.21.3 环境搭建  
    2.21.4 基础构建  
    2.21.5 打包部署  
2.22 持续学习  

第三章. 最佳实践  
● React项目(通用)  
> 0. 快速启动React工程
> 1. 目录层级
> 2. 规约
> 3.
> 4. 
> 5. 
> 6. 
> 7. 
● React Native项目(移动端)
> 0. 快速启动React Native工程
> 1. 
> 2. 
> 3. 
> 4. 
> 5. 
> 6. 
> 7. 
● Electron项目(桌面开发)
> 0. 快速启动Electron工程
> 1. 
> 2. 
> 3. 
> 4. 
> 5. 
> 6. 
> 7. 

第四章. 跳坑指南
● 通用  
> 1. 配置代理
> 2. vscode配置

● React 
> 1. React容易犯的问题
> 2. Redux容易犯的问题
> 3. 打包常见问题
● React Native  
> 1. 
> 2. 
> 3. 
● Electron  
> 1. 
> 2. 
> 3. 

------------
### 第零章. 前端发展趋势
   放眼前端的发展轨迹，从最早的简单静态页面，再到动态页面，再到之后复杂的Web应用，互联网也从最早的少量军用发展到现在的人人皆用。这离不开硬件性能的发展，更高的硬件性能给浏览器提供了更多的空间去实现大规模应用。功能完备而便捷的Web应用又给浏览器带来了更多的用户，海量的用户带来的高并发访问与大批量数据又在促进着分布式系统的发展，而这些分布式系统又需要良好的物理设备支撑，从而又促进了硬件的发展。可见这完美的形成了闭环，而其中的核心就是人（用户）。
   （此处需要画图表现闭环效果）
   随着用户量的增多，应用的增多，作为管理/开发/维护者的我们需要参与的项目就会越多。  
   当你参与的项目愈来愈多后，你会发现很多功能是可以进行抽离共用的。

0.1 组件化
*    前提：  
   组件化的思想其实不是近期才出来的，也不是只有计算机行业在用，在其他行业这可能更多的称为“模块化/模组化”。  
*    为何而生：
> 在组件化之前我们往往是吧Html、Css、JS分开存放的，并且我们其实有点过程化开发的意味操作DOM，发起ajax请求，刷新数据，局部更新页面。这样的动作反反复复，甚至在同一个项目里同样的流程也许还要重复
*    概念：

*    目的：
   把前端UI开发进行解耦合，提高可复用性和可维护性。


0.2 工程化
    以前我们习惯把前端工程放入后台工程中，给人一种“附属品”的假象。
    当今前端开发日渐复杂，把前端工程独立出来进行管理显得尤为重要，  
    并且在模块化/组件化开发的今天我们还要更加注重工程的目录层级的设计。  
    好的层级为以后开发还有维护工作都可以带来便利。

0.3. 跨平台
   作为软件开发者我们都希望，一套代码处处运行。再不济，也希望可以一次学习，到处编写。
   我们希望自己的代码能够在各种平台上运行。基于以上诉求现在跨平台技术越来越多，
   就以React技术栈为例，ReactNative/Electron等技术，  
   为React代码在App以及桌面端运行带来了可能。
* 其背后的原理其实就两种
    * 利用chrom内核运行html/css/js。
    * 动态的编译为其他平台可运行的二进制文件。

0.4 跟上节奏  
   时代在进步，技术在快速迭代，如何跟上节奏去学习，无非以下几点：
   * 要有自己的想法，不要为了编程而编程，有想法就有动力  
   * 有了想法后要注重设计，要因技施策  
   * 有了好的设计就多上手尝试，先从简单的开始  
   * 从官方文档到开源社区逐步深入学习  
   * 遇到新东西先了解它为何而生，之后再深入学习其背后的哲学思想  
   * 持续关注趋势，拥抱变化  
------------
### 第一章 React设计哲学（结合代码逐步展开）
1.1 设计模式之组合模式  
   组合模式可以说是React组件嵌套的理论依据！  
   此处先不做展开，具体可参考下方链接：  
   [组合模式](https://refactoringguru.cn/design-patterns/composite)
---

1.2 万物皆组件  
   其实在前端的世界里，提出“组件”的概念之前已经有一个被称为“Atomic Design 原子化设计模式”的概念了。  
   这是在2013年由网页设计师Brad Frost从化学(元素周期表)中受到启发所提出的。  

* 基本理念？
>     原子（Atoms）结合在一起，形成分子（Molecures），进一步结合形成的生物体（Organisms），  
>     各种生物体聚合为模板（Templates），模板填充数据后形成页面（Pages）。  
* 如何理解？
>    原子（Atoms）: 在Web前端的世界里，UI上最小的东西就是单个HTML元素了，我们便把单个HTML元素（div/input/button等）看作一个原子，  
>    分子（Molecures）: 多个原子组合而成的东西称为分子,比如一个input输入框和一个button按钮（类似百度主页的搜索框与检索按钮）  
>    生物体（Organisms）: 分子与原子，分子与分子的组合物，比如再刚才的输入框与按钮分子的基础上再加上一个LOGO图片（img原子）  
>    模板（Templates）: 多个生物体组合而成，比如组成UI顶部的应用栏，UI中部的核心功能区，UI底部的导航等。但是要注意的是此时并没有具体数据，比如各个原子上的文字，图片等  
>    页面（Pages）: 在模板的基础上添加每个原子所需要的数据（文字/图片等等）。  
* 与组件化的关系？
>   不难看出，React提出的万物皆组件其实就是原子化设计模式的概括抽象版。  
>   React的世界观中，无论是“原子”还是“页面”均称为组件，这些组件的区别就是组件的规模了。    
>   我们往往称呼“页面”为一个“顶层组”件，“模板”为“根组件”，而更小的内容则称之为“子组件”。  
>   React为何不直接使用原子化设计的概念？我觉得这是因为自从React开源后，就希望依托广大的开源社区提供各种“可插拔”式支持来打造一个强大的React生态圈，  
>   对于一般的开发者而言我们希望使用“灵活而简洁”的开源模块，我们不希望使用一个库时，去学习太多的复杂的概念，这会带来一些心智负担。  
>   好比我们使用一些React社区开源的组件库时，我们关注的是每个组件提供的功能，这时候每个组件其实就是一个“原子”。  
>   但实际上，它们的底层可能是更多的原子（HTML元素）组成，可见开发这些组件库的成员和使用这些库的人员的角度是不同的：  
>   从原子化角度：  
>    * 开发这些组件库的成员：我写的是一个生物体，由小的原子（HTML元素）组成。  
>    * 使用这些组件库的成员：我用的是一个原子，我要用它来打造自己的组织。  
>   从组件化角度：  
>    * 开发这些组件库的成员：我写的是一个公共组件，由小的内部组件组成。  
>    * 使用这些组件库的成员：我用的是一个公共组件，我要用它来打造自己的根组件。  
> 所以，你可以发现，当你把这些统称为组件的时候，可以大大降低心智负担。

[参考链接1：Atomic Design](http://www.woshipm.com/pd/728887.html)  
[参考链接2：Demo](https://github.com/danilowoz/react-atomic-design)
---

1.3 数据驱动UI （state，props，context）  
   可以说这是React最为独特的地方了，在React的世界中，数据是能够驱动UI的存在。  
   也就是说：数据的变化会带来UI上的变化。结合React的特点（虚拟DOM），这些数据被划分为3大类：  
  * state：内部状态 （一种状态机）
  * props：外部属性（逐级传递）
  * context：外部属性（跳跃传递）

眼见为实！我们直接看源码
---
1.3.1 state是什么？
StateDemo组件中有一个h1标签显示一个数字，点击旁边按钮，显示的数字会+1。
```javascript
import React, { useState } from "react";

const StateDemo = () => {
  // 通过useState方法得到2个变量
  // counter就是一个“State”，而setCounter则是改变这个"state"(counter)的唯一方法。
  // 模板：  const [xxx, setXxxx] = useState(初始值);
  // 基于ES6元组，所以[]中无论如何命名第一个参数总是状态，第二个参数总是改变这个状态的方法。
  const [counter, setCounter] = useState(0); // useState是一个hooks，将在1.3章节展开
  const onClick = () => {
    // 调用修改counter的唯一方法setCounter
    // 使得counter将从 0的状态变为 0+1 的状态
    // 这个过程是异步的！
    // 执行完毕后counter状态发生了改变，react会自动监听这种变化。
    // 然后刷新当前组件（重新执行StateDemo）
    // <h1>{0}</h1> --> <h1>{1}</h1>
    // 从而UI也刷新了。
    setCounter(counter + 1);
  };

  // UI
  // 这种类似html的写法被称为JSX，后面在讨论。
  return (
    <>
      <h1>{counter}</h1>
      <button onClick={onClick}>+1</button>
    </>
  );
};
```
在上面的这个Demo中，我们单击了按钮后，counter的状态从0变为了1，  
状态（数据）发生了变化从而带来了UI的变化。
---
1.3.2 props是什么？
有两个组件，是父子关系。
Page是一个父组件，Title是一个子组件。
```javascript
import React from "react";

// 定义并导出一个Title组件
// 通过h1渲染出text的值
export const Title = (porps) => {
  // 从props中解析出text
  const {text} = porps; // 等价于 porps.test
  return (
      <h1>{text}</h1>
  );
};
```

显然，props起始就是传递给Title组件的一个参数，并且是一个对象！  
那么，如何传递？

```javascript
import React from "react";
import { Title } from "Title"; // 导入上面这个Title组件

// 一个Page组件，渲染出一个Title和一些段落
const Page = () => {
  // Title就像html标签一样使用。
  // 标签的所有属性总和就是 props对象！
  return (
    <>
    <Title text="Hello" />
    <p>...</p>
    </>
  );
};
```
像上面这样，“Hello”将会作为Title组件的一个props传递给  
Title组件内部的text变量。  
这样，只要有类似的需求，我们就可以复用这个Title组件了。  
---
1.3.3 context是什么？
最后，我们再聊聊context。  
我们假设刚才的Page组件也有自己的props  
那么需要在引用Page组件的组件中传递Page组件需要的props。  
如果那个组件也有props...  
这样你会发现，props逐层传递是非常费力的。  
context就是为了解决这个问题！  
有关它的用法，这里不做展开。REACT官网已经有详细的描述。  
请参考: [context](https://react.docschina.org/docs/context.html)
---

1.4 组件与Hooks（闭包）
1.4.1 React组件
在React的世界里，组件类型分为两种。
一种是class式组件（以下简称CC），一种是函数式组件（以下简称FC）。

- 相同点：
  都是 React组件。
  都有 state，props，context等基本的react概念
  ...

- 核心不同点：
  CC有生命周期，FC没有
  CC需要实例化，FC不需要
  CC中存在this，FC中没有
  同功能的组件，CC比FC复杂
  ...

从长远的角度看，推荐使用FC（函数式组件）。  
FC通常比CC更加高效,灵活, 是函数式编程的一个实践！  
那么，何时使用CC？  
当你需要严格控制各种生命周期或者FC无法满足特殊需求时，再考虑使用CC。  
（比如）[错误边界](https://react.docschina.org/docs/error-boundaries.html)
---

FC的出现促生了Hooks（钩子）这个概念。
Hooks又是什么？请先看看官方介绍。  
[官方介绍](https://react.docschina.org/docs/hooks-intro.html)
---
1.4.2 Hooks！
- 基本概念
Hooks 是 React 16.8 的新增特性。  
它可以让你在不编写 class 的情况下使用 state 以及其他的 React 特性。  
常用 Hooks有
- [useState](https://react.docschina.org/docs/hooks-state.html)
- [useEffect](https://react.docschina.org/docs/hooks-effect.html)
- [useRef](https://react.docschina.org/docs/hooks-reference.html#useref)
- [useCallback](https://react.docschina.org/docs/hooks-reference.html#usecontext)
- [useMemo](https://react.docschina.org/docs/hooks-reference.html#useMemo)
- [useReducer](https://react.docschina.org/docs/hooks-reference.html#useReducer)
- [useContext](https://react.docschina.org/docs/hooks-reference.html#useContext)
- [useLayoutEffect](https://react.docschina.org/docs/hooks-reference.html#useLayoutEffect)

另外社区中还衍生出了更多 API：[react-use](https://github.com/streamich/react-use)  
这里具体介绍一下前5个API：  

- 自定义Hooks
如何像react-use一样定义一个自己的Hooks呢？  
起始非常简单！这里直接通过一个例子讲解！  
现在假设我们需要一个叫useOnline的自定义Hooks，  
我们希望useOnline可以返回当前的网络状态。

定义useOnline钩子
```javascript
import { useState, useEffect } from "react";
// 返回当前的网络状态钩子
export const useOnline = () => {
  // 使用useState创建一个isOnline状态，并初始化。
  const [isOnline, setNetwork] = useState(window.navigator.onLine);
  // 更新状态的方法
  const updateNetwork = () => {
    setNetwork(window.navigator.onLine);
  };
  // 组件重新渲染时再次获取最新网络状态
  useEffect(() => {
    window.addEventListener("offline", updateNetwork);
    window.addEventListener("online", updateNetwork);
    // 组件卸载时解除绑定
    return () => {
      window.removeEventListener("offline", updateNetwork);
      window.removeEventListener("online", updateNetwork);
    };
  });
  // 返回最新isOnline状态
  return isOnline;
};
```
使用useOnline钩子
```javascript
import React from "react";
import {useOnline} from "./hooks";

const DemoWithOnline = () => {
// 通过useOnline自定义hook获取网络状态
// isOnline其实是一种state
const isOnline = useOnline();
return <h1>{isOnline? "在线": "离线"}</h1>
}
```
这就是一个自定义钩子了，过程其实大同小异。
如果你是一个JS高手，从上面的例子其实就可以看出
Hooks & 自定义Hooks本质是闭包！ 
如果你不懂什么是闭包，请务必学习
[闭包的概念](http://www.ruanyifeng.com/blog/2009/08/learning_javascript_closures.html)
我相信如果你熟悉闭包，那么就能轻易的定义自己的钩子！

1.5 JSX
 JSX是React特有的概念。它是一种语法糖！
 它通过仿HTML的语法，让你能够快速的打造组件！

 JS原始写法
```javascript
// 子组件1
const child1 = React.createElement('li',null,'Text1');
// 子组件2
const child2 = React.createElement('li',null,'Text2');
// 合成父组件
const root = React.createElement('ul', { className: 'my-list' }, child1, child2);
```
使用JSX语法糖写法
```javascript
// 父组件
const root = () => {
  <ul className="my-list">
     <li>Text1</li>
     <li>Text2</li>
   </ul>
}
```
不难看出，使用JSX大大提高了可读性！

[更多资料](https://react.docschina.org/docs/introducing-jsx.html)
[深入JSX](https://react.docschina.org/docs/jsx-in-depth.html)
---
1.6 SPA
   SPA是单页面应用（single page application）的缩写。  
   是一种只需要将单个页面加载到浏览器之中的Web应用程序。  

   我个人的理解，SPA是把整个应用都加载入内存，之后通过路由动态的“激活”一部分UI。  
   这样的好处是加载/切换页面速度很快，缺点是相对会吃内存一些。  

   REACT也有服务端渲染的库，只要不是有上百复杂页面或者需要极致的性能  
   SPA都是首选方案，毕竟当今的硬件设备性能都已经足够满足大型SPA了。  
---
1.7 视图分割的艺术
   视图分割其实是当今组件化开发最重要的一点，  
   打造一个有着高可维护性和高可复用性的Web项目，  
   秘诀就在前期对视图分割的粒度。

   如果我们拆分的过粗，比如一个页面就一个组件。  
   这样不利于组件复用，且后期维护性不好。  

   如果我们拆分的过细，又会导致组件层级嵌套过深，影响性能。  
   最佳实践是：组件的嵌套层级不要超过3层。  
---
1.8 进阶指南
- [使用React.setState需要注意的三点](https://www.cnblogs.com/little-ab/articles/6958852.html)
- [React 30天教程索引](https://segmentfault.com/a/1190000010516935)
- [30分钟精通HOOKS](https://segmentfault.com/a/1190000016950339)
- [React 合成事件](http://www.ptbird.cn/react-syntheticEvent.html)
- [React三种经典项目架构](https://blog.csdn.net/weixin_39939012/article/details/80962190)
- [什么时候使用 useMemo 和 useCallback](https://jancat.github.io/post/2019/translation-usememo-and-usecallback/)
- [useImperativeHandle](https://blog.csdn.net/weixin_43720095/article/details/104967478)
- [高质量React面试题](https://zhuanlan.zhihu.com/p/91725031)
- [Mixin、HOC](https://juejin.im/post/6844904158244372487)
- [总结 React 组件的三种写法 及最佳实践 ](https://www.cnblogs.com/mrfront/archive/2017/01/11/6275155.html)
- [React技术揭秘(源码刨析)](https://react.iamkasong.com/)
- [从零自己编写一个React框架](https://segmentfault.com/a/1190000020034137)
------------
### 第二章 React生态圈
2.1 ECMAScript6+  
    ECMAScript 6.0（以下简称 ES6）是 JavaScript 语言的下一代标准，已经在 2015 年 6 月正式发布了。  
    它的目标，是使得 JavaScript 语言可以用来编写复杂的大型应用程序，成为企业级开发语言。  

    简单的说，ECMAScript6(ES6)其实就是JS的一个比较新的版本,我们以前熟知的JS其实算是ECMAScript5(ES5)。  
    ES6比起ES5加了很多新功能，所以我们现在往往把新版本的JS称为ES6,ES7等。  
    从ES6开始，JS的升级速度越来越快了，基本上每年都会有所变化。  
    现在让我们来看看ES6的最核心最常用的语法吧。

2.1.1 常见语法  
- let/const
  我们现在使用let和const来定义变量了，相比以前的var，  
  它们最大的特色是都具有块级作用域，这大大提升了变量的可维护性，避免了var带来的困扰。  
```javascript
/**
 * 基本用法
 */
var x = 1;   // old
let y = 1;   // 新方法定义一个 y变量（可多次赋值）
const z = 1; // 新方法定义一个 z变量（只能赋一次值）
y = 2;  // 正确
z = 2;  // 错误 z已经是1了，不能再次赋值！

/**
 * 定义对象时有所不同
 */
// 使用let定义对象/数组
let obj1 = {
  name: "z"
};
// 使用const定义对象/数组
const obj2 = {
  name: "z"
};
obj1 = {} // 正确 可以给obj1重新任何赋值
obj2 = {} // 错误 不可以再给obj2重新赋值
obj2.name = "y" // 正确 可以再给obj2内部属性重新赋值

/**
 * 块级作用域！
 */
function Fn(){
  let age = 1;
  const obj = {
    data:"xxx"
  };
  const insideFn = function() {
    let _temp = "temp";
  }
  console.log(age);  // 正确
  console.log(obj); // 正确
  console.log(_temp); // undefined
}
console.log(age) // undefined 
console.log(obj) // undefined 
console.log(_temp) // undefined 
console.log(insideFn) // 正确
```
  从上面的例子不难看出let和const的特点。
  它们都具有块级作用域！都用来定义变量，但是const一旦被定义就引用（栈地址）就无法再更改了。  
  这也是为什么const对象获或者数组的内部还能更改（堆地址）。

- ...解构赋值
```javascript
/**
 * 基本用法
 */ 
let [a, b, c] = [1, 2, 3];
console.log(a) // 1 
console.log(b) // 2 
console.log(c) // 3 

let [head, ...tail] = [1, 2, 3, 4];
// head会自动对应数组的第一个元素
console.log(head) // 1 
// tail是包含剩下的元素的数组
console.log(tail) // [2, 3, 4]

const obj = {
    id: 1,
    name: "Zhang",
    age: 23
}
const { id , age, ...some } = obj;
// 解构出了对象中的id对应的值
console.log(id)  //1
// some是包含剩下的属性的对象
console.log(some) //  { name: "Zhang" }

/**
 * 特殊例子
 * 这种做法后续会在React复制上一个state/props时非常有用！
 * 会在跳坑指南中详细描述！
 */
const obj = {
  data:"some data"
}
const objCopy = {...obj};
// 上面的例子里obj和objCopy内的数据是一致的。
// 但是要注意的是二者的引用是不同的。
```
综上，当我们有一个复杂的数据结构需要被拆解时，解构赋值是非常方便的，可以让你写出优雅的代码！  

- ()=>{} 箭头函数
  箭头函数是普通函数的一个语法糖，建议多使用它！
```javascript
/**
 * 基本用法
 */
// old！
function add(number) {
   return number + 1;
}
// new！
const add = (number) => {number + 1}
// 二者调用一致 ： console.log(add(0))  //1 

/**
 * 箭头函数中没有this，也没有原型
 */
const fn = () => {
  console.log(this) // undefined
}

/**
 * 箭头函数不同于function，需要先定义后使用。
 */
doSome() // 错误！
const doSome = () => {}
doSome() // 正确！

/**
 * 花式定义
 */
const fn1 = () => {}; // 什么也不做
const fn2 = () => (); // 返回一个undefined
const fn3 = () => [1,2,3]; // 返回一个[1,2,3]
const fn4 = () => 1; // 返回1
const fn5 = () => undefined; // 返回undefined
const fn6 = (x,y) => x+y; // 返回 x+y的结果
const fn7 = (x,y) => {
  return x+y;  // 返回 x+y的结果, 等价于 fn6
}
```
- ``
  ``和单/双引号一样，用来定义一个字符串，  
  但是它可以在内部通过$符号加入变量！  
```javascript
const str1 = "1";
const str2 = "s";
// old!
const sub1 = str1 + str2; // "1s"
// new!
const sub2 = `${str1}${str2}`; // "1s"
```
由于它底层使用了concat，性能比+拼接字符串要好，请多多使用！  

- class
  从ES6开始现在支持定义class了，如果你熟悉面向对象的高级语言，你会非常熟悉它  
  但是class最终还是会转换为function！  
  少使用class,多使用箭头函数(function),可以提高性能！  

- Module 的语法
```javascript
/**
 * 导入
 */
// old!
let { stat, exists, readfile } = require('fs');
// new!
import { stat, exists, readFile } from 'fs';

/**
 * 导出
 */
export const x = 1;
//导出多个方法
export const fn1 = () => {};
export const fn2 = () => {};

// 在其他文件导入它们, 并给fn2换名字为fn3
import {x, fn1, fn2 as fn3} from "xx/xx" //xxxx是定义它们的文件相对路径

//默认导出（不推荐使用）（一个文件只能有一个默认导出）
const data = "xxx";
export default data;
// 在其他文件导入 data
import data from "xx/xx"; // data === "xxx"
import data1 from "xx/xx"; // data1 === "xxx" 虽然换了名字但还是data
// 正是因为默认导出名字可以被随意替换，基于可维护性考虑，不推荐。  
```

- async/await
  这是目前前端最易用的异步解决方案了。  
  前端异步发展从callback-->promise-->yield-->async/await  
  经历了种种实践，最终来到了现在的asnyc/await时代！  
```javascript
// callback
   let data;
   axios.get("/api", (err, res) => {
     if(!err) data = res.data;
   });

// promise
  const getData = (req) => {
  return new Promise((resolve, reject) => {
    axios.get("/api/", (err, res) => {
     err? reject(err) :  resolve(res.data)
    });
  });
  }
  getData(1).then((data)=>{
    // todo
  }).catch((err)=>{
    // todo
  })

// yield
function* g3() {
  yield* [1, 2];
  yield* "34";
  yield* arguments;
}
const iterator = g3(5, 6);
console.log(iterator.next()); // { value: 1, done: false }
console.log(iterator.next()); // { value: 2, done: false }
console.log(iterator.next()); // { value: "3", done: false }
console.log(iterator.next()); // { value: "4", done: false }
console.log(iterator.next()); // { value: 5, done: false }
console.log(iterator.next()); // { value: 6, done: false }
console.log(iterator.next()); // { value: undefined, done: true 

// async/await
const asyncFn = async() => {
  try {
    // getData处于resolve状态时data1获得返回的值
    const data1 = await getData(1); //getData是promise，如果不是会被自动转换为promise
    // 成功获得data1时才会继续执行下面的语句
    const data2 = await getData(data1); //getData是promise
    return {data1, data2}
  } 
  catch(e){
    // 上面任何一个await的方法被reject都会触发catch
    // todo
  }
}
```
  callback存在回调地狱问题,promise有些复杂,yield不好理解。  
  相比之下，async/await的方式更加“同步”一些。并且非常方便连续调用多个异步方法！  
  有时我们会定义一些promise方法然后在async/await中连续调用。  
  好在现在的各种库的异步方法基本上都是promise，所以一般都是直接使用async/await。  

2.1.2 进阶指南  
    - [ECMAScript是啥](https://baike.baidu.com/item/ECMAScript/1889420?fr=aladdin)
    - [《ECMAScript 6 入门》阮一峰](https://es6.ruanyifeng.com/)
    - [解构赋值原理](https://blog.csdn.net/zyz00000000/article/details/107629419)
    - [异步Promise及Async/Await可能最完整入门攻略](https://segmentfault.com/a/1190000016788484)
    - [this 指向详细解析（箭头函数）](https://www.cnblogs.com/dongcanliang/p/7054176.html)
---
2.2 强大的Typescript  
    Typescript是啥？一句话，是JS(ES6+)的超集。  
    它最大的特色是给JS赋予了类型，让JS如虎添翼变成了“强类型语言”。  
    但是还保留了JS的灵活性。Typescript最终会被转换为一般的JS。  
    TS的类型检查是在开发阶段的，主流的编译器都对TS有着良好的支持。  
    TS大大提高了项目的可维护性，如果你是一个老JSer你应该很清楚JS没有类型带来的种种痛楚。  
2.2.1 常见语法  
- :（冒号）
```typescript
let x = 1;
let y:number;  // 使用冒号给变量指定类型
y = 1; // 正确
y = ""; // 报错！
y = {}; // 报错！
y = undefined; // 报错！
y = []; // 报错！

let list: number[] = [1, 2, 3]; //初始值
list = [4,5]; // 正确
list = ""; // 报错！
list = ["1", 2 , 3]; // 报错！

let hero: any; // any时，TS不参与类型检查！
hero = 1; // 正确
hero = ""; // 正确
hero = {}; // 正确
hero = undefined; //正确
hero = [1]; //正确
```
- & | 
  与和或符号可以组合多种类型
```typescript
let x:number | string;  // 使用冒号给变量指定类型
x = 1; // 正确
x = "xxx"; // 正确
x = {}; // 报错！
x = undefined; // 报错！
x = []; // 报错！

let y: boolean | undefined;
y = false; // 正确
y = undefined; // 正确

let list: [] | undefined;
list = []; // 正确
list = undefined; // 正确

// 方法
// getAddStr需要2个number参数，返回参数之和的字符串
const getAddStr:string = (x:number, y:number) => `${x + y}`;
```
- type/interface
  这是TS最长用的语法，用来定义一些自定义类型/接口。  
  推荐使用type，比interface灵活。  
  一般使用大驼峰式命名！  
```typescript
// 联系方式对象定义
type Contact = {
  email: string;
  phone: nubmer;
  qq?: nubmer; // 问号代表可选项
}

type Person = {
  name: string;
  age: nubmer;
  contact: Contact; //复用Contact类型
}

// 实现一个Person
// 只要有一个类型不符合就会报错！
const me:Person = {
  name:"Zhang";
  age:24;
  contact:{
    phone:123456789;
    email:"zpm683@qq.com"
    // qq可以省略
  }
}
```
- as 类型推论
```typescript
const fn = (data:any) => {
  // 假设方法返回的data类型是any
  // 但是你知道这里一定是一个number
  // 并且要调用toString方法，就可以如下
  (data as number).toString(); 
  // 也可以
  const num = data as number;
  num.toString(); 
}
```
- <> 泛型
```typescript
  type ResData<T> = {
    state: number;
    data: T;
  }

  const resData:ResData<string> = {
    state: 200,
    data: "xxxx" // 这里只能指定string，其他都会报错！
  }
```
2.2.2 进阶指南  
    - [TS中文文档](https://www.tslang.cn/docs/handbook/basic-types.html)
    - [JavaScript、TypeScript、ES6三者之间关系](https://blog.csdn.net/weixin_45785873/article/details/103159003)
    - [5分钟了解TypeScript](https://www.css88.com/doc/typescript/doc/handbook/tutorials/TypeScript%20in%205%20minutes.html)
    - [可能是你需要的 React + TypeScript 50 条规范和经验](https://juejin.im/post/6844903849166110728#heading-41)
---

>2.3 组件库  
>>2.3.1 material-ui  
>>2.3.2 进阶指南  

>2.4 路由  
>>2.4.1 react-router
>>2.4.2 进阶指南  
---

25.1 ReactNative
Native App （原生应用）
由移动设备厂商自身提供的SDK或建议的开发方式来进行开发。
● 优点：
用户的交互体验非常好，性能最好
贴近底层，操作更加的流畅
便于调用硬件设备
不依赖于网络
× 缺点：
同一个项目，针对不同的手机操作系统都要进行独立的开发
测试非常麻烦, 每一次修改都需要重新打包
学习成本高
更新缓慢

Web App （H5应用）
使用HTML/CSS/JS的开发方式来进行开发。
● 优点：
调试方便
无需主动推送升级
开发成本低（对于前端程序员）
基于浏览器，跨平台
× 缺点：
重度依赖于网络
无法调用系统底层
与原生相比交互体验差

Hybrid App （混合应用）
使用web app的技术进行开发，再封装成类似原生的App。
● 优点：
开发上比原生简单
功能上比H5应用全面
× 缺点：
性能不如原生App稳定

25.2 


------------
### 第三章 最佳实践
### ● React项目(通用)

#### 0. 快速启动React工程
React工程的启动往往有两种:
- create-react-app 脚手架
- 自己手动搭建

-----------
[create-react-app](https://create-react-app.dev/ "create-react-app")是一款已经配置好的，开箱即用的脚手架，通过它来启动React项目是非常方便的。  
开发环境的搭建需要7步就可完成：  
Step1：安装vscode  
Step2：安装node.js，  
Step3：npm i –g nrm （换源工具）  
Step4：nrm use cnpm  
Step5：npm install -g create-react-app  
Step6：npx create-react-app [工程名]  
如果需要TS版再加上参数： --template typescript  
Step7：cd [工程名]  
之后便可以着手于src业务层级的构建了。  

-----------
如果熟悉前端的各种构建工具，手动搭建则是一种自由度更大的选择，不过过程就比较多了  
因为需求不同，步骤也不太相同，这里只做概括性描述：  
Step1：环境搭建（安装vscode, node.js, 换源工具等）  
Step2：通过npm init初始化工程  
Step3：通过npm install安装React核心库  
Step4：通过npm install安装Webpack核心库已经各种加载器  
Step5：通过npm install安装React生态库  
Step6：创建总体工程目录  
Step7：创建webpack配置文件并配置  
Step8：创建其他配置文件并配置  
Step9：创建React工程入口文件，并挂载根组件  
每步其实都有更多的细节，下面给了2个参考链接，网络上资料也比较多。  
有兴趣可自行查看。  

[参考1](https://juejin.im/post/5e7b16b0f265da57187c77a3 "参考1")  
[参考2](https://juejin.im/post/5cfb8c0051882541b24c3ed3 "参考2")  

-----------
#### 1. 目录层级
一个良好的目录层级会给项目带来更高的可维护性，目录层级的设计大有讲究。  
它并不是千篇一律的，不同规模的项目，目录层级应该是不同的。  
需要把握一个度，小题大做和大题小做都不可取。  

以create-react-fullstack-app为例，它的层级是按业务拆分的。  
这种层级更适合中/大规模的项目。小规模项目使用它显得过于复杂，  
而超大规模项目又有些不够，还需要向各模块独立化的方向再加调整。  

但是总的来说基于React组件化的思想可以分为：  
- 业务层  (按功能/类别/位置划分)
- 公共层 （能够在各种React项目中共享的内容【长期累积】）

公共层可以说是React组件化带来的直接好处了，可以抽象出自己的一套可复用的React组件/工具集  
以此节约React项目的开发成本，这是一种长远的考虑。  

```
├─.storybook　　//storybook配置
├─public　　//CRA默认
└─src　　//CRA默认源码目录
    ├─app　　//业务工程目录
    │  ├─common　　//公共目录
    │  │  ├─@types　　//公共接口定义
    │  │  ├─assets　　//公共资源文件
    │  │  │  ├─doc
    │  │  │  ├─img
    │  │  │  └─json
    │  │  ├─components　　//公共组件
    │  │  ├─config　　//公共配置
    │  │  ├─hooks　　//公共Hooks
    │  │  ├─i18n　　//国际化
    │  │  │  └─locales
    │  │  ├─middlewares　　//中间件
    │  │  └─utils　　//工具集
    │  ├─login　　//具体业务（Demo）
    │  │  ├─@types　　//具体业务接口定义
    │  │  ├─assets　　//该业务所需资源
    │  │  │  └─img
    │  │  ├─components　　//该业务组件
    │  │  ├─config　　//该业务配置项
    │  │  ├─redux　　//该业务redux（RTK）
    │  │  └─service　　//该业务服务层
    │  │      ├─api　　//api
    │  │      └─tools　　//纯数据处理工具
    ├─lib　　//全工程通用目录（长期积累）
    │  ├─@types　　//通用接口
    │  ├─components　　//通用组件
    │  │  ├─ErrPage
    │  │  ├─Infomation
    │  │  ├─ListItemWithIcon
    │  │  └─SettingList
    │  ├─config　　//通用设定
    │  ├─hooks　　//通用hooks
    │  ├─middlewares　　//通用中间件
    │  └─utils　　//通用工具集
    ├─stories　　//storybook工程目录
    └─__tests__　　//工程测试目录  （超大工程测试模块需迁移到各业务内）
        ├─app　　//app工程测试目录
        └─lib　　//lib工程测试目录
```
#### 2. 规约
不同的项目规约不尽相同，但是只要定下规约就一定要义无反顾的执行下去。  
正所谓“约定优于配置!”   
下面以create-react-fullstack-app(TS)为例：

##### 2.1 命名规约
- 包命名全部小写，多个词以中划线连接（xxx，xx-xx，xx-xx-xxx）
- 下划线开头的包是临时的（ _demo, _xxxx ）
- 工程入口为 index.tsx
- React组件后缀必须是 .tsx
- 非React组件后缀必不是 .tsx
- React组件/ES6类：大驼峰式命名 （Login.tsx, BrowserUtils.ts）
- 非类/组件：小驼峰式命名（rootReducer.ts, router.ts）
- 各业务根组件命名应该与包名一致（Login-->Login.tsx）
- interface & type大驼峰式命名（RequestData，ResponseData）
- 一般变量小驼峰式命名（x，xxxXxxx）
- 常量全大写，下划线连接（SEVER_CONFIG, XXXX_XXXX）

##### 2.2 类型定义规约
- 公共类型或公共接口需要在&#64;types文件夹内定义 (xxx.d.ts)
- xxx.d.ts 内需要定义为模块 （declare module [包名].[.d.ts文件名].[类别]{}）
- API对应接口文件api.d.ts，一般指定了RequestData与ResponseData的类型
- 参数接口文件params.d.ts，一般指定了多组片段类型每一块都用declare module包裹（也可以拆分为多个.d.ts文件）

```
/**
 * params.d.ts
 */
declare module "login.params.base" {
  export type UserId = string;
  export type Password = string;
  export type LoginInfo = {
    userId: UserId;
    password: Password;
  };
}
declare module "login.params.xxx" {
  export type xxx = string;
}
```
```
/**
 * api.d.ts
 */
declare module "login.api.loginApi" {
  import { Password, UserId } from "login.params.base";
  /** RequestData type */
  export type RequestData = {
    user: UserId;
    pass: Password;
  };
  /** ResponseData type */
  export type ResponseData = {
    token: string;
  };
}
```

##### 2.3 组件规约
- 尽量定义为函数式组件

```
// 方式一
/**
* 登录组件
*/
type LoginProps = {};
export default function Login(props:LoginProps) {}

// 方式二（推荐: React.FC接口会自动添加child属性，便于拓展, 同时还能支持props析构展开）
/**
* 登录组件
*/
type LoginProps = {};
export const Login:React.FC<LoginProps> = (props) => {}
//props析构展开
export const Login:React.FC<LoginProps> = ({child，xxx，...props }) => {}
```

- 使用useSelector Hook时尽可能只取需要的值，必要时要使用useMemo优化渲染
- 复杂的组件内,按需使用懒加载来优化性能
```
const Xxxxxx = React.lazy(() => import('../../../Xxxxxx'));
```

##### 2.4 其他规约
- common内的组件必须在storybook中展示以便其他人快速了解公共的组件  
- 在当前包中导入其他功能包中的对象时，必须从它最外层的index.ts(导出管理)中导入  
其他包内并不是所有带有export的对象都希望在外部被调用（这也是index.ts导出管理文件存在的意义）  

```
//当前在menu包中需要调用login包的Action
// 正确做法
import { loginActions } from "../../../login";
// 错误做法
import { loginActions } from "../../../login/src/redux/loginSlice";
```

- 由于使用了material-ui，尽可能使用JSS定义style而不是外部文件
- index.ts(导出管理)中根组件应该默认导出
- 组件中有复杂的条件渲染时，应该抽出为一个渲染方法: function renderXxxxx(){}
- 导入包时，使用相对路径而不是绝对路径
- 每一个需要使用路由的组件，都应该在common-->config-->AppPaths.ts中列举
- 写好注解，尤其是接口
- 尽可能使用ES6+的语法处理数据
- 由于使用了RTK，Redux包下只能出现 xxxxSlice.ts文件
- 不要自定义全局变量，而是通过Redux进行管理
- 定义Action（Redux）时，开头应该是一种动词（同步：setXxxxx，changeXxxxx，whenXxxxx，异步：doXxxxx）
- default导出被认为是有害的 最好一般导出而不要使用export default xxx  
- 在定义一个组件的时候经可能把同类型的方法集中在一起, 并且按如下顺序摆放:  
这样可以降低后期维护难度。大家以后写组件的时候尽可能按如下demo的顺序写。  

```javascript
export const Demo = ({props}) => {
  ////////// hooks start  ///////////
  const  [state, setState] = useState();
  const dispatch = useDispatch();
  ....
  ////////// hooks end  ///////////

  //////////// useEffect functions start /////////
  useEffect (()=>{},[])
  useEffect (()=>{},[state])
  useEffect (()=>{},[props])
  ...
  ////////////useEffect functions end /////////

  ////////// logic functions start ////////////////
  const handlClick = () =>{
  }
  const  xxFn = () => {}
  ....
  ////////// logic functions end ////////////////

  ////////////////// render functions start////////////////
  const renderTitle = () => {....}
  const renderAppBar = () => {....}
  const renderTable = () => {....}
  ...
  return (
  <>
    <h1>{renderTitle()}</h1>
    <div>{renderAppBar()}</div>
     <div>{renderTable()}</div>
  </> 
);
  ////////////////// render functions end ////////////////
}
```
------------

### 第四章 跳坑指南
(待添加)
