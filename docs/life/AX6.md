# 小米 Redmi AX6 自定义 OpenWrt 固件编译全记录

> 从 AC2100+N1 旁路由到一台高性能主力路由的升级之路

使用 AC2100 + N1 旁路由的组合我已经坚持了多年。
AC2100 作为主路由其实日常使用问题不大，但由于它的硬件性能有限，想要承担更多负载、作为科学上网流量入口时明显有些吃力。因此我通过 N1 盒子做旁路由，依靠它优秀的 **AES 加密能力** 来跑代理功能。
虽然这种方案运行稳定，但旁路由本质上使用起来还是麻烦：

- 需要复杂的 DHCP、路由策略
- 一旦主路由或旁路由掉线，家里网络容易出问题
- 插两个设备既费电也占空间

因此我一直想找到一台能够同时满足主路由和科学上网需求的设备。经过长期物色，我最终选择了 **小米 Redmi AX6**。

## 为什么选择红米 AX6？

理由主要有以下几点：

### ① 价格便宜

二手市场常见**不到 100 元**即可入手，性价比极高。

### ② 性能强劲

- Qualcomm IPQ8071A SoC
- 4 核 A53 CPU
- NSS 加速能力（可用于路由转发加速）
  这性能足以代替 N1 作为主力科学上网机器。

### ③ 社区极其活跃

AX6 是 OpenWrt 社区热门机型之一，不仅有大量现成的编译固件，还有许多开发者提供源码，便于我们自行定制固件。

在众多仓库中，我主要参考了以下两个优秀项目：

- **固件源码：**
  [https://github.com/VIKINGYFY/immortalwrt](https://github.com/VIKINGYFY/immortalwrt)
- **编译流程参考：**
  [https://github.com/fightroad/AX6-OpenWRT](https://github.com/fightroad/AX6-OpenWRT)

非常感谢这两位作者的付出，让我能够顺利完成这次自定义固件编译。

## 一、破解 AX6 并刷入过渡固件

要想给 AX6 刷入自己编译的 OpenWrt，第一步当然是破解。

我参考了恩山的这篇教程，流程清晰且成功率高：
👉 [https://www.right.com.cn/forum/thread-8455880-1-1.html](https://www.right.com.cn/forum/thread-8455880-1-1.html)

完成后，你可以选择刷入作者推荐的固件，或继续往下进行完全自定义固件的编译。

## 二、固件编译：现在用 OpenWRT-CI 自动编译

本文最初记录的是在云服务器上手动编译的流程，但那套做法早已弃用。现在我使用 GitHub Actions 自动编译，固件已稳定运行近一年。本节按现行做法重写，手动编译的历史放在下一节。

### 仓库

我的编译仓库是 [Icestab/OpenWRT-CI](https://github.com/Icestab/OpenWRT-CI)，基于 [VIKINGYFY/OpenWRT-CI](https://github.com/VIKINGYFY/OpenWRT-CI) 模版 fork 并精简，仅保留红米 AX6（IPQ807X）设备，去掉其他平台配置与定时任务，改为手动触发编译。

| 目录 | 作用 |
| ---- | ---- |
| `.github/workflows` | CI 配置，AX6 使用 `QCA-AX6.yml` |
| `Config` | 编译配置片段，AX6 使用 `IPQ807X-WIFI-YES.txt` + `GENERAL.txt` |
| `Scripts` | 自定义脚本，负责拉取插件源与主题、参数设置等 |

固件源码使用 [VIKINGYFY/immortalwrt](https://github.com/VIKINGYFY/immortalwrt)。

### 编译流程

全程网页操作，不需要自己维护编译环境：

1. 进入仓库 **Actions** 页面，选择 **QCA-AX6** 工作流，点击 **Run workflow**
2. 两个可选输入：
   - **PACKAGE**：临时调整插件包，多个用换行符隔开。比如这次想加 OpenClash，就填 `luci-app-openclash`，不用改配置文件
   - **TEST**：勾选后只输出配置文件、不编译固件，用来核对配置
3. 等待编译完成，固件自动发布到 **Releases**，命名格式如 `IPQ807X-WIFI-YES-VIKINGYFY-main-26.08.15-12.59.14`，名字里的时间为编译开始时间，方便对照上游源码提交时间
4. 下载固件，照常 sysupgrade 刷入即可

### 固件默认配置

- 主机名 `AX6`，管理地址 `10.0.0.1`
- WiFi SSID `AX6`，初始密码 `12345678`（请尽快修改）
- 默认主题 `aurora`

插件由两部分组成：

- **Config/GENERAL.txt**：固件内置约 108 个软件包，包括 homeproxy（代理）、samba4、UPnP、网络唤醒（wolultra）、WireGuard、磁盘管理及大量 USB 网卡驱动等
- **Scripts/Packages.sh**：编译时动态拉取 OpenClash、Passwall/Passwall2、nikki、momo、tailscale、ddns-go 以及 aurora/argon/kucat 等主题，需要哪个就通过 PACKAGE 输入按需加入

相比当年手动 `make menuconfig` 一个个勾插件，现在增删插件只需要在触发编译时填一下 PACKAGE，或者改 `Config/GENERAL.txt` 提交即可，方便得多。

## 三、历史：早期的手动云编译（已弃用）

以下流程只作记录保留，现在不再使用。

当年的思路是：因为现成固件不是太臃肿、就是缺插件，所以亲自编译。参考 [fightroad/AX6-OpenWRT](https://github.com/fightroad/AX6-OpenWRT) 的完整编译示例：

1. 在 `diy.sh` 中加入所需插件的 feed 源（SSR-Plus、mosdns、ddns-go 等）
2. `make menuconfig` 清理不需要的默认组件（openvpn、samba、多余的 luci app、不需要的 IPv6 工具等）
3. `make defconfig && make -j$(nproc)` 执行编译

编译成果仓库：[Icestab/AX6-OpenWRT](https://github.com/Icestab/AX6-OpenWRT)

期间积累的一些经验（针对手动编译）：

- **WSL 环境**：WSL2 Ubuntu 编译容易踩 PATH、磁盘空间不足等问题，不如云服务器省心
- **镜像源慢**：toolchain 下载常卡在慢速镜像上，海外机器可考虑修改下载脚本、移除中国镜像源
- **加速编译**：高配机器（如 32C64G）直接 `make -j$(nproc)`，可配合 tmpfs 加速，将 build_dir、staging_dir 放进内存（内存足够时）

后来发现了 VIKINGYFY 的 [OpenWRT-CI](https://github.com/VIKINGYFY/OpenWRT-CI) 自动编译模版，我按需求修改为 [红米 AX6 个人 fork 版本](https://github.com/Icestab/OpenWRT-CI)，从此不再需要维护编译环境，编译记录也全部留在 Actions 和 Releases 里，可追溯。

## 四、总结：AX6 是 AC2100+N1 升级的完美选择

经过这次编译和部署，我可以很好地确认：

- AX6 性能足以替代 AC2100 + N1
- 自定义固件让功能完全可控
- 运行稳定，功耗更低
- 社区资源丰富，可长期维护
- GitHub Actions 自动编译省去了环境维护成本，固件构建可复现、版本可追溯

如果你也在寻找一款百元级的高性能 OpenWrt 路由器，AX6 绝对值得考虑。
