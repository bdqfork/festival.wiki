这个章节主要讲的是：

* 使用AnnotationApplicationContext对象从扫描的包下向容器中添加bean，并从容器中取出bean。
* 如何如何使用@Named注解标注bean
* 如何配置Scope
* 如何配置bean的初始化方法和预销毁方法

要想将使用IoC容器，有如下几个步骤

1. 使用@Named注解将要添加的bean标注出来，以便容器在扫描时能够识别。
2. 设置bean的Scope属性，编写bean类或工厂方法。
3. 将被依赖的bean也添加到容器中（有关依赖注入请查看Inject部分）。
4. 获取AnnotationApplicationContext实例，将要扫描的包传入。这时，容器会自动扫描包下的bean并将其添加到容器中。
5. 获取bean，在注入依赖过程完成后，自动执行自定义的初始化方法。
6. 手动调用AnnotationApplicationContext的close方法时，会先执行bean自定义的销毁方法，再销毁容器中的单例bean。

首先我们来看第一步。

## @Named

**@Named**注解可以将所有**被标注的类**存储到IoC容器中，容器还会将**被@Named标注的工厂方法的产品实例类型**存储到IoC容器。

* 属性
  * value：用于设置beanName。

**需要注意的是，如果您没有设置value属性，beanName将会被设置为首字母小写的类名/工厂方法名。**

下面是一个例子

```java
//这个类的beanName为“exampleBean”
@Named
public class ExampleBean(){}

//这个工厂方法产品实例的beanName为“exampleBean”
@Named("exampleBean")
public Object exampleFactoryMethod(Object bean){
    return bean;
}
```

那么Scope属性如何设置呢？

## Scope

bean的Scope属性主要由**@Singleton**注解配置。Scope是bean的基本属性，容器通过判断Scope属性判断bean是否为单例。单例bean在获取时，容器都会给您提供同一个实例。多例bean，在每次获取时，容器都会生产一个新的实例。

bean的**默认scope为多例**。使用@Singleton注解标注在您的**类和工厂方法上**，可以将您的bean设置为单例。

需要注意的是，**@Singleton**注解需要和**@Named**注解一同使用，否则您的类或工厂方法将**不会被检测**。

下面是一个例子

```java
//这个类生成的bean是单例的
@Singleton
@Named
public class ExampleBean(){}

//这个工厂方法的产品实例bean是多例的。
@Named
public Object exampleFactoryMethod(Object bean){
    return bean;
}
```

## AnnotationApplicationContext

第一步和第二步已经完成了？很好。下面我们想要获取bean，我们应该先获取一个**AnnotationApplicationContext**对象，**AnnotationApplicationContext**的构造方法的参数是您存放bean的包名，您可以**传入多个路径**，在**AnnotationApplicationContex**t实例创建的时候，容器会扫描所有包下面的bean，并将其存入IoC容器中。通过调用AnnotationApplicationContext的getBean()方法，就能够获取到bean了。

下面是一个例子

```java
AnnotationApplicationContext context = new AnnotationApplicationContext("cn.example.bean");
ExampleBean bean = context.getBean("exampleBean");
```

恭喜你！成功获取到了bean！

接下来让我们来看看如何处理初始化和销毁方法。

## initializing

一个bean在初始化时会做许多工作，您可以使您的类实现InitializingBean接口，来控制bean的初始化过程。通过重写InitializingBean接口中的afterPropertiesSet()方法，在注入依赖过程完成后，我们会自动帮您处理剩下的工作。

下面是一个例子

```java
@Singleton
@Named
public class ExampleInitializingBean implements InitializingBean(){
    @Override
    public void afterPropertiesSet(){
        System.out.println("这个方法将在依赖注入完成后执行");
    }
}
```

## dispose

在调用AnnotationApplicationContext的close方法时，会先执行bean中自定义的预销毁方法。您可以通过重写DisposableBean接口中的destroy()方法，来将控制销毁单例bean前要执行的工作。

下面是一个例子

```java
@Singleton
@Named
public class ExampleDisposableBean implements DisposableBean(){
    @Override
    public void destroy(){
        System.out.println("这个方法将在销毁bean之前执行")；
    }
}
```

