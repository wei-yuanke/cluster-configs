# Home Lab Kubernetes Cluster Configs

本仓库是使用 [FluxCD](https://fluxcd.io/) 管理的家庭实验室 Kubernetes 集群 GitOps 配置。

## 项目概述

- **管理方式**: GitOps (FluxCD)
- **同步频率**: 每 2 分钟自动同步
- **硬件环境**: 异构节点（新旧硬件混合）
- **特殊适配**: 部分老节点 CPU 不支持 v2 微指令，需使用自定义 Calico 镜像
- **仓库地址**: 推送双远端（GitHub `git@github.com:wei-yuanke/cluster-configs.git` + Gitee `https://gitee.com/weiyuanke/cluster-configs.git`）；集群 FluxCD 从 Gitee 拉取

## 架构

### 目录结构

```
.
├── charts/                        # 本地 Helm Chart 包 (.tgz) 和 FluxCD 控制器 YAML
│   ├── *.tgz                      # 预下载的 Helm Chart 包
│   └── *.yaml                     # FluxCD 控制器部署清单
└── clusters/myhome/
    ├── apps/
    │   ├── kustomization.yaml     # 应用总开关（注释/取消注释启用/禁用）
    │   └── cluster-configs-repo.yaml  # Git 仓库源配置
    └── [应用名]/                  # 各应用的 HelmRelease 和资源定义
        ├── all.yaml               # 统一部署文件
        └── kustomization.yaml     # 应用级聚合
```

### GitOps 工作流

```
开发者推送配置 → main 分支 → FluxCD 拉取 → 自动同步集群状态
```

1. 修改配置并推送到 `main` 分支
2. FluxCD 每 2 分钟自动拉取并同步
3. 集群状态自动与仓库保持一致

## Helm Chart 部署模式

### 1. 本地 Chart 包（推荐）

Chart 存储在 `charts/` 目录，通过相对路径引用：

```yaml
spec:
  chart:
    spec:
      chart: ./charts/chart-name-version.tgz
      sourceRef:
        kind: GitRepository
        name: cluster-configs-repo
```

### 2. 远程 Helm 仓库

从外部 Helm 仓库引用：

```yaml
spec:
  chart:
    spec:
      chart: chart-name
      version: "x.y.z"
      sourceRef:
        kind: HelmRepository
        name: repo-name
```

### 3. 外部 Git 仓库

从其他 Git 仓库获取 Chart：

```yaml
spec:
  chart:
    spec:
      chart: ./path/to/chart
      sourceRef:
        kind: GitRepository
        name: external-repo
```

## 已部署应用

### 核心基础设施

| 应用 | 用途 | 状态 |
|------|------|------|
| [cert-manager](./clusters/myhome/apps/cert-manager/) | TLS 证书自动管理 | ✅ |
| [metallb](./clusters/myhome/apps/metallb/) | LoadBalancer 服务暴露 | ✅ |
| [nginx-ingress](./clusters/myhome/apps/nginx-ingress/) | Ingress 控制器 | ❌ |
| [rook-ceph](./clusters/myhome/apps/rook/) | Ceph 分布式存储 | ✅ |
| [hami](./clusters/myhome/apps/hami/) | GPU 设备调度与虚拟化 | ❌ |

### 平台与中间件

| 应用 | 用途 | 状态 |
|------|------|------|
| [cnpg](./clusters/myhome/apps/cnpg/) | PostgreSQL 运算符 | ✅ |
| [hermes-agent](./clusters/myhome/apps/hermes-agent/) | Hermes Agent | ✅ |
| [prometheus-community](./clusters/myhome/apps/prometheus-community/) | Prometheus 生态组件 | ✅ |
| [ubuntu-server](./clusters/myhome/apps/ubuntu-server/) | Ubuntu 服务器 | ✅ |

### AI/LLM 服务

| 应用 | 用途 | 状态 |
|------|------|------|
| [open-webui](./clusters/myhome/apps/open-webui/) | LLM Web 界面 | ❌ |
| [voidllm](./clusters/myhome/apps/voidllm/) | LLM 代理网关 | ❌ |

### 应用服务

| 应用 | 用途 | 状态 |
|------|------|------|
| [dashy](./clusters/myhome/apps/dashy/) | 导航仪表板 | ✅ |
| [filebrowser](./clusters/myhome/apps/filebrowser/) | Web 文件管理器 | ❌ |
| [immich](./clusters/myhome/apps/immich/) | 照片/视频管理 | ✅ |
| [myserver](./clusters/myhome/apps/myserver/) | 个人服务 | ✅ |
| [n8n](./clusters/myhome/apps/n8n/) | 工作流自动化工具 | ❌ |
| [nexusgate](./clusters/myhome/apps/nexusgate/) | Nexus 网关服务 | ✅ |
| [searxng](./clusters/myhome/apps/searxng/) | 隐私搜索引擎 | ❌ |
| [ttyd](./clusters/myhome/apps/ttyd/) | Web 终端 | ❌ |

### 网络与访问

| 应用 | 用途 | 状态 |
|------|------|------|
| [tailscale](./clusters/myhome/apps/tailscale/) | VPN 组网 | ❌ |
| [twingate](./clusters/myhome/apps/twingate/) | 零信任网络访问 | ✅ |
| [samba](./clusters/myhome/apps/samba/) | SMB 文件共享 | ✅ |

### 已禁用/待部署应用

以下应用已配置但当前禁用（在 `kustomization.yaml` 中注释）：

`agent-hub` · `apisix` · `cloudshell` · `dify` · `docker-registry` · `filebrowser` · `fluid` · `gatekeeper` · `hami` · `hindsight` · `jupyterhub` · `kagent` · `kube-stack` · `kubeflow` · `kubesphere` · `kuboard` · `litellm` · `metrics-server` · `n8n` · `nginx` · `nginx-ingress` · `ollama-gateway` · `open-webui` · `openkruise` · `openproject` · `opencost` · `plane` · `ragflow` · `rocm-operator` · `searxng` · `tailscale` · `tetragon` · `ttyd` · `voidllm`

## 常用命令

### 下载 Helm Chart 到本地

```bash
helm pull repo/chart-name --version X.Y.Z -d charts/
# 示例
helm pull jetstack/cert-manager --version v1.15.1 -d charts/
```

### 验证 Chart 完整性

```bash
file charts/chart-name-version.tgz
tar -tzf charts/chart-name-version.tgz | head -5
```

### 强制同步

```bash
# 触发 Flux 立即同步
flux reconcile source git flux/cluster-configs-repo

# 查看同步状态
flux get sources git
flux get hr --all-namespaces
```

### 启用/禁用应用

编辑 `clusters/myhome/apps/kustomization.yaml`，注释或取消注释对应条目：

```yaml
resources:
  - app-name      # 启用
  #- app-name     # 禁用
```

## 特殊说明

### Calico 兼容性问题

部分老节点 CPU 不支持 v2 微指令，无法运行标准 `calico-node` 镜像。需要使用重新编译的自定义镜像。

### 镜像代理

部分应用配置使用 `docker.m.daocloud.io/` 作为镜像仓库代理，以加速国内访问。

## 存储配置

- **Rook/Ceph**: 提供 `rook-ceph-block` (RBD) 和 `rook-cephfs` (CephFS) 两种 StorageClass
- **MetalLB**: 配置 LoadBalancer IP 池用于服务暴露
- **Samba**: 提供 SMB/CIFS 文件共享服务