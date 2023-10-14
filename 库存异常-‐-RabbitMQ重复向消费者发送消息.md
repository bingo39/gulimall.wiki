# 场景描述
ware服务解库存操作
+ 前置信息：

 订单服务-下单业务采用`延迟队列管理事务`的方案，通过rabbitmq发送延迟消息来补偿下单操作过程中发生数据回滚【即order服务远程调用了ware服务的锁库存操作后，order服务发生了数据回滚，就通过延迟队列发送补偿消息的形式来让`wms_ware_sku`表中的`stock_locked`字段回调到未下单时的数据】
+ 过程：

 rabbitmq需要
+ 异常信息：

 因为ware服务解库存操作也需要远程调用order服务来确定订单状态【即状态4：取消订单或订单不存在，就可以解库存操作】。而在远程数据调用过程中，rabbitmq会大量重复向ware服务中的监听器发送消息。

# 原因&解决
+ 原因：
order服务设定了拦截器LoginUserInterceptor.java。默认情况下，所有请求都需要通过登录状态访问。从而拒绝了ware服务的远程调用
  + feign方法远程调用服务，是另外起一个线程发送的请求，而session会话是通过threadlocal保存。所以导致调用`orderFeignService.getOrderStatus(orderSn)`方法被拒绝，重定向到`http://auth.gulimall.com/login.html`【服务内无法解析HttpServletResponse响应】。延迟消息队列此时就会重新给消费端发送消息。
+ 解决方案：

在order服务的拦截器上放行服务间的请求即可。
```java
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {

        //对服务内部的调用进行放行【例如order、ware & rabbitmq 之间的解库存操作】
            //相关请求：/order/order/status/xxxxxx
        String requestURI = request.getRequestURI();
        boolean match = new AntPathMatcher().match("/order/order/status/**",requestURI);
        if(match){
            return true;
        }
```