`Account`是另外一个比较特殊的类，只是提供了一个方法，使程序在某些场景能够更加方便的获取信息

**可通过`account()`获取单例实例**

## 方法

- getAccount($username) 根据传入的username，会先从 `group` 中搜索，再从 `contact` 中搜索，最后才搜索 `member`
