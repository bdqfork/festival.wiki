## named

**@Named**注解可以将所有**被标注的类**存储到IoC容器中，Festival还会将**被@Named标注的工厂方法的产品实例类型**存储到IoC容器。

* 属性
  * value：IoC容器会将value的值作为beanName保存。如果value的值为空，那么beanName的值会被设置为首字母小写的被标注类名或工厂方法名。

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



## scope

Festival的bean作用域主要由**@Singleton**注解配置。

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



## initializing

一个bean在初始化时会做许多工作，您可以使您的类实现InitializingBean接口，来控制bean的初始化过程。通过重写InitializingBean接口中的afterPropertiesSet()方法，在注入依赖过程完成后，我们会帮您完成剩下的一切。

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

也许您的bean在使用过就不再需要了，但是这个bean在销毁前，还有一些事情需要做。您可以通过重写DisposableBean接口中的destroy()方法，来将销毁bean前的工作交给我们来做。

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

