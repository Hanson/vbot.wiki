vbot 提供两个handler `setMessageHandler` 和 `setCustomHandler` 去处理消息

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