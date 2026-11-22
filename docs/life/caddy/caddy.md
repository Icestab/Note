# 使用 dufs 自建 WebDAV 服务器

> 从 Caddy 定制编译到 dufs 一条命令，搭建 WebDAV 快了不止一点

## 前言

如果你需要一个 WebDAV 服务器用于同步你的数据，比如我——密码工具数据同步。市面上也有不少网盘类服务提供这项功能，不过介于密码文件过于重要，放在自建的服务上还是让人放心一点。

本文最初记录的是用 Caddy 加 WebDAV 插件搭建的方案，但那套流程要定制编译、进容器替换二进制、手写 Caddyfile，相当折腾。后来我换成了 [dufs](https://github.com/sigoden/dufs)，一条命令就部署完成，已经稳定使用一段时间，本文据此重写；Caddy 的旧方案压缩到文末保留。

## 为什么选 dufs

[dufs](https://github.com/sigoden/dufs) 是一个 Rust 编写的文件服务器（Apache-2.0 协议，11k+ stars），WebDAV 是原生功能，不需要像 Caddy 那样额外编译插件。

| 对比项 | Caddy + WebDAV 插件 | dufs |
| ------ | ------------------- | ---- |
| WebDAV 支持 | 需定制编译加插件 | 原生支持 |
| 部署 | 下载定制二进制、进容器替换、写 Caddyfile | 一条命令 / 一个镜像 |
| 用户密码 | hash-password 生成 + basicauth 配置块 | `-a user:pass@/:rw` 一个参数 |
| 额外功能 | 仅文件服务 | Web UI、上传、搜索、断点续传等 |

dufs 覆盖的功能：静态文件服务、拖拽上传、在线创建/编辑/搜索、断点续传、访问控制、HTTPS、WebDAV，用 curl 操作也很顺手。

## 一、准备

一台能跑 Docker 的机器，不限于 NAS、软路由、或者一个刷了 Linux 的电视盒子；不想用 Docker 也可以直接跑二进制。

## 二、部署

**Docker（推荐）**

创建数据目录并启动：

```sh
mkdir -p /dufs/data

docker run -d --name dufs --restart unless-stopped \
  -p 5000:5000 \
  -v /dufs/data:/data \
  sigoden/dufs /data -A
```

浏览器访问 `ip:5000`，能看到文件列表页面就说明部署成功。

::: tip 提示

`-A` 允许全部操作（上传、删除、搜索等），这里先跑通验证。正式使用请按下一节配置账号权限，**把 `-A` 去掉**，否则任何访问者都能改删文件。

:::

**二进制安装（可选）**

不喜欢 Docker 的话，dufs 是单文件二进制，装完即用：

```sh
# Homebrew
brew install dufs

# 或从 GitHub Releases 下载对应架构的二进制，加入 PATH 即可
# https://github.com/sigoden/dufs/releases
```

## 三、用户密码与权限

无密码的文件服务暴露在公网非常危险。dufs 用 `-a` 一个参数完成账号和路径权限配置：

```sh
dufs -a admin:admin@/:rw -a guest:guest@/
```

- `@` 分隔账号和路径，不写账号表示匿名用户
- `:` 分隔用户名和密码，`,` 分隔多个路径
- 路径后缀 `:rw` / `:ro` 表示读写 / 只读，`:ro` 可省略

常用规则示例：

| 规则 | 含义 |
| ---- | ---- |
| `-a admin:admin@/:rw` | admin 对所有路径可读写 |
| `-a guest:guest@/` | guest 对所有路径只读 |
| `-a user:pass@/:rw,/dir1` | user 对 `/*` 可读写，但 `/dir1/*` 只读 |
| `-a @/` | 所有路径匿名公开 |

Docker 下把参数加进启动命令即可：

```sh
docker run -d --name dufs --restart unless-stopped \
  -p 5000:5000 \
  -v /dufs/data:/data \
  sigoden/dufs /data -a admin:123456@/:rw
```

::: tip 提示

1. 账号权限受全局权限限制：没开 `--allow-upload` 时，即使账号是 `:rw` 也不能上传。
2. 密码写在命令行里会被 `ps` 看到，介意的话可用 dufs 支持的 **sha-512 哈希密码**（注意用单引号包裹，避免 `$6$` 被 shell 展开）：

   ```sh
   openssl passwd -6 123456   # 生成哈希
   dufs -a 'admin:$6$...哈希.../@/:rw'
   ```

   只支持 sha-512（以 `$6$` 开头），且使用哈希密码时 digest 认证不可用。

:::

## 四、HTTPS

与 Caddy 时代相同的需求：WebDAV 一般要端口映射到公网，用域名 + DDNS 的方式访问，切换为 HTTPS 能有效保护文件传输。

家庭网络没有 80/443 端口，无法自动签发证书，直接去域名购买商申请一个免费证书即可。dufs 原生支持 TLS，参数一挂就生效：

```sh
dufs --tls-cert my.crt --tls-key my.key
```

Docker 下把证书目录挂进容器：

```sh
docker run -d --name dufs --restart unless-stopped \
  -p 5000:5000 \
  -v /dufs/data:/data \
  -v /dufs/certs:/certs \
  sigoden/dufs /data -a admin:123456@/:rw \
  --tls-cert /certs/yourdomain.com.crt --tls-key /certs/yourdomain.com.key
```

## 五、日常使用

**Web 界面**：浏览器直接打开 `http://ip:5000`，支持拖拽上传、新建/编辑/搜索文件、打包下载目录。

**WebDAV 客户端**：地址就是服务根地址，填上账号密码即可：

```
http://ip:5000        # 或 https://yourdomain.com:5000
```

Windows 资源管理器、macOS Finder 都能直接映射；我的密码工具同步也是挂这个地址。

**curl**：

```sh
curl -T file http://ip:5000/file          # 上传
curl http://ip:5000/file                  # 下载
curl -o dir.zip http://ip:5000/dir?zip    # 打包下载目录
```

## 六、历史：Caddy 定制编译方案（已弃用）

以下流程只作记录保留，现在不再使用。

当年的做法：从 [caddy 下载界面](https://caddyserver.com/download) 选好架构、搜索 webdav 插件下载定制二进制：

![2](./2.webp)

![3](./3.webp)

上传后进入容器把 `/usr/bin/caddy` 替换为定制二进制，再手写 Caddyfile 配置 `webdav` 路由与 `basicauth` 密码（`caddy hash-password` 生成），HTTPS 部分挂 `tls {$SSL_CERT_PATH} {$SSL_KEY_PATH}`。跑通后是这样：

![4](./4.webp)

整个流程涉及定制下载、容器内替换、多段配置文件，迁移和升级都很麻烦。当时我还把改好的镜像传到了 Docker Hub：`docker pull icestab/caddy-webdav:2`，现在也不再需要了。换到 dufs 后一条命令完事，至此彻底告别这套流程。
