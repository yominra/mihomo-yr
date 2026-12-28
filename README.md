# mihomo-yr

mihomo自定义精装桶VPS专用脚本，用于平替甬哥的Sing-box-yg精装桶一键五协议共存脚本

sing-box的新版本存在诸多问题，包括但不限于在1.11.0以后的版本移除了geosite、IP优先级指定等功能，而且在笔者的服务器上修改json配置文件不是很方便，故舍弃sing-box转向别的内核。

VMess+ws+tls协议已拆分为Vless+ws+TLS，专门用于CDN回源和Argo隧道

因为裸机的VMess+ws极其容易封端口，故默认注释，请您需要的时候启用

Hysteria2的端口跳跃不需要在服务端的配置文件中添加，在客户端自行添加即可。

如果您的VPS**只有**IPv6，请先阅读*纯IPv6 VPS必看*。

### 纯IPv6 VPS必看

如果您的VPS没有IPv4地址，则需要指定DNS64。

请转到

```editorconfig
/etc/systemd/resolved.conf
```

并在[Resolve]下添加或修改：

```editorconfig
[Resolve]
DNS=2a00:1098:2b::1 2a00:1098:2c::1
```

此处若有其他DNS服务器，则将它们后移，确保

```editorconfig
2a00:1098:2b::1 2a00:1098:2c::1
```

在第一优先级

在使用systemd-resolved的Linux主机上**不推荐**修改/etc/resolv.conf来指定DNS服务器。

### 使用
前往metacubex/mihomo
[https://github.com/metacubex/mihomo](https://github.com/MetaCubeX/mihomo/releases)
下载对应的平台版本
个人常用
```link
https://github.com/MetaCubeX/mihomo/releases/download/v1.19.36/mihomo-linux-arm64-v1.19.36.deb
```
```link
https://github.com/MetaCubeX/mihomo/releases/download/v1.19.36/mihomo-linux-amd64-v3-v1.19.36.deb
```
然后chmod +x并用apt安装

#### 后台运行
mihomo
```shell
nohup mihomo > /root/.config/mihomo/mihomo.log 2>&1 &
```
Psiphon3单行版
```shell
./sbwpph_amd64 -b 127.0.0.1:40000 --cfon --country US > /root/.config/mihomo/wgph.log 2>&1 &
./sbwpph_arm64 -b 127.0.0.1:40000 --cfon --country US > /root/.config/mihomo/wgph.log 2>&1 &
```
#### 爬取配置文件模板
```
wget https://raw.githubusercontent.com/yominra/mihomo-yr/main/config.yaml.template
```
#### 迁移ygkkkca证书
```shell
mv /root/ygkkkca/*.* /root/.config/mihomo/
```
在使用之前，请先在.env文件中指定UUID

如果您要使用Vless+reality协议，则需要指定公钥、私钥与ShortID

公钥与私钥用以下命令指定：

```shell
sing-box generate reality-keypair
```

ShortID用以下命令指定

```shell
sing-box generate rand --hex 4
```

然后，复制**私钥**到.env的VLPrivateKey，**公钥**复制到客户端节点

如果您要使用自签证书，请运行以下命令：

```shell
openssl ecparam -genkey -name prime256v1 -out /etc/s-box/private.key

openssl req -new -x509 -days 36500 \
  -key $HOME/.config/mihomo/private.key \
  -out $HOME/.config/mihomo/cert.pem \
  -subj "/CN=www.bing.com"
```

如果您要使用acme脚本申请证书，可以使用甬哥的脚本[https://github.com/yonggekkk/acme-yg](https://github.com/yonggekkk/acme-yg)

或者acme.sh官方脚本
[https://github.com/acmesh-official/acme.sh](https://github.com/acmesh-official/acme.sh)

填写好这些信息后，用
```shell
set -a && source .env && set +a && envsubst < config.yaml.template > config.yaml
```

生成最终配置，然后直接运行mihomo即可。


### 赛风 Psiphon3 单行版

~~[https://github.com/krebsgeorge/wg-psiphon](https://github.com/krebsgeorge/wg-psiphon)~~
这个项目中的二进制文件是空的。直接从甬哥的仓库中获取
```shell
wget https://raw.githubusercontent.com/yonggekkk/sing-box-yg/main/sbwpph_amd64 && chmod +x sbwpph_amd64
```
```shell
wget https://raw.githubusercontent.com/yonggekkk/sing-box-yg/main/sbwpph_arm64 && chmod +x sbwpph_arm64
```

笔者注：在使用甬哥的单行版Psiphon时，容易出现
```shell
./wgph: line 1: $'\r': command not found
```
错误

此时只需要
```
sed -i 's/\r$//' ./sbwpph_amd64
sed -i 's/\r$//' ./sbwpph_amd64
```
即可


运行示例：
```shell
./sbwpph_amd64 -h
./sbwpph_arm64 -h
```
```shell
./sbwpph_amd64 -b 127.0.0.1:40000 --cfon --country US
./sbwpph_arm64 -b 127.0.0.1:40000 --cfon --country US
```
支持了这些国家
```txt
奥地利（AT）
澳大利亚（AU）
比利时（BE）
保加利亚（BG）
加拿大（CA）
瑞士（CH）
捷克 (CZ) 
德国（DE）
丹麦（DK）
爱沙尼亚（EE）
西班牙（ES）
芬兰（FI）
法国（FR）
英国（GB）
克罗地亚（HR）
匈牙利 (HU) 
爱尔兰（IE）
印度（IN）
意大利 (IT)
日本（JP）
拉脱维亚（LV）
荷兰（NL）
挪威 (NO) 
波兰（PL）
葡萄牙（PT）
罗马尼亚 (RO) 
塞尔维亚（RS）
瑞典（SE）
新加坡 (SG) 
斯洛伐克（SK）
美国（US）
```

### BBR加速

如果您要使用基于TCP的协议，如Snell v6等或者tsubasa协议，请开启BBR加速。

BBR加速需要内核支持，请自行查询能否开启。如不能请使用Hysteria2和Tuic5。

笔者注：截止到笔者整理第一版mihomo-yr简易教程的时候(2026年12月26日)，Tsubasa协议还没有进入任何常见代理内核（xray、singbox、mihomo），而且官方的图形化支持不好。如有需要请使用byjoey大佬的tsubasacli
[https://github.com/byJoey/tsubasactl](https://github.com/byJoey/tsubasactl)

### 客户端链接

#### MS Windows / macOS Universe / GNU Linux

v2rayN [https://github.com/2dust/v2rayN](https://github.com/2dust/v2rayN)

Throne (Legacy nekobox) [https://github.com/throneproj/Throne](https://github.com/throneproj/Throne)

NekoBox (qr243vbi Version) [https://github.com/qr243vbi/nekobox](https://github.com/qr243vbi/nekobox)

#### Linux 透明代理

v2rayA [https://github.com/v2rayA/v2rayA](https://github.com/v2rayA/v2rayA)

笔者注：截止到笔者整理第一版mihomo-yr简易教程的时候(2026年12月26日)，v2rayA 仍然没有支持 macOS 的 Packet Filter（PF）防火墙。

#### Android

v2rayNG [https://github.com/2dust/v2rayng](https://github.com/2dust/v2rayng)

Throne (Legacy nekobox) [https://github.com/throneproj/ThroneForAndroid](https://github.com/throneproj/ThroneForAndroid)

#### iOS (非中国大陆区)

Streisand (Xray) [https://apps.apple.com/us/app/streisand/id6450534064](https://apps.apple.com/us/app/streisand/id6450534064)

Clash Mi [https://apps.apple.com/us/app/clash-mi/id6744321968](https://apps.apple.com/us/app/clash-mi/id6744321968)

笔者注：Anywhere是**恶意软件**，由 知识噪音 指出，请不要下载。

### 待完善功能

- [ ] WARP 申请
- [ ] 本地节点导出
- [ ] 本地 Psiphon3
- [ ] 三通道域名分流
