# 目录内容

* [Connection接口](#Connection接口)
    * 方法
        * Send
        * Close
        * GetRemoteAddress]
        * GetRemoteIP
        * GetRemotePort
        * GetLocalAddress
        * GetLocalIP
        * GetLocalPort
* [CStore接口](#CStore接口)
    * 方法
        * Set
        * Get
        * Del
        * Range
        * Len
* [Procotol接口](#Procotol接口)
    * 方法
        * Input
        * Decode
        * Encode
* [Goer](#Goer)
    * 属性
    * 方法
* TCPConnection
    * 属性
    * 方法
* UDPConnection
    * 属性
    * 方法
* Timer定时器
    * 属性
    * 方法

***

## Connection接口
* ## Send(data string, raw bool) interface{}
        说明:用当前连接发送数据
        参数:
        [data string] 待发送的数据。
        [raw bool]    是否发送原始数据，即不经过应用层协议编码，直接发送数据。
        返回值:
        interface{}     消息发送状态
        当返回nil时表示数据已经发送到应用层发送缓冲区，等待发送到系统内核发送缓冲区;
        当返回false时，发送失败，返回true表示已经发送到系统内核发送缓冲区。
* ## Close(data string)
        说明:关闭连接
        参数:
        [data string]   关闭时待发送的数据, 可用于通知客户端，服务端准备关闭连接。
