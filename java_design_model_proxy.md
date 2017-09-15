# 基本步骤

```java
        Enhancer enhancer = new Enhancer();//proxy instance
        enhancer.setSuperclass(AutorizationServiceImpl.class); //需要代理的类，亦即需要继承的父lei
        enhancer.setUseCache(false);
        enhancer.setCallback(new AuthorizationInterceptor());//设置callback，AuthorizationInterceptor实现MethodInterceptor接口
        AuthorizationService authorizationService = (AuthorizationService)enhancer.create();//创建代理类
        authorizationService.authorize();//调用类方法
```

### 通用代理类
```java
public class CommonProxy implements MethodInterceptor{

    //proxy original object
    private Object obj;

    public Object createProxy(Object target) {
        this.obj = target;
        Enhancer enhancer = new Enhancer();
        enhancer.setSuperclass(this.obj.getClass());
        enhancer.setCallback(this);
        enhancer.setClassLoader(target.getClass().getClassLoader());
        return enhancer.create();
    }

    @Override
    public Object intercept(Object o, Method method, Object[] objects, MethodProxy methodProxy) throws Throwable {
        Object result = null;
        System.out.println("doBefore");
        result = methodProxy.invokeSuper(o, objects);
        System.out.println("doAfter");
        return result;
    }

}
```

### 调用方法 

```java
        CommonProxy commonProxy = new CommonProxy();
        AuthorizationService authorizationService = (AuthorizationService)commonProxy.createProxy(new AutorizationServiceImpl());
        authorizationService.authorize();
```


## CallbackFilter针对特定方法不需要做代理的动作(比如日志记录，权限验证)

```java
public class CommonCallbackFilter implements CallbackFilter {
    private static final int AUTHORIZE = 0;
    //callback index for load method
    private static final int NAUTHORIZE = 1;

    @Override
    public int accept(Method method) {
        String name = method.getName();
        if ("nauthorize".equals(name)) {
            return NAUTHORIZE;//nauthorize方法使用0 CallBack
        }
        return AUTHORIZE;//authorize方法使用1 CallBack
    }
}
```

```java
public class CommonProxy implements MethodInterceptor{

    //proxy original object
    private Object obj;

    public Object createProxy(Object target) {
        this.obj = target;
        Enhancer enhancer = new Enhancer();
        enhancer.setSuperclass(this.obj.getClass());
        enhancer.setCallbackFilter(new CommonCallbackFilter());//设置callback Filter
        Callback authorizeCallback = this;
        Callback nauthorizeCallback = NoOp.INSTANCE;
        Callback[] callbacks = new Callback[]{authorizeCallback, nauthorizeCallback};//顺序要与指定的回调索引一致
        enhancer.setCallbacks(callbacks);//设置callback数组
        enhancer.setClassLoader(target.getClass().getClassLoader());//default 可以去掉
        return enhancer.create();
    }

    @Override
    public Object intercept(Object o, Method method, Object[] objects, MethodProxy methodProxy) throws Throwable {
        Object result = null;
        System.out.println("doBefore");
        result = methodProxy.invokeSuper(o, objects);
        System.out.println("doAfter");
        return result;
    }

}
```

```java
        //调用方式
        CommonProxy commonProxy = new CommonProxy();
        AuthorizationService authorizationService = (AuthorizationService)commonProxy.createProxy(new AutorizationServiceImpl());
        authorizationService.authorize();
        System.out.println("---");
        authorizationService.nauthorize();
```

## Mixin方式能够针对多个类进行代理

```java
/*Mixin*/
interface MyInterfaceA {

    public void methodA();
}

interface MyInterfaceB {

    public void methodB();
}

class MyInterfaceAImpl implements MyInterfaceA {

    @Override
    public void methodA() {
        System.out.println("MyInterfaceAImpl.methodA().....");
    }
}

class MyInterfaceBImpl implements MyInterfaceB {

    @Override
    public void methodB() {
        System.out.println("MyInterfaceBImpl.methodB()XXXX");
    }
}
```

```java
        //调用方式
        Class[] interfaces = new Class[]{MyInterfaceA.class, MyInterfaceB.class};
        Object[] delegates = new Object[]{new MyInterfaceAImpl(), new MyInterfaceBImpl()};
        Object obj = Mixin.create(interfaces, delegates);
        ((MyInterfaceA)obj).methodA();
        ((MyInterfaceB)obj).methodB();
```

