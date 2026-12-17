---
title: KingBase数据库更换证书
date: 2026-12-17 10:00:00
tags:
  - kingbase
  - linux
  - ops
categories:
  - ops
author: pairs
top: false
cover: /images/default-cover.jpg
toc: true
comments: true
---

# KingBase数据库更换证书

## 1. 定位安装路径并替换证书

找到金仓数据库安装路径，例如：

```text
/opt/Kingbase/ES/V8/KESRealPro/V008R006C008B0014/
```

该目录下存在 `license.dat` 文件，使用新的证书文件替换该文件。

## 2. 修改license文件属主

使用 `root` 用户将 `license.dat` 的属主修改为 `kingbase` 用户（`kingbase` 用户直接 `chown` 会提示「不允许的操作」）。

```bash
su root
chown kingbase:kingbase license.dat
```

## 3. 切换kingbase用户进入bin目录

```bash
# kingbase数据库bin目录一般位于：/opt/Kingbase/ES/V8/KESRealPro/V008R006C008B0014/Server/bin
su kingbase
cd /opt/Kingbase/ES/V8/KESRealPro/V008R006C008B0014/Server/bin
```

## 4. 重启金仓数据库

使用bin目录下的 `sys_ctl` 命令重启金仓数据库：

```bash
# -D 指定金仓数据目录，一般位于 /opt/Kingbase/ES/V8/data
sys_ctl -D /opt/Kingbase/ES/V8/data restart
```

![KingBase数据库更换证书](https://cdn.jsdelivr.net/gh/pairs-vip/source-pairs-vip.github.io@main/static_resource/kingbase_license/kingbase_replace_license.png)
