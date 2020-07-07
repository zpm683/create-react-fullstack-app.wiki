# 《React全栈指北》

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
4. 如何跟上节奏

第一章. React设计哲学
0. 设计模式之组合模式
1. 万物皆组件（原子化设计模式）
2. 数据驱动UI （state，props）
3. Class与Hook（闭包）
4. JSX && CssInJS
5. SPA
6. 视图分割的艺术


第二章. React生态圈 (顺序待调)
1. JS标准（ECMAScript6+）
2. 强类型语言 （typescript）
3. 组件库 （Ant，Mui）
4. 路由 （react-router）
5. 状态管理 （Redux，Mobx）
6. Redux中间件：redux-saga
7. 服务器通信（axios，Apollo）
8. 编译器：babel
9. 打包器：webpack
10. 代码风格检查: eslint
10. 本地轻量持久化：Cookie 与SessionStorage 、LocalStorage
11. 本地重量持久化：indexDB（封装库dexie）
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
26. 脚手架（creact-react-app，）  
99. 神级仓库推荐

第三章. 最佳实践  
● React项目(通用)  
> 0. 快速启动React工程
> 1. 组件层级
> 2. 顶层的index.js/ts的意义
> 3. 传递参数优于硬编码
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

第三章. 跳坑指南
● 通用  
1. 配置代理
2. vscode配置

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

### 第一章 React设计哲学
(待添加)

------------

### 第三章 最佳实践
#### 组件层级

##### 最外层：
|-packages
|-node_modules
|-dist/build
|-pubilc
|-doc
|-webpack
|-package.json

##### packages内部：
common （公共模块）
|-src
|-- components （公共组件）
|-- config （公共配置文件）
|-- locales（国际化）
|-test

某模块名
|-src
|-- assets (资源文件)
|----img
|-- components （组件）
|----子模块1
|----子模块2
|----index.jsx/tsx (顶层组件)
|-- config （配置文件）
|----xxx.json
|-- interfaces (TS 公共接口)(可选)
|-- redux (数据管理)(可选)
|-- services (独立的处理逻辑：API/数据处理)
|-- index.js/ts (导出管理)
|-test

####顶层的index.js/ts
每个功能包顶层文件夹创建 index.js/ts 用来的导入该包下所有更深层次的导出内容，并导出。
组件用default导出，配置用对象导出
```javascript
    import Welcome from "./components";
    import { tutorialSteps, END_UPDATE_DATE, FRIEND_LIST } from "./config";

    export default Welcome;
    export {tutorialSteps, END_UPDATE_DATE, FRIEND_LIST}
```
好处：统一在一个位置管理导出内容。并约定好，在其他包导入该包任何内容时，都应该从顶层的index.js/ts导入。

####传递参数优于硬编码
  1. 当一个组件需要一个外部的数据（动态/静态）作为渲染条件时，可以把它配置为组件需要的props，这样可以进行数据和UI的解耦。
  2.  xx

------------

### 第三章 跳坑指南
(待添加)
