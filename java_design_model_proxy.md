# 基本步骤

```java
        Enhancer enhancer = new Enhancer();//proxy instance
        enhancer.setSuperclass(AutorizationServiceImpl.class); //需要代理的类，亦即需要继承的父lei
        enhancer.setUseCache(false);
        enhancer.setCallback(new AuthorizationInterceptor());//设置callback，AuthorizationInterceptor实现MethodInterceptor接口
        AuthorizationService authorizationService = (AuthorizationService)enhancer.create();//创建代理类
        authorizationService.authorize();//调用类方法
```