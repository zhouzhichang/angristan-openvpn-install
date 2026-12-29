# openvpn-install（自用精简版）

我（zhouzhichang）自用的 OpenVPN 一键安装脚本，跑在 Debian / Ubuntu 云服务器上：一条命令装好服务端，交互式加客户端；再跑一次就能删客户端或彻底卸载。

## 快速开始

```bash
sudo bash openvpn-install.sh
```

脚本依次问：公网地址、端口（默认 1194）、协议（UDP / TCP）、DNS、第一个客户端名。全部回车走默认值即可。

装完在 `~/` 下生成 `client-<名字>.ovpn`，导入手机 / 电脑的 OpenVPN 客户端就能连。

## 再跑一次能干什么

- 添加新客户端（每个客户端独立证书，互不影响）
- 撤销指定客户端（吊销证书 + 删除配置）
- 彻底卸载 OpenVPN（清配置、iptables 规则、证书目录）

## 前置条件

- Debian 10+ / Ubuntu 20.04+（systemd + apt）
- root 权限
- 云厂商安全组需自己放行所选协议的端口（脚本只处理本机防火墙）

## 说明

- DNS 默认 Cloudflare + Google 两组，改脚本顶部 `DNS=` 变量即可。
- 脚本按仓库内 LICENSE（MIT）条款使用；自用工具，不承诺技术支持，上生产前先在测试机验证。
