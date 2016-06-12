每个小蚁节点都可选的提供了一套API接口，用于从节点获取区块链数据，使得开发区块链应用变得十分方便。接口通过JSON-RPC的方式提供，底层使用HTTP/HTTPS协议进行通讯。要启动一个提供RPC服务的节点，可运行以下命令：

```
dotnet AntSharesDaemon.dll /rpc
```

RPC服务器启动后，会监听TCP端口，默认端口为10332（测试网络的端口为20332）。

命令列表
-------

|方法|参数|说明|
|---|---|---|
|getbestblockhash||获取主链中高度最大的区块的散列|
|getblock|\<hash\>|根据指定的散列值，返回对应的区块信息|
|getblock|\<index\>|根据指定的索引，返回对应的区块信息|
|getblockcount||获取主链中区块的数量|
|getblockhash|\<index\>|根据指定的索引，返回对应区块的散列值|
|getconnectioncount||获取节点当前的连接数|
|getrawmempool||获取内存中未确认的交易列表|
|getrawtransaction|\<txid\> [verbose=0]|根据指定的散列值，返回对应的交易信息|
|gettxout|\<txid\> \<n\>|根据指定的散列和索引，返回对应的零钱信息|
|sendrawtransaction|\<hex\>|广播交易|
