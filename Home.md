Welcome to the anshi wiki!

持续更新中……

### 关于Relay

本来是Widget渲染部分计划照着Relay复制出来一个版本, 奈何relay太复杂，已放弃……
(认清relay的现实……)
就借鉴relay一些部分吧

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
使用Query类似的行为进行注册，具体细节待完善


## 本地存储
包括本地GraphQL server 以及 真实本地数据库（内存中或者持久化的内容[接口])

### Stream管理方案
准备主体参考React的[HOC](https://reactjs.org/docs/higher-order-components.html)方式，传入一个Widget，返回另一个Container带着传入Widget实现功能。
同时，Container里面的StreamController的释放参考[这个Bloc文章](https://medium.com/flutter-community/reactive-programming-streams-bloc-6f0d2bd2d248)

### GraphQL server
由于通讯方式选择的是GraphQL, Flutter上也没有relay的实现，所以不管服务端是否支持GraphQL我们需要自己实现一个GraphQL server的职责

#### schema
提供完整的schema可供查询 [schema](https://facebook.github.io/graphql/June2018/#sec-Schema)

计划使用[现成的](https://github.com/angel-dart/graphql/tree/master/graphql_schema)库来进行描述。
考虑使用/定义方进行schema描述，并注册。或者单个模型进行与Query以及Mutation分别注册。（与Field进行协同描述）

### 本地数据库
本地数据库可以类比[relay](https://facebook.github.io/relay/docs)的store

#### 本地数据模型
实现上述数据模型的接口

## subscription manager(订阅管理器)
根据上述模型更新的机制描述，会有很多重复的更新回调引用，所以订阅管理器应该维护另一个HashTable, 其中key是生成的一个标识符，value是所需更新的回调(包含StreamController, 以及模型生成的描述：要啥字段啥的，或者就是那个原始的Query), 一旦模型更新之后，`notify`通过key去重，再走第一次的数据抓取流程返回数据

** 把所有的key弄个set，然后去重，直接跑对应的方法性能应该比较好，用HashTable是为了得到O(1)时间复杂度，`抓取方法`机制中应该有个透明缓存埋在里面，所以可能Query的`variable`里面需要有处理跳过缓存的机制

### 缓存
可能有某些模型访问频率非常高，为了提高效率需要预留缓存机制
