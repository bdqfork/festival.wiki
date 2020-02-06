Route是festival-web核心功能之一，在编写Web服务的时候，首先需要的就是声明一个Route路由。路由本身是一个由@Route注解标注的一个类，一个类一旦被@Route注解标注，那么便可以将Web请求映射到其拥有的方法上。

## mapping

在控制器中可以编写带有@RouteMapping(包括其子注解@GetMapping、@PostMapping、@PutMapping、@DeleteMapping)的方法控制http请求各具体路径的相应内容。@RouteMapping(包括@GetMapping、@PostMapping、@PutMapping、@DeleteMapping)的value映射url路径，当添加@RouteMapping到控制器类上时，其value可以作为此类下所有请求方法http请求路径的父路径。
```java
@Singleton
@Route
@RouteMapping("/parent")
public class HelloController {

    @GetMapping("/hello")
    public String hello() {
        return "hello festival";
    }
}
```

## rest    

支持Restful风格,@RouteMapping注解可设置其methed值指定对应的http请求方法，默认为OPTIONS,通过@GetMapping、@PostMapping、@PutMapping、@DeleteMapping也可以指定特定的http请求方法
```java
@Singleton
@Route
public class UserController {

    @GetMapping("/user")
    public User getUser(@Param("id") int id) {
        ...
    }
    
    @PostMapping("/user")
    public User addUser(@Param("id") int id, @Param("name") String name) {
        ...
    }
    
    @PutMapping("/user")
    public boolean getUser(@Param("id") int id, @Param("name") String name) {
        ...
    }
    
    @DeleteMapping("/user")
    public int getUser(@Param("id") int id) {
        ...
    }
    
}
```

## context

当mapping方法的参数类型为RoutingContext时，支持将http请求的上下文注入给它：
```java
@GetMapping("/testContext")
public Void test(RoutingContext routingContext) {
    ...
}
```
可以通过RoutingContext对http请求和相应做多种操作：
- 获取请求参数
    ```java
    MultiMap queryParams = routingContext.queryParams();
    ```
- 获取HTTP请求对象及其数据
    ```java
    HttpServerRequest request = routingContext.request();
    MultiMap formAttributes = request.formAttributes();
    MultiMap headers = request.headers();
    String path = request.path();
    HttpConnection connection = request.connection();
- 文件上传
    ```java
    for (FileUpload fileUpload : routingContext.fileUploads()) {
        ...
    }
- 获取并设置HTTP响应对象
    ```java
    routingContext.response()
        .putHeader("content-type", "text/plain")
        .end("Hello World from Vert.x-Web!");
    ```
更多routingContext用法请参考[RoutingContext文档](https://vertx.io/docs/apidocs/io/vertx/reactivex/ext/web/RoutingContext.html)、[HttpServerRequest文档](https://vertx.io/docs/apidocs/io/vertx/reactivex/core/http/HttpServerRequest.html)[HttpServerResponse文档](https://vertx.io/docs/apidocs/io/vertx/reactivex/core/http/HttpServerResponse.html)