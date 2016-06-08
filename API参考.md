每个小蚁节点都可选的提供了一套API接口，用于从节点获取区块链数据，使得开发区块链应用变得十分方便。接口通过JSON-RPC的方式提供，底层使用HTTP/HTTPS协议进行通讯。要启动一个提供RPC服务的节点，可运行以下命令：

```
dotnet AntSharesDaemon.dll /rpc
```

RPC服务器启动后，会监听TCP端口，默认端口为10332（测试网络的端口为20332）。

命令列表
-------

|方法|参数|返回值|说明|
|---|---|---|---|
|getbestblockhash|_None_|uint256|获取主链中高度最大的区块的散列|
|getblock|uint256 hash|block|根据指定的散列值，返回对应的区块信息|
|getblockcount|_None_|uint32|获取主链中区块的数量|
|getblockhash|uint32 height|uint256|根据指定的索引，返回对应区块的散列值|
|getrawtransaction|uint256 hash|tx|根据指定的散列值，返回对应的交易信息|
|sendrawtransaction|string hex|bool|广播交易|
