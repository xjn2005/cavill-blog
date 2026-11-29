---
title: "我的个人服务器配置"
description: "记录我的个人服务器配置：在 2 核 2 GB Linux 云服务器上用 Docker 部署 FreshRSS、Umami 和 Artalk，并配置 Nginx 反向代理、HTTPS、自动巡检与定时备份。"
pubDatetime: 2026-11-29T08:52:38.431Z
tags:
  - Linux
  - Docker
  - Nginx
  - 自托管
draft: false
---

我有一台 2 核 CPU、2 GB 内存的 Linux 云服务器，用来运行个人网站和一些自托管服务。下面记录我的部署方式。

除了我的网站，我部署了 RSS 阅读器、网站统计工具和评论系统。我也配置了定时巡检与备份，让服务器可以一刻不停的工作（看起来我很有当资本家的天赋）。

## Table of contents

## 服务器配置

这台服务器的主要配置如下：

| 项目       | 配置                   |
| ---------- | ---------------------- |
| CPU        | 2 核                   |
| 内存       | 2 GB                   |
| 系统盘     | 40 GB                  |
| 操作系统   | Alibaba Cloud Linux 3  |
| 容器       | Docker、Docker Compose |
| Web 服务器 | Nginx                  |

服务器还配置了2G 的 Swap，用来在内存紧张时提供一定缓冲。

对于个人博客、RSS 阅读器和网站统计这样的轻量服务，目前的配置基本够用。不过，是否需要更高配置，还是取决于访问量、运行的服务和数据规模。

### 服务器怎么选？

如果你也想搭建个人网站或自托管服务，可以先从入门配置开始，按需升级。选购时除了关注 CPU 和内存，也建议留意带宽、流量限制、磁盘空间以及续费价格。**但尽量选择头部厂商的产品**。

<u>腾讯云邀请我参与这次推广。如果你也准备搭建个人服务器，可以通过下面的活动页面了解相关产品。</u>

<figure style="max-width: 560px; margin: 1.5rem auto;">
  <a
    href="https://cloud.tencent.com/act/cps/redirect?redirect=2446&amp;cps_key=58f11f48d830e3df1c72c134c86ad3be&amp;from=console"
    target="_blank"
    rel="sponsored noopener noreferrer"
    style="display: block;"
  >
    <img
      src="https://picgocloud.com/m/22b2jxrd/11bf305d-85e6-4bb5-b200-4fb245aa0156.png"
      alt="腾讯云云产品精选福利：云服务器、数据库等多款产品特惠，点击查看活动"
      width="1168"
      height="648"
      loading="lazy"
      decoding="async"
      style="display: block; width: 100%; height: auto; margin: 0;"
    >
  </a>
</figure>

> [!info]说明
> 本文中的腾讯云链接为推广链接。如果你通过该链接完成符合条件的购买，我可能会获得一定佣金。

这些部署方式也可供其他 Linux 服务器参考，具体目录、权限和防火墙设置需要根据实际环境调整。

## 我的服务架构

目前，这台服务器主要运行着以下服务：

| 服务     | 用途             |
| -------- | ---------------- |
| FreshRSS | RSS 阅读器       |
| Umami    | 网站访问统计     |
| Artalk   | 评论系统         |
| Nginx    | HTTPS 和反向代理 |

这些服务大多运行在 Docker 容器中。Nginx 负责接收外部请求，再根据域名将请求转发给对应的服务。

例如，当我访问 RSS 服务的域名时，请求会先到达 Nginx，然后被转发给 FreshRSS。

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://picgocloud.com/m/22b2jxrd/2499865c-2556-4179-853b-7d822c3c9b69.png"
    alt="screenshot"
    style="display: block; width: 70%; height: auto; margin: 0 auto;"
  >
</figure>

FreshRSS、Umami 和 Artalk 的应用端口只绑定在服务器本机的 `127.0.0.1` 上，再由 Nginx 对外提供访问。

## Nginx

Nginx 在我的服务器上主要做两件事：

1. 根据域名，将请求转发给对应的服务。
2. 配置 HTTPS，让访问过程使用加密连接。

例如，FreshRSS 的反向代理配置中有这样一段：

```nginx
location / {
    proxy_pass http://127.0.0.1:8088;

    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

其中，`proxy_pass` 指定了请求要被转发到哪里。上面的配置会将请求交给本机 `8088` 端口上的 FreshRSS。

其他几行 `proxy_set_header` 用于向后端传递原始域名、客户端 IP 和访问协议等信息。

这样，我不需要在浏览器地址中输入端口号，而是可以通过不同的子域名访问不同服务。

## HTTPS：使用 Certbot 管理证书

我使用 Certbot 为站点配置 Let's Encrypt 证书。证书和对应的 Nginx 配置完成后，访问 HTTP 地址会跳转到 HTTPS。

为了避免证书过期，我在 root 的定时任务中设置了自动续期。下面是一个示例：

```cron
17 3 * * * /usr/bin/certbot renew --quiet --deploy-hook "systemctl reload nginx"
```

它会在每天凌晨 3:17 （至于为什么是这个时间我有点忘记了，极大概率是当时我在这个时间刚刚配置好😵‍💫）检查是否有证书需要续期。当证书成功续期后，再重新加载 Nginx。

可以用下面的命令查看 root 的定时任务：

```bash
sudo crontab -l
```

证书的私钥必须妥善保管，**不要上传到公开仓库或分享给他人**。

## FreshRSS

[FreshRSS](https://freshrss.org/) 是一款开源的 RSS 阅读器。我用它集中阅读订阅我喜欢的博客和其他高质量信息源。

我的 FreshRSS 使用 Docker Compose 部署。下面是根据实际配置整理的示例，其中的数据目录已替换：

```yaml
services:
  freshrss:
    image: lscr.io/linuxserver/freshrss:latest
    container_name: freshrss
    restart: unless-stopped

    ports:
      - "127.0.0.1:8088:80"

    environment:
      PUID: "1000"
      PGID: "1000"
      TZ: Asia/Shanghai

    volumes:
      - /home/example/services/rss/data:/config

    logging:
      options:
        max-size: "10m"
        max-file: "3"
```

这里有几个值得注意的配置：

- `127.0.0.1:8088:80`：将容器内的 80 端口映射到服务器本机的 8088 端口。
- `volumes`：将配置和数据保存在宿主机目录，便于容器重建后继续使用。
- `restart: unless-stopped`：让容器在适当情况下自动重启。
- `logging`：限制 Docker 日志文件的大小和数量。

将配置保存为 `docker-compose.yml` 后，可以在配置文件所在目录运行：

```bash
sudo docker compose up -d
```

上面的 `/home/example/services/rss/data` 是示例路径。实际使用时，需要修改为自己的数据目录，并根据服务器用户调整 `PUID` 和 `PGID`。

## Umami

[Umami](https://umami.is/) 是我使用的网站统计工具，用来了解网站的访问情况。

Umami 需要数据库保存数据，因此我的 Docker Compose 配置包含两个服务：

- `umami`：统计应用。
- `db`：PostgreSQL 数据库。

Umami 应用只监听服务器本机的端口，再通过 Nginx 绑定到对应的子域名。

在 Compose 配置中，数据库连接和应用密钥使用环境变量：

```yaml
environment:
  DATABASE_URL: postgresql://umami:${UMAMI_DB_PASSWORD}@db:5432/umami
  APP_SECRET: ${UMAMI_APP_SECRET}
  TWO_FACTOR_ENCRYPTION_KEY: ${UMAMI_2FA_KEY}
```

这里的 `${UMAMI_DB_PASSWORD}` 等内容只是变量引用，并不包含真实密钥。部署时需要安全地提供对应的变量值，不要把包含真实凭据的文件公开到代码仓库。

PostgreSQL 使用 Docker 数据卷保存数据：

```yaml
volumes:
  - umami-db-data:/var/lib/postgresql/data
```

我的配置中还为数据库和 Umami 分别设置了健康检查。数据库通过健康检查后，Umami 才会启动。

服务运行后，在 Umami 后台添加网站，并将生成的统计脚本加入网站，即可开始收集访问数据。

## Artalk

[Artalk](https://artalk.js.org/) 是一款开源的自托管评论系统。我用它为个人博客提供评论功能，评论数据保存在自己的服务器上。

我的 Artalk 使用 Docker 运行，整体访问流程是：

<figure style="max-width: 620px; margin: 1.5rem auto; text-align: center;">
  <img
    src="https://picgocloud.com/m/22b2jxrd/2317005f-fe00-4134-8d70-eacf3461b45e.png"
    alt="screenshot"
    style="display: block; width: 80%; height: auto; margin: 0 auto;"
  >
</figure>

Artalk 的应用端口只绑定在服务器本机，再由 Nginx 处理外部请求和 HTTPS。

### 数据持久化

Artalk 的数据目录通过 Docker 挂载到宿主机。下面是示例形式：

```text
/home/example/services/artalk/data → 容器内的 /data
```

这样，即使需要重新创建容器，也可以继续使用保存在宿主机目录中的数据。

需要注意，**数据持久化不等于备份**：如果服务器磁盘损坏，宿主机目录中的数据也可能丢失。

### Nginx 反向代理

我的服务器使用 Nginx 将 Artalk 子域名的请求转发到本机端口。下面是一个简化示例：

```nginx
server {
    listen 80;
    server_name comment.example.com;

    location / {
        proxy_pass http://127.0.0.1:23366;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

其中，`comment.example.com` 是示例域名，需要替换成自己的域名。这段配置只展示反向代理的基本结构。对外使用时，还需要配置 HTTPS。

## 自动巡检

服务多了以后，逐个检查比较麻烦。我使用一份脚本定时检查服务器和服务的状态。

它会检查：

- 主站、博客、FreshRSS 和 Umami 接口是否可以访问。
- FreshRSS、Umami 和数据库容器是否运行。
- 系统盘使用率是否达到设定阈值。
- 可用内存是否低于设定阈值。

如果发现异常，脚本会通过 [Resend](https://resend.com/) 发送邮件提醒，同时将检查结果写入日志。

这份脚本由 systemd 定时器调用。下面是一个定时器示例：

```ini
[Unit]
Description=Run server health check every morning

[Timer]
OnCalendar=*-*-* 09:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

`Persistent=true` 的作用是：如果定时器在计划运行时间没有处于活动状态，下次启动时可以补上错过的运行。

如果服务名为 `server-healthcheck`，可以使用下面的命令查看运行记录：

```bash
sudo journalctl -u server-healthcheck.service -n 50 --no-pager
```

服务名需要替换为自己的实际配置。

## 自动备份

除了巡检，我还配置了本地备份脚本，由 systemd 定时运行。

目前的备份主要包括：

- Umami 的 PostgreSQL 数据库。
- FreshRSS 数据和配置。
- Nginx、证书、自动化脚本和部分其他服务器配置。
- 相关 Docker 容器的元数据。

备份按日期保存，旧备份会按照脚本中的保留规则清理。如果备份过程中出现脚本检测到的错误，也会尝试发送邮件提醒。

## 最后

实话实说，最初购买服务器是为了网站备案。后来开始部署服务也是希望让这台服务器发挥它最大的功能，不要闲置。
