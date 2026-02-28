# Docker 服务运维指南

从传统部署迁移到 Docker 后，服务管理方式发生了变化。本指南帮助你快速掌握 Docker 环境下的日志查看和服务管理。

## 📋 目录
- [查看服务状态](#查看服务状态)
- [查看日志](#查看日志)
- [进入容器调试](#进入容器调试)
- [多机器部署](#多机器部署)
- [常用运维命令](#常用运维命令)
- [监控和告警](#监控和告警)

---

## 查看服务状态

### 1. 查看所有服务状态
```bash
# 在项目目录下执行
docker compose ps

# 或使用更详细的命令
docker compose ps -a
```

**输出示例：**
```
NAME                STATUS              PORTS
backend-1           Up 2 hours         0.0.0.0:8000->8000/tcp
db-1                Up 2 hours (healthy) 0.0.0.0:5432->5432/tcp
frontend-1          Up 2 hours         0.0.0.0:3000->3000/tcp
```

### 2. 查看特定服务状态
```bash
docker compose ps backend
```

### 3. 查看容器详细信息
```bash
# 查看容器详细配置
docker compose inspect backend

# 查看容器资源占用（CPU、内存）
docker stats

# 查看特定容器的资源占用
docker stats backend-1
```

### 4. 检查服务健康状态
```bash
# 查看 backend 健康检查状态
docker inspect --format='{{.State.Health.Status}}' $(docker compose ps -q backend)
```

---

## 查看日志

### 1. 实时查看日志（类似 tail -f）
```bash
# 查看 backend 服务日志（实时滚动）
docker compose logs -f backend

# 查看所有服务日志
docker compose logs -f

# 查看多个服务日志
docker compose logs -f backend db
```

### 2. 查看历史日志
```bash
# 查看最近 100 行日志
docker compose logs --tail=100 backend

# 查看最近 10 分钟的日志
docker compose logs --since 10m backend

# 查看特定时间段的日志
docker compose logs --since 2024-01-01T00:00:00 --until 2024-01-02T00:00:00 backend
```

### 3. 查看日志并搜索关键词
```bash
# 查看 backend 日志并过滤错误
docker compose logs backend | grep -i error

# 查看包含特定关键词的日志
docker compose logs backend | grep "user_id"

# 实时查看并过滤
docker compose logs -f backend | grep -i "exception\|error"
```

### 4. 导出日志到文件
```bash
# 导出 backend 最近的日志
docker compose logs backend > backend_logs_$(date +%Y%m%d_%H%M%S).log

# 导出所有服务日志
docker compose logs > all_services_logs_$(date +%Y%m%d_%H%M%S).log
```

### 5. 查看容器标准输出/错误
```bash
# 直接使用容器 ID 或名称
docker logs -f backend-1

# 只看错误输出
docker logs backend-1 2>&1 | grep ERROR
```

---

## 进入容器调试

### 1. 进入容器交互式 Shell
```bash
# 进入 backend 容器
docker compose exec backend bash

# 如果容器内没有 bash，使用 sh
docker compose exec backend sh

# 以 root 用户进入
docker compose exec -u root backend bash
```

### 2. 在容器内执行命令（不进入容器）
```bash
# 查看 Python 版本
docker compose exec backend python --version

# 查看进程
docker compose exec backend ps aux

# 运行 Django/FastAPI 管理命令
docker compose exec backend python manage.py migrate
docker compose exec backend alembic upgrade head

# 查看环境变量
docker compose exec backend env

# 查看日志文件（如果应用写入文件）
docker compose exec backend cat /var/log/app.log
```

### 3. 调试技巧
```bash
# 检查网络连接
docker compose exec backend ping db
docker compose exec backend curl http://localhost:8000/health

# 查看数据库连接
docker compose exec backend psql -h db -U $POSTGRES_USER -d $POSTGRES_DB

# 查看文件内容
docker compose exec backend ls -la /app
docker compose exec backend cat /app/.env
```

---

## 多机器部署

### 对比：传统部署 vs Docker 部署

| 操作 | 传统 Django 部署 | Docker 部署 |
|------|-----------------|------------|
| 查看日志 | `tail -f /var/log/django.log` | `docker compose logs -f backend` |
| 重启服务 | `systemctl restart django` | `docker compose restart backend` |
| 查看进程 | `ps aux \| grep django` | `docker compose ps` |
| 进入环境 | `source venv/bin/activate` | `docker compose exec backend bash` |
| 查看配置 | `cat /etc/django/settings.py` | `docker compose exec backend cat settings.py` |

### 1. 单机部署（当前配置）
```bash
# SSH 到服务器
ssh user@server-ip

# 进入项目目录
cd /path/to/project

# 查看服务状态
docker compose ps

# 查看日志
docker compose logs -f backend
```

### 2. 多机器部署方案

#### 方案 A：每台机器独立部署
每台服务器都运行完整的 Docker Compose 栈：

```bash
# 在每台机器上分别执行
ssh user@server1
cd /path/to/project && docker compose logs -f backend

ssh user@server2
cd /path/to/project && docker compose logs -f backend
```

**管理脚本示例：**
```bash
#!/bin/bash
# check_all_servers.sh

SERVERS=("server1.example.com" "server2.example.com" "server3.example.com")

for server in "${SERVERS[@]}"; do
    echo "=== Checking $server ==="
    ssh user@$server "cd /path/to/project && docker compose ps"
    echo ""
done
```

#### 方案 B：使用 Docker Swarm 集群
在多台机器上建立 Docker Swarm 集群：

```bash
# 在管理节点查看所有服务
docker service ls

# 查看服务在哪些节点运行
docker service ps backend

# 查看服务日志（汇总所有节点）
docker service logs -f backend

# 扩展服务到多个副本
docker service scale backend=3
```

#### 方案 C：使用 Kubernetes
```bash
# 查看 Pod 状态
kubectl get pods -l app=backend

# 查看日志
kubectl logs -f deployment/backend

# 查看所有副本的日志
kubectl logs -f -l app=backend --all-containers=true

# 进入容器
kubectl exec -it backend-pod-xxx -- bash
```

### 3. 集中式日志管理

对于多机器部署，建议使用集中式日志方案：

#### 使用 ELK Stack (Elasticsearch + Logstash + Kibana)

**更新 compose.yml 添加日志驱动：**
```yaml
services:
  backend:
    # ... 其他配置
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    # 或使用 syslog
    # logging:
    #   driver: "syslog"
    #   options:
    #     syslog-address: "tcp://logstash:5000"
```

#### 使用 Loki + Grafana

创建 `docker-compose.logging.yml`：
```yaml
services:
  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    command: -config.file=/etc/loki/local-config.yaml

  promtail:
    image: grafana/promtail:latest
    volumes:
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/log:/var/log
    command: -config.file=/etc/promtail/config.yml

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
```

然后所有机器的日志都会汇总到 Grafana 中查看。

---

## 常用运维命令

### 服务管理
```bash
# 启动服务
docker compose up -d

# 停止服务
docker compose stop

# 重启特定服务
docker compose restart backend

# 重新构建并启动
docker compose up -d --build

# 停止并删除容器
docker compose down

# 停止并删除容器、网络、卷
docker compose down -v
```

### 更新部署
```bash
# 拉取最新镜像
docker compose pull

# 重新创建容器（使用新镜像）
docker compose up -d --force-recreate

# 滚动更新（零停机）
docker compose up -d --no-deps --build backend
```

### 资源清理
```bash
# 查看磁盘占用
docker system df

# 清理未使用的镜像、容器、网络
docker system prune -a

# 清理未使用的卷
docker volume prune

# 查看并删除旧镜像
docker images | grep backend
docker rmi image-id
```

---

## 监控和告警

### 1. 快速健康检查脚本
```bash
#!/bin/bash
# health_check.sh

echo "=== Docker Compose 服务状态 ==="
docker compose ps

echo -e "\n=== Backend 健康检查 ==="
curl -f http://localhost:8000/api/v1/utils/health-check/ || echo "Backend 健康检查失败"

echo -e "\n=== 数据库健康检查 ==="
docker compose exec db pg_isready -U $POSTGRES_USER || echo "数据库检查失败"

echo -e "\n=== 最近的错误日志 ==="
docker compose logs --tail=20 backend | grep -i "error\|exception" || echo "未发现错误"
```

### 2. 监控容器资源
```bash
# 实时监控资源占用
docker stats --no-stream

# 检查容器是否重启过
docker compose ps -a | grep "Restarting"

# 查看容器重启次数
docker inspect --format='{{.RestartCount}}' backend-1
```

### 3. 设置告警（使用 crontab）
```bash
# 编辑 crontab
crontab -e

# 添加每 5 分钟检查一次
*/5 * * * * /path/to/health_check.sh | mail -s "服务健康检查报告" admin@example.com
```

### 4. 集成第三方监控
- **Datadog**: 使用 Datadog Agent 容器
- **Prometheus + Grafana**: 监控容器指标
- **Sentry**: 应用错误追踪（已在配置中集成）

---

## 实用技巧

### 1. 日志持久化
Docker 容器日志默认保存在：
```
/var/lib/docker/containers/<container-id>/<container-id>-json.log
```

如果需要应用日志持久化，建议挂载卷：
```yaml
services:
  backend:
    volumes:
      - ./logs:/app/logs
```

### 2. 快速定位问题
```bash
# 检查容器是否异常退出
docker compose ps -a | grep "Exit"

# 查看容器退出原因
docker inspect --format='{{.State.ExitCode}}: {{.State.Error}}' backend-1

# 查看最近 10 条错误日志
docker compose logs --tail=100 backend | grep -i "error" | tail -10
```

### 3. 性能分析
```bash
# 查看容器内进程
docker compose top backend

# 查看容器变更的文件
docker diff backend-1

# 导出容器文件系统
docker export backend-1 > backend-filesystem.tar
```

---

## 常见问题排查

### 服务无法启动
```bash
# 查看完整错误信息
docker compose up backend

# 检查配置是否正确
docker compose config

# 验证环境变量
docker compose exec backend env | grep POSTGRES
```

### 容器频繁重启
```bash
# 查看最近的日志
docker compose logs --tail=50 backend

# 检查健康检查状态
docker inspect --format='{{json .State.Health}}' backend-1 | jq

# 临时禁用健康检查测试
docker compose up -d --no-deps --scale backend=0
docker compose run --rm backend bash
```

### 日志太多占用磁盘
```bash
# 限制日志大小（在 compose.yml 中添加）
logging:
  driver: "json-file"
  options:
    max-size: "10m"
    max-file: "3"

# 清理现有日志
truncate -s 0 /var/lib/docker/containers/*/*-json.log
```

---

## 总结

**从传统部署迁移到 Docker 的关键变化：**

1. **日志查看**: 从 `tail -f /var/log/app.log` → `docker compose logs -f backend`
2. **服务管理**: 从 `systemctl` → `docker compose`
3. **进入环境**: 从 `source venv/bin/activate` → `docker compose exec backend bash`
4. **多机管理**: 建议使用集中式日志和监控方案
5. **部署更新**: 更简单，只需 pull 新镜像并重启

**推荐工具链：**
- 日志管理: Loki + Grafana 或 ELK
- 监控: Prometheus + Grafana
- 告警: Alertmanager 或 Datadog
- 多机管理: Ansible + Docker Swarm 或 Kubernetes
