# Feign丢失请求头问题

## 问题描述

① `购物车结算`给`order-gulimall`发送请求，debug显示远程查询购物车的购物项时，丢失了用户信息。此前已经部署配置好了threadLocal，SpringSession，但购物车拦截器判断还是无法查询到”用户登录“的信息（购物车结算也是需要用户登录状态才可以进行）

![feign请求头丢失问题1](https://github.com/bingo39/gulimall/blob/master/%E7%AC%94%E8%AE%B0/image/order/Feign%E8%AF%B7%E6%B1%82%E5%A4%B4%E4%B8%A2%E5%A4%B1%E9%97%AE%E9%A2%981.png)

![feign请求头丢失问题2](https://github.com/bingo39/gulimall/blob/master/%E7%AC%94%E8%AE%B0/image/order/Feign%E8%AF%B7%E6%B1%82%E5%A4%B4%E4%B8%A2%E5%A4%B1%E9%97%AE%E9%A2%982.png)

② 如果另外开页面访问http://cart.gulimall.com/是有用户状态。说明是feign远程调用出现了问题。即丢了cookie数据

![feign请求头丢失问题3](https://github.com/bingo39/gulimall/blob/master/%E7%AC%94%E8%AE%B0/image/order/Feign%E8%AF%B7%E6%B1%82%E5%A4%B4%E4%B8%A2%E5%A4%B1%E9%97%AE%E9%A2%983.png)

## 查看fegin源码

> :question:说明：
>
> 查找原因的意义不大，就是feign接收不到；主要是为了确定`feign`中的`RequestInterceptor`切入点。这个与视频中老师的源码有出入点。（明明都是feign-core-10.2.3版本，搞不懂）

+ 远程调用cartFeignService.getCurrentUserCartItems()，跳转到ReflectiveFeign.invoke，也就是Feign处理请求的方法。真正执行，远程调用的便是`((MethodHandler))this.dispath.get(method).invoke(args)`接着into进入查看
+ `executeAndDecode(template)`便是执行请求的方法，template为feign创建的请求模板。此时该模板没有传入用户登录的状态，即heard为null

![feign请求头丢失问题7](https://github.com/bingo39/gulimall/blob/master/%E7%AC%94%E8%AE%B0/image/order/feign%E8%AF%B7%E6%B1%82%E5%A4%B4%E4%B8%A2%E5%A4%B1%E9%97%AE%E9%A2%987.png)

+ 同样，也是遍历所有的requestInterceptor bean，之后再执行apply()

![feign请求头丢失问题8](https://github.com/bingo39/gulimall/blob/master/%E7%AC%94%E8%AE%B0/image/order/feign%E8%AF%B7%E6%B1%82%E5%A4%B4%E4%B8%A2%E5%A4%B1%E9%97%AE%E9%A2%988.png)

+ **<font color=red>为什么Feign接收不到请求头呢？</font>**
  + feign给`购物车服务`发送请求是创建新的线程，异步调用。前面把用户信息保存在`threadlocal`中。这也就导致信息无法达到共享
  + 这也就是为什么”浏览器用新窗口依然显示用户登录状态，而feign无法获取到“的原因

## 解决方案

解决方法主要是设置新的拦截器，在`order车服务`发送请求--->Fegin客户端之间，切入用户信息即可。因为用户信息是在`threadlocal`中获取，所以不用担心”登录不同步“等冲突问题。

```mermaid
flowchart LR
浏览器 --"浏览器发送请求头自动带了cookie"--> order服务--feign远程调用-->round1((创建一个新request))-->加上feign远程调用的请求拦截器-->cart服务
```

+ 通过内部类构造的方式，全局配置一个RequestInterceptor拦截器。feign远程调用就一定会获取spring容器中的RequestInterceptor类。原本这个类是空的，所以可以设置方法调用`ThreadLocal`里面的用户信息放在该类

  > 虽然叫拦截器，但是以配置类的形式做的，主要目的还是让spring容器启动的时候创建

  ```java
  @Configuration
  public class GuliFeignConfig {
      //提前给feign添加一个请求拦截器
      @Bean("requestInterceptor")
      public RequestInterceptor requestInterceptor(){
          return new RequestInterceptor() {
              @Override
              public void apply(RequestTemplate requestTemplate) {
                  //获取到order服务刚发送过来的请求【主要是为了获取cookie】(之前请求)
                  ServletRequestAttributes requestAttributes = (ServletRequestAttributes)RequestContextHolder.getRequestAttributes();
                  //老请求
                  HttpServletRequest request = requestAttributes.getRequest();
                  // 同步请求头数据 cookie（新请求给老请求同步了cookie）
                  requestTemplate.header("Cookie",request.getHeader("Cookie"));
              }
          };
      }
  }
  ```

+ 补充：`RequestContextHolder.getRequestAttributes()`方法说明

  + 是springMVC提供获取当前线程下HttpServletRequest的方法

# Feign异步情况丢失上下文问题

## 问题描述

虽然上述给`requestInterceptor`做了拦截器添加请求头，但是，这样的情况只是针对请求域的同步调用。如果是异步的情况下，还是无法获取到ThreadLocal里存储的信息。

+ 给`OrderServiceImpl.confirmOrder`方法设定异步查询远程服务

  【即加入`CompletableFuture`异步线程处理，做异步处理】

  ```java
  //异步调用远程服务
          CompletableFuture<Void> addressFuture = CompletableFuture.runAsync(() -> {
              //1。远程调用收货地址列表
              List<MemberAddressVo> address = memberFeignService.getAddress(memberRespVo.getId());
              confirmVo.setAddress(address);
          }, executor);
          CompletableFuture<Void> cartFuture = CompletableFuture.runAsync(() -> {
              //2.远程查询购物车所有选中的购物项【cart服务从redis中获取的,userId从localThread中获取】
              List<OrderItemVo> items = cartFeignService.getCurrentUserCartItems();
              //feign在远程调用之前要构造请求，调用很多拦截器
              //RequestInterceptor interceptor:requestInterceptors
              confirmVo.setItems(items);
          }, executor);
  ```

  > 备注：CompletableFuture需要提前配置好线程池。详细查看MyThreadConfig.java、ThreadPoolConfigProperties.java、application.properties

## 解决方案

在各个线程中加入ThreadLocal内的数据即可

```java
@Override
public OrderConfirmVo confirmOrder() throws ExecutionException, InterruptedException {

    OrderConfirmVo confirmVo = new OrderConfirmVo();
    //会员id可以通过拦截器获取
    MemberRespVo memberRespVo = LoginUserInterceptor.loginUser.get();
    
    RequestAttributes requestAttributes = RequestContextHolder.getRequestAttributes();

    //异步调用远程服务
    CompletableFuture<Void> addressFuture = CompletableFuture.runAsync(() -> {
        //防止异步情况，获取不到ThreadLocal里的内容
        RequestContextHolder.setRequestAttributes(requestAttributes);
        //1。远程调用收货地址列表
        List<MemberAddressVo> address = memberFeignService.getAddress(memberRespVo.getId());
        confirmVo.setAddress(address);
    }, executor);
    CompletableFuture<Void> cartFuture = CompletableFuture.runAsync(() -> {

        RequestContextHolder.setRequestAttributes(requestAttributes);
        //2.远程查询购物车所有选中的购物项【cart服务从redis中获取的,userId从localThread中获取】
        List<OrderItemVo> items = cartFeignService.getCurrentUserCartItems();
        //feign在远程调用之前要构造请求，调用很多拦截器
        //RequestInterceptor interceptor:requestInterceptors
        confirmVo.setItems(items);
    }, executor);
    //3.查询用户积分
    Integer integration = memberRespVo.getIntegration();
    //4.其他数据后续再补充
    //5.TODO防重令牌

    CompletableFuture.allOf(addressFuture,cartFuture).get();
    confirmVo.setIntegration(integration);
    return confirmVo;
}
```
