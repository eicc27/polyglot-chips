# Alibaba Cloud (`aliyun`) Web Chip Suite

12 hot-swappable YAML Web Chip plugins modeled on Alibaba Cloud's **XConsole / Fusion Design (`@alicloud/console-components`)** visual system — crisp `#F7F8FA` / `#1C202B` console chrome, `#0070CC` enterprise action blue, `#FF6A00` Aliyun brand orange, sharp `3px–6px` Fusion corners, and product-coded `3px` accent rails — supporting both domestic (`*.aliyun.com`) and global (`*.alibabacloud.com`) consoles.

## Included Cards

| Plugin File | Target Domains (`.aliyun.com` + `.alibabacloud.com`) | Priority | Accent Identity | Verified Deep-Link & Agent Interactions |
| :--- | :--- | :---: | :--- | :--- |
| `aliyun-sls.yaml` | `sls.console.*`, `sls4service.console.*` | 96 | Telemetry Cyan (`#0089A7`) | **Dashboards** (`/lognext/project/{proj}/dashboard`), **Alerts** (`/alert`), **Error SQL**, **Analyze Logs** |
| `aliyun-arms.yaml` | `arms.console.*`, `trace.console.*` | 96 | Observability Indigo (`#5B5BD6`) | **Alert Events** (`/#/alarm/alert`), **APM Apps** (`/next#/apmApp/{region}/appList`), **Diagnose Trace** |
| `aliyun-rocketmq.yaml` | `rocketmq.console.*`, `ons.console.*` | 96 | Messaging Teal (`#00897B`) | **Topics** (`/instance/{region}/{id}/topics`), **Groups** (`/groups`), **Triage Lag / DLQ** |
| `aliyun-polardb.yaml` | `polardb.console.*` | 96 | Polar Blue (`#0064C8`) + Left Rail | **DMS SQL** (`dms.aliyun.com`), **Copy CLI** (`DescribeDBClusterAttribute`), **Audit SQL & Locks** |
| `aliyun-rds.yaml` | `rdsnext.console.*`, `rds.console.*` | 96 | Slate Blue (`#2B5B84`) + Left Rail | **DMS SQL**, **Copy CLI** (`DescribeDBInstanceAttribute`), **Slow SQL Audit** |
| `aliyun-redis.yaml` | `kvstore.console.*`, `tair.console.*` | 96 | Tair Crimson (`#C9342C`) + Left Rail | **Region List** (`/Redis/instance/{region}`), **Copy CLI** (`DescribeInstanceAttribute`), **Hot Keys & Mem** |
| `aliyun-ecs.yaml` | `ecs.console.*` | 96 | Aliyun Orange (`#FF6A00`) | **Region List** (`/server/region/{regionId}`), **Copy CLI** (`DescribeInstances`), **Troubleshoot Host** |
| `aliyun-oss.yaml` | `oss.console.*` | 96 | Storage Ochre (`#D48806`) | **Objects** (`/bucket/{oss-region}/{bucket}/object`), **CORS & Security** (`/data-security/cors`), **Copy `ossutil`**, **Audit Policy** |
| `aliyun-ack.yaml` | `cs.console.*` | 96 | Kubernetes Blue (`#1668DC`) | **Clusters** (`/#/k8s/cluster/list`), **Copy `kubectl`**, **Debug Cluster** |
| `aliyun-fc.yaml` | `fcnext.console.*`, `fc.console.*` | 96 | Serverless Violet (`#722ED1`) | **Functions** (`/{region}/functions`), **FC Docs**, **Debug Function** |
| `aliyun-docs.yaml` | `help.aliyun.com`, `alibabacloud.com/help` | 95 | Aliyun Orange (`#FF6A00`) + Serif Editorial Card | **Summarize Doc**, **Terraform / CLI**, **Copy MD** (supports `/zh/`, `/document_detail/{id}.html`, `/help/en/`) |
| `aliyun-console.yaml` | `*.console.aliyun.com`, `*.console.alibabacloud.com` | 82 | Aliyun Orange Outlined (Fallback) | **Ask Agent**, **Aliyun Docs**, **Copy Link** (catches RAM, KMS, VPC, SLB, ACR, MSE, DMS, Billing, etc.) |

## Install in Batch
In Polyglot: **Settings → Web Chips → Hot-Swappable Style Plugins → Import Suite** → select `suites/aliyun`.

All 12 plugins appear under one collapsible **Alibaba Cloud (Aliyun)** suite group with a single batch on/off switch and batch delete, plus expand-to-customize per service.
