# Festvial

Festvial是一个基于Vertx、Rxjava等开源库，拥有IOC、AOP功能的响应式Web框架。

# Feature：

* 基于JSR330规范实现了IOC容器，同时支持JSR250的注解。
* 通过注解标记组件类，被标记的类会被扫描并添加到容器中，解析组件类的依赖关系，进行依赖注入。
* 根据组件注解的描述信息，返回单例对象，或者返回新的对象。
* 支持使用AspectJ的注解使用AOP功能，进行AOP拦截处理。
* 支持配置文件属性注入，将配置文件之间映射到对象的属性中。
* 基于Vertx封装了Web框架，可以使用类似于SpringMVC的注解来完成url的映射以及参数的获取。
* 支持通过注解将Service封装成Verticle，使得每一个Service可以由一个EventLoop来处理，同时通过代理机制解决Service之间通信。
* 对Vertx的Auth部分做了封装，只需要引入相应的依赖，就可以支持Shiro、JWT等权限管理框架，且支持使用注解来管理权限。
* 支持使用Filter来对拦截Http请求。

# Design

## 1. IOC模块设计

![ioc-design](https://github.com/bdqfork/festival/blob/master/images/design.png)

## 2. AOP模块设计

![aop-design](https://github.com/bdqfork/festival/blob/master/images/aop-design.png)

## 3.Web模块设计

![web-design](https://github.com/bdqfork/festival/blob/master/images/mvc-design.png)