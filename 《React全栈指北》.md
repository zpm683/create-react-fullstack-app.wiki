## 作者
*[下午茶溢栈](http://me.zpm.wiki)*  
励志成为一名兴趣使然的Hacker

曾作为Geethon团队的一员参加过各种创新创业大赛，获奖并持有软件著作权。  
目前供职于Fujitsu-ChinaGDC（FXS），从事前端开发工作。  
他对React技术体系有较为深入的研究和见解。  
工作之余他热衷于开源项目和时兴技术的研究，  
同时他还是一名ACG文化和日语爱好者（目前N3）。  

最后附上他的个人站点，欢迎来访  
[http://zpm.wiki](http://zpm.wiki)  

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
1. 组件化
2. 工程化
3. 跨平台
4. 跟上节奏

第一章. React设计哲学  
1. 设计模式之组合模式
2. 万物皆组件（原子化设计模式）
3. 数据驱动UI （state，props）
4. Class与Hook（闭包）
5. JSX && CssInJS
6. SPA
7. 视图分割的艺术
8. 进阶指南

第二章. React生态圈 (顺序待调)
1. JS标准（ECMAScript6+）
2. 强类型语言 （typescript）
3. 组件库 （Ant，Mui）
4. 路由 （react-router）
5. 状态管理 （Redux，Mobx）
5.1 Redux  
    5.1.1 Redux核心概念  
    5.1.2 [RTK](https://redux-toolkit.js.org/)
5.2 Mobx
6. Redux中间件（redux-thunk, redux-saga,redux-persist<>）
7. 服务器通信（axios,react-query,Apollo）
8. 编译器：babel
9. 打包器：webpack
10. 代码风格检查: eslint
10. 本地持久化
10.1 轻量持久化：Cookie 与SessionStorage 、LocalStorage  
10.2 重量持久化：indexDB（封装库dexie）
10.3 封装库：localForage
12. 国际化：react-i18next
13. 图表库：echarts
14. 组件展示：storybook
15. 自动化测试 （enzyme ，junit）
16. 自动化构建（gulp，bow）
17. 富文本编辑器 （darft，slate）  
18. 表格/数据网格（React-Table）  
19. 无限滚动（react-virtualized）  
20. 拖放（reat-dnd）  
21. 动画库（react-motion）  
22. 时间处理（moment.js）
23. 静态网站生成 （Gatsby.js）  
24. 服务器渲染 （Next.js）  
25. 跨平台开发（RN，Electron）  
25.1 ReactNative  
25.2 Electron  
26. 脚手架（creact-react-app）  
99. 神级仓库推荐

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

1. 组件化
*    前提：  
   组件化的思想其实不是近期才出来的，也不是只有计算机行业在用，在其他行业这可能更多的称为“模块化/模组化”。  
*    为何而生：
> 在组件化之前我们往往是吧Html、Css、JS分开存放的，并且我们其实有点过程化开发的意味操作DOM，发起ajax请求，刷新数据，局部更新页面。这样的动作反反复复，甚至在同一个项目里同样的流程也许还要重复
*    概念：

*    目的：
   把前端UI开发进行解耦合，提高可复用性和可维护性。


2. 工程化
    以前我们习惯把前端工程放入后台工程中，给人一种“附属品”的假象。当今前端开发日渐复杂，把前端工程独立出来进行管理显得尤为重要，  
并且在模块化/组件化开发的今天我们还要更加注重工程的目录层级的设计。好的层级为以后开发还有维护工作都可以带来便利。

3. 跨平台
   作为软件开发者我们都希望，一套代码处处运行。再不济，也希望可以一次学习，到处编写。
   我们希望自己的代码能够在各种平台上运行。基于以上诉求现在跨平台技术越来越多，就以React技术栈为例，ReactNative/Electron等技术，
   为React代码在App以及桌面端运行带来了可能。
* 其背后的原理其实就两种
    * 利用chrom内核运行html/css/js。
    * 动态的编译为其他平台可运行的二进制文件。

4. 跟上节奏  
   时代在进步，技术在快速迭代，如何跟上节奏去学习，无非以下几点：
   * 要有自己的想法，不要为了编程而编程，有想法就有动力  
   * 有了想法后要注重设计，要因技施策  
   * 有了好的设计就多上手尝试，先从简单的开始  
   * 从官方文档到开源社区逐步深入学习  
   * 遇到新东西先了解它为何而生，之后再深入学习其背后的哲学思想  
   * 持续关注趋势，拥抱变化  
------------
### 第一章 React设计哲学（结合代码逐步展开）
0. 设计模式之组合模式  
   组合模式可以说是React组件嵌套的理论依据！  
   此处先不做展开，具体可参考下方链接：  
   [组合模式](https://refactoringguru.cn/design-patterns/composite)

1. 万物皆组件  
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

2. 数据驱动UI （state，props，context）
   可以说这是React最为独特的地方了，在React的世界中，数据是能够驱动UI的存在。
   也就是说：数据的变化会带来UI上的变化。结合React的特点（虚拟DOM），这些数据被划分为3大类：
  * state：内部状态 （一种状态机）
  * props：外部属性（逐级传递）
  * context：外部属性（跳跃传递）

首先我们先看看第一种state：
```
import React, { useState } from "react";

const StateDemo = () => {
  const [counter, setCounter] = useState(0);
  const onClick = () => {
    setCounter(counter + 1);
  };
  return (
    <>
      <h1>{counter}</h1>
      <button onClick={onClick}>+1</button>
    </>
  );
};
```

3. Class与Hook（闭包）
 （待迁移）
4. JSX && CssInJS
 （待迁移）
5. SPA
    单页面应用SPA（single page application）
 （待迁移）
6. 视图分割的艺术
    （待迁移）
------------
### 第二章 React生态圈
（待添加）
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
