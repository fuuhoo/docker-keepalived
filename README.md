# Docker Keepalived 高可用虚拟 IP

使用 Docker + Keepalived 实现虚拟 IP（VIP）自动漂移/切换。

## 目录结构

```text
.
├── config/                 # Docker 镜像构建相关文件
│   ├── dockerfile
│   ├── docker-entrypoint.sh
│   ├── keepalived-setup.sh
│   ├── keepalived-clean.sh
│   ├── keepalived-notify.sh
│   └── keepalived.tmpl
├── docker-compose.yml      # 服务定义，从 .env 读取变量
├── .env.example            # 环境变量模板
├── .env.node-a             # 节点 A 配置（MASTER）
├── .env.node-b             # 节点 B 配置（BACKUP）
├── .env.node-c             # 节点 C 配置（BACKUP）
└── deploy.sh               # 一键部署脚本
```

## 快速开始

### 1. 确认本机网卡名称

把 `.env.*` 文件里的 `KEEPALIVED_BIND_INTERFACE` 改成实际网卡，例如 `eth0`、`ens33`。

```bash
ip addr
```

### 2. 修改 IP 地址

根据你的实际网络，修改 `.env.node-a`、`.env.node-b`、`.env.node-c` 中的：

- `KEEPALIVED_NODE_IPS`：本机真实 IP
- `KEEPALIVED_PEER_IPS`：其他 Keepalived 节点 IP，**不要包含本机**
- `KEEPALIVED_VIRTUAL_IPS`：要漂移的虚拟 IP

### 3. 每个节点上部署

**节点 A：**

```bash
./deploy.sh node-a
```

或者手动：

```bash
docker-compose --env-file .env.node-a up -d --build
```

**节点 B：**

```bash
./deploy.sh node-b
```

**节点 C：**

```bash
./deploy.sh node-c
```

### 4. 查看状态

```bash
# 查看日志
docker logs -f keepalived

# 在 MASTER 节点上查看虚拟 IP
ip addr show eth0
```

如果一切正常，你会在 MASTER 节点的网卡上看到 `172.17.4.165/24` 这个虚拟 IP。

## 角色与优先级建议

| 节点 | state   | priority | 说明                     |
|------|---------|----------|--------------------------|
| A    | MASTER  | 100      | 默认承载 VIP             |
| B    | BACKUP  | 90       | A 故障时接管             |
| C    | BACKUP  | 80       | A、B 都故障时接管        |

优先级数字越大，成为 MASTER 的概率越高。

## 测试 VIP 漂移

在 MASTER 节点上停止 keepalived 容器：

```bash
docker stop keepalived
```

稍等几秒，在 BACKUP 节点上执行：

```bash
ip addr show eth0
```

你应该能看到虚拟 IP 已经漂移到 BACKUP 节点上。

## 常见问题

### 1. 同一个局域网有多个 Keepalived 组

如果局域网内还有其他 Keepalived 集群，请确保：

- 每组的 `KEEPALIVED_ROUTER_ID` 不同
- 每组的 `KEEPALIVED_AUTH_PASS` 不同
- 每组的 `KEEPALIVED_VIRTUAL_IPS` 不冲突

### 2. 防火墙问题

VRRP 使用 IP 协议号 `112`，确保防火墙允许：

```bash
iptables -A INPUT -p vrrp -j ACCEPT
```

### 3. network_mode: host

本项目使用 `network_mode: host`，容器直接使用宿主机网络栈。这是 VRRP 和 VIP 漂移必须的，不能改成 bridge 模式。

## 参考

- [Keepalived 官方文档](https://www.keepalived.org/documentation.html)
