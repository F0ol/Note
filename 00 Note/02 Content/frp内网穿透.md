tag: #frp

# 1 服务端

#### 1.1 frps

#### 1.2 frps.toml

```
bindPort = 7000
```
**运行**
```
./frps -c frps.toml
```
# 2 客户端#

##### 2.1 frpc

##### 2.2frpc.toml

```
serverAddr = "x.x.x.x"
serverPort = 7000

[[proxies]]
name = "ssh"
type = "tcp"
localIP = "127.0.0.1"
localPort = 22
remotePort = 6000
```
**运行**

```
./frpc -c ./frpc.toml
```

> 官方文档 [frp](https://gofrp.org/zh-cn/ "frp 简单、高效的内网穿透工具")
