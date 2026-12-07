# 部署指南

软件以Docker镜像的形式发布，Docker镜像为`ttttmr/wechat2rss`，有`amd64`和`arm64`两个版本，支持Apple Silicon

如果你有服务器，推荐使用Docker Compose部署，推荐512M内存以上配置

如果你没有服务器，或不熟悉Docker，可以试试云服务

[一键部署到Railway](#railway部署)

[一键部署到Sealos](#sealos部署)

[一键部署到Zeabur](#zeabur部署)

## Docker Compose 部署

Install Docker with Compose V2 for your operating system: [Docker Desktop for Mac](https://docs.docker.com/desktop/setup/install/mac-install/) or [Docker Engine for Linux](https://docs.docker.com/engine/install/) with the [Compose plugin](https://docs.docker.com/compose/install/linux/). Start Docker, then check that both commands succeed:

```shell
docker info
docker compose version
```

Create a directory for this deployment and run the remaining Compose commands there. Download the template once, before entering your license details:

```shell
mkdir wechat2rss && cd wechat2rss
curl -fL https://wechat2rss.xlab.app/docker-compose.yml -o docker-compose.yml
```

修改配置文件，填写`LIC_EMAIL`、`LIC_CODE`和`RSS_HOST`等配置到环境变量中

```shell
vi docker-compose.yml
```

> [!TIP]
> 如果Docker Hub无法访问，可以替换镜像为`docker.xlab.app/ttttmr/wechat2rss:latest`
> 完整配置和说明见[参数配置](config)

启动服务

```shell
docker compose up -d
```

Run `docker compose ps`. With the template's default port mapping, open `http://localhost:8080` in a browser on the Docker host. From another machine, use the host address and published port configured for your deployment. If the page does not open, check `docker compose logs --tail 100 wechat2rss` on the host. The logs contain the management token; redact it before sharing them.

部署完成后，继续[登录和使用](guide)

### 升级

```shell
docker compose pull
docker compose up -d
```

### 迁移

Follow the [migration steps in the FAQ](./qa#服务迁移) to stop the source instance, copy the deployment directory including its data, and start the destination instance.

## Railway部署

点击一键部署，**包含自动升级更新**

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/KIQWgJ?referralCode=t4q678&utm_medium=integration&utm_source=template&utm_campaign=generic)

配置页填写邮箱和激活码等配置

一段时间部署完成后，rss服务会自动分配一个`xxx.railway.app`的域名，打开就可以使用了

> [!TIP] Railway计费说明
> https://railway.app/pricing

部署完成后，继续[登录和使用](guide)

### 查看日志

1. 在`Deployments`中点`View Logs`
2. 服务日志在`Deploy Logs`页面中

### 升级

会自动升级，也可以手动升级

在`Settings-Source-Upstream Repo`中点`Check for updates`

## Sealos部署

### 注册并登录 Sealos

注册地址 [https://cloud.sealos.run](https://cloud.sealos.run/?uid=Gkr1H6rWou)

可以用任意区域，国内国外都可以，但注意价格不同

### 部署

在主页中找到`应用商店`，搜索`Wechat2RSS`

填写邮箱和激活码等配置后点击部署

部署完成后，继续[登录和使用](guide)

### 查看日志

1. 在`应用管理`中找到并进入`详情`页
2. 在`Pod 列表`中`操作`列中有一个`日志`按钮，点击即可

### 升级

在`应用管理`中点`变更`，无需修改直接变更即可

### 计费说明

目前模板配置是0.5核，512M内存，1G存储

测试最低0.2核，加载登录二维码有时会卡，其他应该还好

以目前最便宜的北京A区为例，粗略计算

- 存储+端口基础费用 5/月
- 0.5核=6/月 0.2=2.5/月
- 512M 3/月

网络费用另算，基础开销在11-15元/月

> [!TIP]
> 计费价格可能有变动，以官网费用中心计价为准

### 补充说明

> 此处说明有时效性，更新于2025.3.19

1. 可能会出现容器一直创建中，需要等待或更换其他部署区域
2. 可能会出现加载微信二维码报错，如果一直报错，找sealos工单，或者更换其他部署区域
3. 可能会出现部分文章没有全文，由于sealos容器共享出口IP，IP容易被微信封禁导致，可以更换其他部署区域（如腾讯云机房）

## Zeabur部署

> [!TIP] 需要至少开通 Developer Plan，计费说明
> https://zeabur.com/pricing

点击一键部署，包含自动升级更新

[![Deploy on Zeabur](https://zeabur.com/button.svg)](https://zeabur.com/templates/OTAL86?referralCode=ttttmr)

配置页填入邮箱和激活码等配置

> [!TIP]
> 完整配置和说明见[参数配置](config)

一段时间部署完成后，rss服务会自动分配一个`xxx.zeabur.app`的域名，打开就可以使用了

部署完成后，继续[登录和使用](guide)

### 升级

