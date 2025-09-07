# proxmox-cluster-ceph

Home lab Proxmox cluster and Ceph (Quincy) storage project with GPU passthrough and 25GbE fabric.

## Overview

This repository contains notes, configurations, and scripts for deploying and managing a small Proxmox cluster backed by a Ceph Quincy storage cluster. The setup includes multiple nodes with GPU passthrough, 25 GbE Mellanox networking, and ZFS pools for local storage. It is designed to simulate an enterprise virtualization environment for testing and learning purposes.

## Features

- **Proxmox VE cluster:** Configuration examples for clustering nodes, setting up corosync, and managing virtual machines and containers.
- **Ceph Quincy storage:** Steps for deploying a Ceph storage cluster with multiple OSDs, monitors, and managers; includes tuning for performance and reliability.
- **GPU passthrough:** Guidance on enabling GPU passthrough (e.g., Intel ARC A380) for virtual machines to utilize hardware acceleration.
- **High-speed networking:** Configurations for 25GbE Mellanox NICs, bonding, and VLANs to ensure low-latency storage replication and VM traffic.
- **Monitoring & maintenance:** Notes on monitoring cluster health, performing upgrades, and handling failures.

Use this project as a template for building your own Proxmox + Ceph lab environment.
