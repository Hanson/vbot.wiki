## 集合概念

### 基础联系人对象集合(BaseCollection)

- Contact 联系人
- Group 群组
- Member 全部群组群成员
- Official 公众号
- Special 特殊账号（微信助手、文件传输助手等）

以上对象均继承于 [BaseCollection](https://github.com/HanSon/vbot/blob/master/src/Collections/BaseCollection.php)

### 其他对象集合(collection)

- Account 所有联系人对象
- Message 消息

所有Collection对象均继承于 [Collection](https://github.com/illuminate/support/blob/master/Collection.php)