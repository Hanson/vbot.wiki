vbot 提供四个handler `setMessageHandler` ， `setCustomHandler` ，`setExitHandler` ，`setExceptionHandler` 去处理消息

1、`setMessageHandler`是最常用的处理器，触发机制为接收到消息事件时触发

```
$robot->server->setMessageHandler(function ($message){

}
```

2、`setCustomHandler`是较为少用且特殊的处理器，使用场景例如定时触发等

_PS:`setCustomHandler`的回调函数不会有`$message`传入_

```
$robot->server->setCustomHandler(function (){

}
```

3、 `setExitHandler` 在微信退出登录，或者退出网页登录时触发

```
$robot->server->setExitHandler(function (){
    // some alert
}
```

4、 `setExceptionHandler` 在微信异常退出时触发

```
$robot->server->setExceptionHandler(function (){
    // some alert 
}
```