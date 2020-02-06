Route是festival-web核心功能之一，被@Route注解的类将作为MVC模式中的控制器。

该类应当以单例的方式注入festive容器，可以定义多个表示路由映射的方法。

## mapping

通过@RouteMapping注解可以将url请求映射到方法上，path将对应**注解在类上的@RouteMapping的value(如果存在) + 注解在方法下的@RouteMapping的value**

## rest    

支持Restful风格，通过@qGetMapping、@PostMapping、@PutMapping、@DeleteMapping可以指定特定的http请求方法

## context

mapping方法中支持传入RouteContext上下文，可通过上下文对象获取请求、相应等进行操作