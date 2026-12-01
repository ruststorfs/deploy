# RustStorFS Kubernetes CSI, Helm & Observability Kit

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-0ea5e9?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/version-v1.3.0-f97316?style=flat-square)](https://github.com/ruststorfs/ruststorfs)
[![Website](https://img.shields.io/badge/website-ruststorfs.com-10b981?style=flat-square)](https://ruststorfs.com)
[![Validate Configs](https://github.com/ruststorfs/deploy/actions/workflows/validate.yml/badge.svg)](https://github.com/ruststorfs/deploy/actions/workflows/validate.yml)

Production deployment manifests, Kubernetes CSI Helm Chart (`ReadWriteMany` — RWX), Prometheus alert rules, and Grafana Multi-Tenancy Dashboard for **[RustStorFS](https://ruststorfs.com)** (`v1.3.0`).

---

## What's Included

### 1. Kubernetes CSI Helm Chart (`helm/ruststorfs-csi/`)
Deploy the RustStorFS CSI Controller and Node DaemonSet (`RWX`, dynamic volume provisioning, CoW snapshots, online expansion):

```bash
helm install ruststorfs-csi ./helm/ruststorfs-csi \
  --namespace kube-system \
  --set mdsAddr="203.0.113.11:9000"
```

### 2. Kubernetes Sample Manifests (`kubernetes/`)
- `csi-rbac.yaml`, `csi-driver.yaml`, `csi-controller.yaml`, `csi-node.yaml`, `storageclass.yaml`
- `sample-pvc.yaml` — Standard `ReadWriteMany` (RWX) PersistentVolumeClaim
- `sample-pytorch-ddp.yaml` — Multi-Pod distributed PyTorch DDP AI training job sharing a single RWX dataset & checkpoint volume
- `sample-multitenancy.yaml` — Namespace-isolated multi-tenant StorageClass & quota examples

### 3. Prometheus Alerting & Grafana Dashboard (`prometheus/` & `grafana/`)
- [`prometheus/alerts/tenant_alerts.rules.yml`](prometheus/alerts/tenant_alerts.rules.yml): Automated tenant capacity (`> 80%`, `> 90%`), inode exhaustion (`> 85%`), and tenant suspension alerts.
- [`grafana/dashboards/ruststorfs-multi-tenancy-overview.json`](grafana/dashboards/ruststorfs-multi-tenancy-overview.json): Pre-built Grafana dashboard tracking per-tenant and per-volume capacity, inode counts, and health status.

---

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
