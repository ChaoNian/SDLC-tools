
直接在终端里看清哪些应用正在联网、流量去往何处，以及连接何时出现异常。
RustNet 填补了 ss/iftop 与 Wireshark 之间的空白。它在 Linux、macOS、Windows 和 FreeBSD 上以纯被动方式监控实时 TCP、UDP 和 QUIC 连接，提供内核级进程归属、深度协议识别与启动后沙箱隔离——支持在 SSH 会话中流畅运行，且不会向网络发送任何主动探测包。
https://github.com/domcyrus/rustnet/blob/main/README.zh-CN.md