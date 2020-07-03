# 《React全栈指北》

## 作者
*[张埔铭（下午茶溢栈）](http://me.zpm.wiki)*
励志成为一名兴趣使然的Hacker

曾作为Geethon团队的一员参加过各种创新创业大赛，获奖并持有软件著作权。  
目前供职于Fujitsu-ChinaGDC（FXS），从事前端开发工作。  
他对React技术体系有较为深入的研究和见解。  
工作之余他热衷于开源项目和时兴技术的研究，  
同时他还是一名ACG文化和日语爱好者（目前N3）。  
他的信条是《黑客与画家》中的一句话：Live in the future, then build what is missing.  
最后附上他的个人站点，欢迎来访  
[http://zpm.wiki](http://zpm.wiki)  

-----------
## 题谢
#### 此书完全是兴趣使然之作
#### 献给乐于学习React生态圈的人

-----------
## 前言
随着智能移动终端的普及和分布式互联网技术的发展，人们越来越多的通过浏览器进行学习，工作，娱乐。  
而这种正向的反馈反过来又促进了互联网软硬件的发展，这使得Web开发领域每天都充斥这变化和挑战。  

我个人认为Web技术可按年代划分为大致的几个阶段
- 1980 年代 Xxxxx
- 1990 年代 Xxxxx
- 2000 年代 三大件(Html，Css，Js)时代
- 2010 年代 JQuery时代
- 2020 年代 React/Vue/Angula时代
- 2020 年代 ???

随着需求的日渐复杂,前端模块化和工程化显得越发重要
在前端模块化组件化的今天，

-----------
## 致谢
- 感谢自己的兴趣使然，否则此书将荡然无存。
- 感谢家人的无私支持，否则此书可能只是停留在作者的脑海中。
- 感谢小徐的精神支持，否则此书的问世可能遥遥无期。
- 感谢公司的支持与激励，否则此书可能会消失在历史的长河中。

-----------
## 目录
第零章. 前端发展趋势
第一章. React设计哲学
1. 万物皆组件
2. 数据驱动 （state，props）
3. Class与Hook（闭包）
4. 
5. 组合模式

第二章. React生态圈 (顺序待调)
1. 状态管理 （redux，mobx）
2. 路由 （react-router）
3. css in JS
4. 强类型语言 （typescript）
5. 自动化测试 （ezm，junit）
6. 自动化构建（gulp，bow）
7. 富文本编辑器 （darft slate）
8. 组件库 （Ant，Mui）
9. ECMAScript
10. 跨平台（RN，Electron）
11. 
12.  
13.  
14.  
15.  

第三章. 最佳实践
1. 组件层级
2. 顶层的index.js/ts
3. 传递参数优于硬编码
4. 
5. 
6. 
7. 

第三章. 跳坑指南
1. 配置代理
2. vscode配置
3.  
4.  
5.  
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
