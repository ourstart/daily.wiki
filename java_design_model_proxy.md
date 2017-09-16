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

## 动态bean(CGLIB)

```java
public class CglibBean {
    public Object object = null;
    public BeanMap beanMap = null;
    public CglibBean() {
        super();
    }

    public CglibBean(Map<String, Class> propertyMap) {
        this.object = generateBean(propertyMap);
        this.beanMap = BeanMap.create(this.object);
    }

    public void setValue(String property, Object value) {
        beanMap.put(property, value);
    }

    public Object getValue(String property) {
        return beanMap.get(property);
    }

    public Object getObject() {
        return this.object;
    }

    private Object generateBean(Map<String, Class> propertyMap) {
        BeanGenerator generator = new BeanGenerator();
        Set keySet = propertyMap.keySet();
        for (Iterator i = keySet.iterator(); i.hasNext();) {
            String key = (String) i.next();
            generator.addProperty(key, (Class) propertyMap.get(key));
        }
        return generator.create();
    }

    public static void main(String[] args) throws ClassNotFoundException  {
        HashMap<String, Class> propertyMap = new HashMap<String, Class>();
        propertyMap.put("id", Class.forName("java.lang.Integer"));
        propertyMap.put("name", Class.forName("java.lang.String"));
        propertyMap.put("address", Class.forName("java.lang.String"));
        CglibBean bean = new CglibBean(propertyMap);
        bean.setValue("id", 123);
        bean.setValue("name", "454");
        bean.setValue("address", "789");
        System.out.println(" >> id = " + bean.getValue("id"));
        System.out.println(" >> name = " + bean.getValue("name"));
        System.out.println(" >> address = " + bean.getValue("address"));
        Object object = bean.getObject();
        Class clazz = object.getClass();
        Method[] methods = clazz.getDeclaredMethods();
        for (Method curMethod : methods) {
            System.out.println(curMethod.getName());
        }
    }

}
```

## CGLIB实现延迟加载

```java
class TestBean {
    private String userName;

    /**
     * @return the userName
     */
    public String getUserName() {
        return userName;
    }

    /**
     * @param userName the userName to set
     */
    public void setUserName(String userName) {
        this.userName = userName;
    }
}

class LazyProxy implements LazyLoader {

    //拦截Bean的加载，本方法会延迟处理
    @Override
    public Object loadObject() throws Exception {
        System.out.println("begin lazy loading!!");
        TestBean bean = new TestBean(); //创建实体Bean
        bean.setUserName("test");  //给一个属性赋值
        return bean;  //返回Bean
    }
}


public class LazyLoaderDemo {
    public static void main(String[] args) {
        //创建Bean类型的延迟加载代理实例
        TestBean bean = (TestBean) Enhancer.create(TestBean.class, new LazyProxy());
        System.out.println("------");
        System.out.println(bean.getUserName());
    }

//output
//------
//begin lazy loading!!
//test
```


# java 动态代理实现

```java
public class JavaDynamicDemo {
    public static void main(String[] args) {
        HelloWorld helloWorld = new HelloWorldImpl();
        InvocationHandler handler = new HelloWorldHandler(helloWorld);

        HelloWorld proxy = (HelloWorld) Proxy.newProxyInstance(
                helloWorld.getClass().getClassLoader(),
                helloWorld.getClass().getInterfaces(),
                handler);

        proxy.sayHelloWorld();
    }
}

interface HelloWorld {
    public void sayHelloWorld();
}

class HelloWorldImpl implements HelloWorld {

    public void sayHelloWorld() {
        System.out.println("HelloWorld!");
    }
}

class HelloWorldHandler implements InvocationHandler {
    private Object obj;

    public HelloWorldHandler(Object obj) {
        super();
        this.obj = obj;
    }

    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        Object result = null;
        doBefore();
        result = method.invoke(obj, args);
        doAfter();
        return result;
    }

    private void doBefore() {
        System.out.println("before method invoke");
    }

    private void doAfter() {
        System.out.println("after method invoke");
    }
}

//output
//before method invoke
//HelloWorld!
//after method invoke
```