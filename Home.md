Welcome to the anshi wiki!

持续更新中……

### 数据模型端通讯机制说明
#### 数据模型
所有的模型类都实现一个接口，包含`update`以及`notify`方法，update签名如下
`(操作) -> ()` 其中操作内容为
`{operation: add|update|delete, [affected_field: array(fields)]`
其中，update方法需要提供受影响的字段列表

notify方法在update之后会通知subscription manager如何向对应的sink发送对应的更新信息

其中：
假设有n个模型
store manager应该维护n个HashTable, 大致样式为

          ┌────────────────────────────────┐
          │              Model             │
          │                                │
          │                                │
          │┌───────┐┌───────┐┌───────┐     │
          ││ field ││ field ││  ...  │     │
          │└───────┘└───────┘└───────┘     │
          └────────────────────────────────┘

field也是key，存储的内容为一个订阅列表，有了订阅列表才好在有相应的改动之后直接通知相应的subscriber
subscriber自己有取消订阅以及反注册的职责
特别的：可能有一个subscriber订阅多个field，所以实际通知那一级应该有一个去重机制

##### Field
Field可以是scalar类型，也可以是另一个model，与GraphQL里面的Field是一个东西，但是分开实现，方便后期迁移GraphQL服务器
scalar类型的话直接注册回调到对应的表里，model的话就应该渗透进去注册到相应的scalar对应的回调列表中

属性为：类型、标识符


#### Query绑定
再收到Query之后，解析出对应的字段之后，把生成的解析器注册到上述HashTable中，解析器的构造以及工作机制领述

#### Mutation处理
Mutation作为一个修改动作不需要进行注册，但是它需要修改的字段更新之后，应由模型的更新机制通知subscription manager

#### Subscription
未实现


## 本地存储
包括本地GraphQL server 以及 真实本地数据库（内存中或者持久化的内容[接口])

### GraphQL server
由于通讯方式选择的是GraphQL, Flutter上也没有relay的实现，所以不管服务端是否支持GraphQL我们需要自己实现一个GraphQL server的职责

#### schema
提供完整的schema可供查询 [schema](https://facebook.github.io/graphql/June2018/#sec-Schema)

### 本地数据库
本地数据库可以类比[relay](https://facebook.github.io/relay/docs)的store

#### 本地数据模型
实现上述数据模型的接口

