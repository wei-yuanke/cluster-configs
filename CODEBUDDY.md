# CODEBUDDY.md This file provides guidance to CodeBuddy when working with code in this repository.

## Project Overview

This is a GitOps configuration repository for a home lab Kubernetes cluster using FluxCD for declarative cluster state management. The cluster includes heterogeneous hardware (old and new nodes), requiring custom Calico builds for CPU compatibility.

## Architecture

### Directory Structure

- `charts/` - Local cached Helm chart packages (.tgz) and FluxCD controller manifests
- `clusters/myhome/apps/` - Application deployment manifests organized by component
  - Each app directory contains `HelmRelease`, `Namespace`, and supporting resources
  - `kustomization.yaml` - Controls which apps are deployed (enable/disable by commenting)
  - `cluster-configs-repo.yaml` - GitRepository pointing to this repo for sync
  - `helm-repo.yaml` - HelmRepository definitions for remote charts

### GitOps Workflow

FluxCD syncs from the `main` branch every 2 minutes via SSH (using `my-app-git-ssh` secret). When you push changes to this repository, Flux automatically reconciles the cluster to match.

### Helm Chart Deployment Patterns

There are three patterns for deploying Helm charts in this repository:

1. **Local .tgz packages** (preferred for stability):
   - Chart stored in `charts/` directory
   - `HelmRelease.spec.chart.spec.chart: ./charts/chart-version.tgz`
   - `sourceRef.kind: GitRepository` pointing to `cluster-configs-repo`
   - Example: `opencost/all.yaml`

2. **Remote HelmRepository**:
   - Chart referenced from external Helm repo
   - `HelmRelease.spec.chart.spec.chart: chart-name` + `version`
   - `sourceRef.kind: HelmRepository` defined in `helm-repo.yaml`
   - Example: `cert-manager/repo.yaml` uses `jetstack` repo

3. **External GitRepository**:
   - Chart from separate Git repo
   - `sourceRef.kind: GitRepository` pointing to external repo
   - Example: `kube-stack/kube-stack-charts.yaml`

### App Directory Organization

Each app directory typically contains:
- Single YAML file with `HelmRelease`, `Namespace`, and additional K8s resources (Services, ServiceMonitors)
- OR separate files for repo/release definitions (e.g., `rook/` has `repo.yaml` and `cluster-config.yaml`)
- When using local .tgz, reference path is relative to repo root: `./charts/chart-name-version.tgz`

## Common Commands

**Download Helm chart to local charts directory:**
```bash
helm pull repo/chart-name --version X.Y.Z -d charts/
# Example: helm pull jetstack/cert-manager --version v1.15.1 -d charts/
```

**Verify downloaded chart is valid:**
```bash
file charts/chart-name-version.tgz  # Should show gzip compressed data
tar -tzf charts/chart-name-version.tgz | head -5  # List chart contents
```

**Apply changes to cluster:**
```bash
git push  # FluxCD syncs automatically every 2 minutes
# Force immediate sync (if Flux CLI is available):
flux reconcile source git flux/cluster-configs-repo
```

**Toggle app deployment:**
Edit `clusters/myhome/apps/kustomization.yaml` - comment/uncomment app entries under `resources:` section.

**Check Flux sync status:**
```bash
flux get sources git
flux get hr --all-namespaces
```

## Key Notes

- Old cluster nodes cannot run standard calico-node (CPU lacks v2 microinstructions) - requires custom built image
- `docker.m.daocloud.io/` is used as image registry proxy for some applications
- MetalLB provides LoadBalancer services; cluster IP pools are configured in metallb config
- Rook/Ceph provides distributed storage (RBD and CephFS storage classes available)
- Prometheus stack deployed to `monitor` namespace, service: `prom-kube-prometheus-stack-prometheus`
