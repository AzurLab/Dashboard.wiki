
以下是Clash for Magisk配置文件的部分参数，仅供参考

    port: 7890
    socks-port: 7891
    redir-port: 7892
    allow-lan: true
    mode: rule
    log-level: info
    external-controller: 0.0.0.0:9090
    external-ui: yacd-gh-pages
    dns:
      enable: true
      ipv6: false
      listen: 0.0.0.0:1053

注意到 `sock-port: 7891` 和 `listen: 0.0.0.0:1053`，等下在Adguard需要用到这两个参数


对于Clash For Magisk

编辑starter.yaml文件，将默认的`mode: proxy-only`修改为`mode: redirect`

然后再启动Clash


对于Clash Premium For Magisk

编辑appid.list，删去默认的`ALL`，使文件成为空白

然后启动Clash Premium

然后配置Adguard

点开设置>DNS>选择DNS>添加自定义DNS
根据刚才Clash的配置，我们这里填写`127.0.0.1:1053`，保存

设置>网络>代理>添加代理
代理类型选择SOCKS5，代理主机填写`127.0.0.1`，端口填写`7891`，保存并选择

然后开启Adguard，即可同时使用Clash For Magisk与Adguard