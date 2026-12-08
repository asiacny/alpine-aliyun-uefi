# Alpine Aliyun UEFI Image (1G, 无 cloud-init)

本项目通过 GitHub Actions 自动基于 Alpine Linux 官方最新稳定版 UEFI Cloud Image 构建适用于阿里云 ECS 的精简 **1G 纯 UEFI（GPT）** `qcow2` 镜像，并自动发布到 Releases。

## 默认登录信息

- **用户名**：`root`
- **默认密码**：`Abc123.`（可在仓库 Secrets 中配置 `ROOT_PASSWORD` 覆盖默认值）
- **SSH 登录**：已默认开启 `root` 密码登录（首次开机自动生成 SSH 主机密钥），**建议首次登录后立即修改密码或改用 SSH 密钥登录**。

## 镜像特性

- **1G 紧凑纯 UEFI 分区**：`40M` FAT32 EFI（`/boot`）+ 约 `982M` 4K 块 ext4 根分区（`/`，0% 保留空间、8M 日志），保留原镜像引导标识，内置 `cloud-utils-growpart` 与 `e2fsprogs-extra` 便于导入后扩容。
- **无 cloud-init**：移除 `cloud-init` 与 `tiny-cloud`，直接通过 OpenRC 管理 `eth0` DHCP 自动联网与主机名（`alpine`）。
- **阿里云与国内环境优化**：
  - APK 软件源切换为阿里云镜像源（`mirrors.aliyun.com/alpine`）并启用 `community` 仓库。
  - NTP 时间同步服务（`chrony`）配置为 `ntp.aliyun.com`。
  - 默认时区为 `Asia/Hong_Kong`。
- **预装软件包**：`openssh`、`sudo`、`chrony`、`e2fsprogs-extra`、`cloud-utils-growpart`。

## 使用方式

1. 前往本仓库 **Releases** 页面下载最新的 `alpine-*-uefi-aliyun-1g-*.qcow2` 镜像文件（按推送时间命名，如 `20261208-170000`）。
2. 上传至阿里云 OSS 并导入自定义镜像（启动模式选择 **UEFI**）。
3. 如需手动重新构建最新 Alpine 版本镜像，可在 **Actions** 页面手动触发 `Build Alpine Aliyun UEFI Image (1G, No cloud-init)` 工作流。
