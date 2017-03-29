微信有许多消息类型，例如 文字、语音、视频等等。

Message 是所有消息类的父类，也就是所有消息都含有以下的属性（之后每个消息类就不再讲解这些公共属性）。

Message的`msg['MsgId']`为一个很重要的属性，代表着一个消息的ID，之后也会比较常用，特别在资源消息类中尤为常见。

**所有的msg中的content都是经过`html_entity_decode()`以及`str_replace('<br/>', "\n", $content)`的处理**

**所有的message子类都会保存在`Hanson\Vbot\Collections\Message`中，可以通过 [message()](#获取某条历史信息) 获取存储message的单例实例**

## 基础属性

| 属性                 | 类型   | 含义                                  |
| ---------------      | ------| --------------------                  |
| [from](#from)        | array | 消息来源(群,联系人等)                   |
| [sender](#sender)    | array | 群消息发送者(只有消息来源为群主才不为空)  |
| content              | string| 转为中文的内容                          |
| time                 | int   | 消息发送的时间戳                        |
| [fromType](#fromType)| string| 消息发送者类型                          |
| msg                  | array | 消息原始数据(已废弃) |
| raw                  | array | 消息原始数据（之后每个消息类都会有栗子）  |


### from

消息来源

```
[Uin] => 0
[UserName] => @096fa7d4813f5ec62cb349b584dd4ff4
[NickName] => HanSon
[HeadImgUrl] => /cgi-bin/mmwebwx-bin/webwxgeticon?seq=660180556&username=@096fa7d4813f5ec62cb349b584dd4ff4&skey=@crypt_7528fc6a_e4bdb41352c086dfef3137b30dea8dd8
[ContactFlag] => 3
[MemberCount] => 0
[MemberList] =>  Array  // 当from为群组时，会有member，否则为空数组
(
  [0] => Array
      (
          [Uin] => 0
          [UserName] => @136ddfd8c0bfad11567dcfb9179385b6
          [NickName] => 测试
          [AttrStatus] => 69635
          [PYInitial] =>
          [PYQuanPin] =>
          [RemarkPYInitial] =>
          [RemarkPYQuanPin] =>
          [MemberStatus] => 0
          [DisplayName] =>
          [KeyWord] => yin
      )

  [1] => Array
      (
          [Uin] => 0
          [UserName] => @bd04ef625c2f6449c207b0506d4bfe55
          [NickName] => HanSon
          [AttrStatus] => 33784831
          [PYInitial] =>
          [PYQuanPin] =>
          [RemarkPYInitial] =>
          [RemarkPYQuanPin] =>
          [MemberStatus] => 0
          [DisplayName] =>
          [KeyWord] => fas
      )
)
[RemarkName] =>
[HideInputBarFlag] => 0
[Sex] => 1
[Signature] => Keep Learning, Keep Running // 个性签名
[VerifyFlag] => 0
[OwnerUin] => 0
[PYInitial] => HANSON
[PYQuanPin] => HanSon
[RemarkPYInitial] =>
[RemarkPYQuanPin] =>
[StarFriend] => 0
[AppAccountFlag] => 0
[Statues] => 0
[AttrStatus] => 33784831
[Province] => 广东
[City] => 广州
[Alias] => hanson // 微信号
[SnsFlag] => 17
[UniFriend] => 0
[DisplayName] =>
[ChatRoomId] => 0
[KeyWord] => fas
[EncryChatRoomId] =>

```

### sender 

群消息的发送者（非群组时为空）

```
 Array
(
    [Uin] => 0
    [UserName] => @bd04ef625c2f6449c207b0506d4bfe55
    [NickName] => HanSon
    [HeadImgUrl] => /cgi-bin/mmwebwx-bin/webwxgeticon?seq=660180556&username=@bd04ef625c2f6449c207b0506d4bfe55&skey=@crypt_7528fc6a_185c4ce43b8228a627cd93080c0391f5
    [ContactFlag] => 3
    [MemberCount] => 0
    [MemberList] => Array()
    [RemarkName] =>
    [HideInputBarFlag] => 0
    [Sex] => 1
    [Signature] => Keep Learning, Keep Running
    [VerifyFlag] => 0
    [OwnerUin] => 0
    [PYInitial] => HANSON
    [PYQuanPin] => HanSon
    [RemarkPYInitial] =>
    [RemarkPYQuanPin] =>
    [StarFriend] => 0
    [AppAccountFlag] => 0
    [Statues] => 0
    [AttrStatus] => 33784831
    [Province] => 广东
    [City] => 广州
    [Alias] => hanson //微信号
    [SnsFlag] => 17
    [UniFriend] => 0
    [DisplayName] =>
    [ChatRoomId] => 0
    [KeyWord] => fas
    [EncryChatRoomId] =>
)
```

### fromType

消息发送者的类型

- `System` 系统消息
- `Self` 自己发送的消息
- `Group` 群组消息
- `Contact` 联系人消息
- `Official` 公众号消息
- `Special` 特殊账号消息
- `Unknown` 未知消息

## 获取某条历史信息

`message()->get($msgId)`
