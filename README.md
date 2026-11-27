# DNS Lite for Surge

V1.0 国内/国外双 DNS 智能分流 + 广告与追踪域名拦截。

- 国内域名走国内 DNS: 223.5.5.5 / 114.114.114.114 / 119.29.29.29
- 其余走国外加密 DNS (DoH): 223.5.5.5 / 1.1.1.1 / 8.8.8.8
- 劫持硬编码 DNS, 防止 DNS 泄露
- 广告与追踪域名拦截 (blackmatrix7 Advertising 规则集)

## 安装

在 Surge 里添加模块, 粘贴下面的链接:

```
https://raw.githubusercontent.com/weifanglbj/surge-dns-lite/main/dns-lite.sgmodule
```

## DNS 清理缓存

模块带一个 "DNS 清理缓存" 面板 (脚本原作者 zZPiglet), 在 Surge 面板里点右上角刷新按钮, 才会清理 DNS 缓存。

开了之后如果哪个网站打不开, 先点面板右上角刷新清一下 DNS 缓存, 还不行就把这个模块关掉。
