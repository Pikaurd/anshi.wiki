当前依据的[relay](http://facebook.github.io/relay/)版本是v2.0.0-rc.1

#### 获取数据流程
假设`schema`已经有了，并且`response`已经得到了
1. `RelayMordenEnvironment`持有`RelayPublishQueue`
2. `response`通过`RelayResponseNormalizer`与`schema`的定义，把返回内容标准化为只有一级的形式
3. 标准化后的结果通过`RelayPublishQueue`, 通知`store`
4. `store`更新已有的RecordSource

#### 通知更新流程
假设`schema`和`environment`已经有了
1. `environment`收到了`mutation`, 发request
2. 走获取数据流程
3. `RelayPublishQueue`通知`Store`需要更新
4. `store`在更新的时候会把需要更新的ID与每个`subscription`中`snapshot`的`key`做对比, 如果存在则走Snapshot填充数据流程, 得到更新后的结果
5. 更新后的结果再通知subscription进行实际更新

#### Snapshot填充数据流程
假设`schema`, `RecordSource`已经有了

1. 通过`GraphQL`以及`schema`可以生成查询集合
2. `RelayReader`根据查询集合可以从`RecordSource`里查出所需内容
