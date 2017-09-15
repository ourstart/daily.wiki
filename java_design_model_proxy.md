# 基本步骤

```java
        Enhancer enhancer = new Enhancer();//proxy instance
        enhancer.setSuperclass(AutorizationServiceImpl.class); //需要代理的类，亦即需要继承的父lei
        enhancer.setUseCache(false);
        enhancer.setCallback(new AuthorizationInterceptor());//设置callback，AuthorizationInterceptor实现MethodInterceptor接口
        AuthorizationService authorizationService = (AuthorizationService)enhancer.create();//创建代理类
        authorizationService.authorize();//调用类方法
```

## 通用代理类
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

## 调用方法 

```java
        CommonProxy commonProxy = new CommonProxy();
        AuthorizationService authorizationService = (AuthorizationService)commonProxy.createProxy(new AutorizationServiceImpl());
        authorizationService.authorize();
```

