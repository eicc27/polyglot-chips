# Alibaba Cloud (`aliyun`) Web Chip Suite

**27 hot-swappable YAML Web Chip plugins** for Alibaba Cloud domestic (`*.aliyun.com`) and international (`*.alibabacloud.com`) consoles and documentation (`help.aliyun.com`) — including a universal priority-80 fallback (`aliyun-console.yaml`) for any uncovered `*.aliyun.com` or `*.alibabacloud.com` page.

## Visual Identity
- **Live Website Favicons (Zero Bundled Proprietary Icons):** By default, Polyglot fetches each site's live favicon at runtime (automatically falling back from console subdomains like `ecs.console.aliyun.com` to `aliyun.com` / `alibabacloud.com`). If you want per-service local icons for personal use, you can optionally place your own SVG files under a local `icons/` folder and reference them with `chip.iconFile`.
- **Console Card Chrome:** Clean `#FFFFFF` / `#F7F8FA` (Light) and `#1B1F27` / `#202530` (Dark) surfaces, `#D7D8D9` / `#313745` hairlines, `2px #FF6A00` accent top bar, `#1366EC` primary action buttons, and crisp `3px–6px` radii.
- **Documentation Card (`help.aliyun.com`):** Clean `#1366EC` left callout rail, `#F2F8FF` `DOCS` tag, and `Copy MD` (`复制 MD 格式`).

## Included Cards (27 Plugins)

### Databases & Data Autonomy (7)
| Plugin File | Target Domains (`.aliyun.com` + `.alibabacloud.com`) | Priority | Key Actions |
| :--- | :--- | :---: | :--- |
| `aliyun-polardb.yaml` | `polardb.console.*` | 96 | **DMS SQL**, **Copy CLI** (`DescribeDBClusterAttribute`), **Audit SQL & Locks** |
| `aliyun-polardbx.yaml` | `polardbx.console.*`, `drds.console.*` | 96 | **DMS SQL**, **DAS Insights**, **Copy CLI** (`DescribeDBInstanceAttribute`), **Analyze Sharding** |
| `aliyun-dms.yaml` | `dms.aliyun.com`, `dms.console.*`, `dms.alibabacloud.com`, `dmslab.aliyun.com` | 96 | **DAS Diagnostics**, **DMS Docs**, **Review SQL / DDL** |
| `aliyun-das.yaml` | `hdm.console.*`, `das.console.*` | 96 | **DMS SQL**, **DAS Docs**, **Slow SQL Triage** |
| `aliyun-dts.yaml` | `dtsnew.console.*`, `dts.console.*` | 96 | **DMS Console**, **DTS Docs**, **Triage Sync Lag** |
| `aliyun-rds.yaml` | `rdsnext.console.*`, `rds.console.*` | 96 | **DMS SQL**, **Copy CLI** (`DescribeDBInstanceAttribute`), **Slow SQL Audit** |
| `aliyun-redis.yaml` | `kvstore.console.*`, `tair.console.*` | 96 | **Region List**, **Copy CLI** (`DescribeInstanceAttribute`), **Hot Keys & Mem** |

### Observability & Messaging (6)
| Plugin File | Target Domains (`.aliyun.com` + `.alibabacloud.com`) | Priority | Key Actions |
| :--- | :--- | :---: | :--- |
| `aliyun-sls.yaml` | `sls.console.*`, `sls4service.console.*` | 96 | **Dashboards**, **Alerts**, **Error SQL**, **Analyze Logs** |
| `aliyun-arms.yaml` | `arms.console.*`, `trace.console.*` | 96 | **Alert Events** (`/#/alarm/alert`), **APM Apps**, **Diagnose Trace** |
| `aliyun-rocketmq.yaml` | `rocketmq.console.*`, `ons.console.*` | 96 | **Topics**, **Groups**, **Triage Lag / DLQ** |
| `aliyun-rocketmq-next.yaml` | `rmqnext.console.*` | 96 | **Dashboard**, **Topics**, **Groups**, **Triage Lag / DLQ** |
| `aliyun-rabbitmq.yaml` | `amqp.console.*`, `rabbitmq.console.*` | 96 | **RabbitMQ Docs**, **Copy CLI**, **Triage Queues / DLX** |
| `aliyun-kafka.yaml` | `kafka.console.*`, `alikafka.console.*` | 96 | **Kafka Docs**, **Triage Consumer Lag** |

### Compute, Containers & Microservices (5)
| Plugin File | Target Domains (`.aliyun.com` + `.alibabacloud.com`) | Priority | Key Actions |
| :--- | :--- | :---: | :--- |
| `aliyun-ecs.yaml` | `ecs.console.*` | 96 | **Region List**, **Copy CLI** (`DescribeInstances`), **Troubleshoot Host** |
| `aliyun-ack.yaml` | `cs.console.*` | 96 | **Clusters** (`/#/k8s/cluster/list`), **Copy `kubectl`**, **Debug Cluster** |
| `aliyun-acr.yaml` | `cr.console.*` | 96 | **Repositories**, **Copy `docker login`**, **Audit Image / Build** |
| `aliyun-fc.yaml` | `fcnext.console.*`, `fc.console.*` | 96 | **Functions**, **FC Docs**, **Debug Function** |
| `aliyun-mse.yaml` | `mse.console.*` | 96 | **MSE Docs**, **Debug Nacos / Gateway** |

### Storage, Networking & Access Control (5)
| Plugin File | Target Domains (`.aliyun.com` + `.alibabacloud.com`) | Priority | Key Actions |
| :--- | :--- | :---: | :--- |
| `aliyun-oss.yaml` | `oss.console.*` | 96 | **Objects**, **CORS & Security**, **Copy `ossutil`**, **Audit Policy** |
| `aliyun-slb.yaml` | `slb.console.*`, `alb.console.*`, `nlb.console.*` | 96 | **Overview**, **SLB Docs**, **Triage 502 / Health** |
| `aliyun-vpc.yaml` | `vpc.console.*` | 96 | **VPC Overview**, **VPC Docs**, **Debug Routing / NAT** |
| `aliyun-cdn.yaml` | `cdn.console.*`, `dcdn.console.*`, `esa.console.*` | 96 | **Copy Purge CLI**, **CDN Docs**, **Debug Cache / TLS** |
| `aliyun-ram.yaml` | `ram.console.*` | 96 | **Users**, **Policies**, **Draft Least-Privilege Policy** |

### AI, Big Data, Docs & Fallback (4)
| Plugin File | Target Domains (`.aliyun.com` + `.alibabacloud.com`) | Priority | Key Actions |
| :--- | :--- | :---: | :--- |
| `aliyun-bailian.yaml` | `bailian.console.*`, `modelstudio.console.*`, `dashscope.console.aliyun.com` | 96 | **Model Market**, **API Docs**, **Generate SDK Call** |
| `aliyun-dataworks.yaml` | `workbench.data.aliyun.com`, `dataworks.console.*`, `maxcompute.console.*` | 96 | **MaxCompute Docs**, **Optimize ODPS SQL** |
| `aliyun-docs.yaml` | `help.aliyun.com`, `alibabacloud.com/help` | 95 | **Summarize Doc**, **Terraform / CLI**, **Copy MD** |
| `aliyun-console.yaml` | `*.console.aliyun.com`, `*.aliyun.com`, `*.alibabacloud.com` | 80 | **Universal Aliyun Fallback** — live site favicon + **Ask Agent**, **Aliyun Docs**, **Copy Link** for any unknown product/console/API page |

## Install in Batch
In Polyglot: **Settings → Web Chips → Hot-Swappable Style Plugins → Import Suite** → select `suites/aliyun`.

All 27 plugins load in one click under a single collapsible **Alibaba Cloud (Aliyun)** suite group.

> **Disclaimer:** Alibaba Cloud, Aliyun, and all referenced service names are trademarks of Alibaba Group Holding Limited and its affiliates. This suite is an independent, unofficial community plugin pack and is not affiliated with or endorsed by Alibaba Cloud.
