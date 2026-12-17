# 上游更新追踪说明

本仓库源自 [`garylab/dnmp`](https://github.com/garylab/dnmp)，现作为独立单主分支（`main`）维护，不再直接合并上游分支。

上次已审阅的上游提交记录在 [`.upstream-sync`](./.upstream-sync)。

## 日常两步查看上游更新

任何时候想看上游有没有新改动，执行以下两步（新电脑首次运行会自动配置只读 `upstream`，禁止误推）：

```bash
# 1. 确保只读 upstream 已配置并拉取最新上游
git remote get-url upstream >/dev/null 2>&1 || (git remote add upstream https://github.com/garylab/dnmp.git && git remote set-url --push upstream DISABLE)
git fetch upstream master

# 2. 查看上次审阅之后的新增提交
git log --oneline "$(cat .upstream-sync)..upstream/master"
```

## 查看差异与按需采纳

查看具体文件变动或某个提交：

```bash
git diff --stat "$(cat .upstream-sync)..upstream/master"
git show <commit-sha>
```

只把需要的上游文件摘取到当前分支：

```bash
git checkout upstream/master -- <文件路径>
```

## 更新审阅基线

无论是否采纳新改动，审阅完后把基线推进到最新，避免下次重复看：

```bash
git rev-parse upstream/master > .upstream-sync
git add .upstream-sync && git commit -m "chore: 更新上游审阅基线"
```

## 注意事项（勿直接覆盖）

以下为本仓库核心定制，不要直接用 `upstream/master` 覆盖：

- `services/php82/Dockerfile`、`services/php83/Dockerfile`（Alpine 架构，含 `wkhtmltopdf`、`libreoffice`、`mysql-client`、中文字体与 UID 1000）
- `services/nginx/Dockerfile`（支持参数化版本与 `certbot`）
- `services/php74/extensions/install.sh`（保留 PHP 7.3/7.4 的 `xdebug` 版本判断；`services/php73` 不升级 `mongodb-1.20.1`）
- `docker-compose.11ze.yml`、`env.11ze`、`zshrc.alias.11ze`、`crontabs/`、`fonts/`、`services/mysql8/`、`services/redis6/`、`services/redis7/`
- `install-php-extensions` 建议直接从官方 Release（`https://github.com/mlocati/docker-php-extension-installer/releases/latest/download/install-php-extensions`）更新，避免上游 `master` 源码触发警告与 sleep

## 日常重建与多机同步备忘

### 多台电脑同步

拉取更新后，如 `docker-compose.11ze.yml` 或 `env.11ze` 有变化，记得对比并同步到本地被 `.gitignore` 忽略的实际运行文件：

```bash
git pull
diff -u docker-compose.yml docker-compose.11ze.yml
diff -u .env env.11ze
```

### 安全重建 PHP 镜像（含备份、回滚与清理）

`build` 失败不会覆盖现有镜像；建议先备份旧镜像再重建，验证通过后再清理：

```bash
# 1. 备份并重建（以 php73 php74 php82 为例，也可只填单个服务名）
for s in php73 php74 php82; do docker tag "dnmp-${s}:latest" "dnmp-${s}:bak"; done
docker compose build php73 php74 php82 && docker compose up -d --remove-orphans php73 php74 php82

# 2. 验证版本与脚本
docker compose ps
for s in php73 php74 php82; do echo "=== ${s} ==="; docker exec "${s}" php -v | head -n 1; docker exec "${s}" install-php-extensions | head -n 1; done

# 3. 确认站点正常后清理备份与构建缓存
docker rmi dnmp-php73:bak dnmp-php74:bak dnmp-php82:bak && docker builder prune -f

# 如需回滚到旧镜像
# for s in php73 php74 php82; do docker tag "dnmp-${s}:bak" "dnmp-${s}:latest"; done && docker compose up -d --no-build php73 php74 php82
```
