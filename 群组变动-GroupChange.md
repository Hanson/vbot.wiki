
重命名群名称后 `$message->from['NickName']` 还是久的名称，rename是新的名称，当此群再次发送消息时，`$message->from['NickName']` 为最新昵称

## 属性

| 属性              | 类型   | 含义                  |
| ---------------   | ------| --------------------  |
| [msg](#msg)       | array | 消息的原始数组         |
| action            | string| 变动类型 ADD-增加成员 REMOVE-移除成员 RENAME-更改群名称|
| rename            | string| 重命名后的新名         |

## 栗子

```
$robot->server->setMessageHandler(function ($message){
    // 群组变动
    if($message instanceof GroupChange){
        /** @var $message GroupChange */
        if($message->action === 'ADD'){
            \Hanson\Vbot\Support\Console::log('新人进群');
            return $message->content;
        }elseif($message->action === 'REMOVE'){
            \Hanson\Vbot\Support\Console::log('群主踢人了');
            return $message->content;
        }elseif($message->action === 'RENAME'){
            \Hanson\Vbot\Support\Console::log($message->from['NickName'].' 改名为 '.$message->rename);
            return $message->content;
        }
    }
});
```