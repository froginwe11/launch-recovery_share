# 109 基于Django的火箭发射与回收分析系统-设计展示

> **代码有偿获取 可接受定制 微信联系方式: csbysj2020 或 ACE2487，备注(BS)**

> **完整源码与全套文档 · 在线自助获取 >>> [https://mbd.pub/o/bread/YZaWm5dwZg==](https://mbd.pub/o/bread/YZaWm5dwZg==)**

> **成品页（功能介绍 / 更多选题）>>> [https://bishe.suilang.net/products/launch-recovery](https://bishe.suilang.net/products/launch-recovery)**

> ![](./qrcode2.jpg)

> ![](./qrcode.jpg)

## 视频

> **点击查看 >>> [https://www.bilibili.com/video/BV1cu1rz7EM5/](https://www.bilibili.com/video/BV1cu1rz7EM5/)**

## 项目简介

浅色航天风，Django 4.2 + SQLite 真系统（7 个分析页 + 工单管理 + 登录/403）。数据来自 The Space Devs Launch Library 2 公开 API v2.2.0（免 key）：9 页 list 共 885 条 SpaceX 发射任务（2006–2029），另取最近 3 页 detailed 明细 285 条含芯级复用/着陆字段，12 次请求 0 失败。已完成任务 751 条，其中成功 736、失败 11、部分失败 4；未来排期 134 条，可识别复用标记 153 条。五类分析全部由程序按当前库现算：年度趋势（后半段年均 71.7 次）、回收 z 检验（全新芯级着陆 4/7=57.14% vs 复用 140/140=100%，p<0.0001）、任务分布（Communications 70.3%）、型号成功率卡方检验（χ²=211.421，p<0.0001）、失败归因（15 次，2.00%）。另有发射事件复核工单：待派发→已派发→处理中→已完成，处理中可驳回，未结工单唯一，三角色鉴权与全动作审计；账号与工单为教学演示，发射任务数据为接口原样落盘的真实数据。

针对公开发射数据「只展示、不检验」以及分析结果缺少人工复核闭环的问题，设计并实现了一套基于 Django 4.2 与 SQLite 的火箭发射与回收分析系统。

系统以 The Space Devs 的 Launch Library 2 API v2.2.0（ll.thespacedevs.com，免密钥）为数据源：原计划使用的 api.spacexdata.com 经实测已于 2022 年永久下线（Cloudflare 522、GitHub 仓库归档），故改用本源并按实际字段重建模型。

受匿名 15 次/小时限流约束，采集脚本按页落盘、断点续跑：9 页 list 模式获得 885 条 SpaceX 任务（2006—2029），另取最近 3 页 detailed_list 明细 285 条含 rocket.launcher_stage，共 12 次网络请求、0 失败。

本仓库为**设计展示**：包含项目说明、技术架构、实验结果与运行截图；完整源码、任务书、开题报告、毕业论文与使用说明可通过上方链接自助获取，成品页可查看更多选题，也可联系微信咨询定制。

## 功能特性

1. 真实公开数据：Launch Library 2 v2.2.0 免 key，885 条任务 + 285 条芯级明细，采集日志可查

2. 断点续采：匿名限流 15 次/小时，按页落盘、已存在页面跳过、429 退避重试

3. 统计推断：z 检验 + 卡方检验（scipy 优先，内置手写退路），结论按当前数据动态生成

4. 回收看板：全新芯级 vs 复用芯级着陆成功率对比，样本量与局限如实标注

5. 工单状态机：待派发→已派发→处理中→已完成，处理中可驳回，终态拒绝再流转

6. 约束与审计：同任务未结工单唯一，新建/派发/接手/完成/驳回全写审计

7. 三角色鉴权：管理员/分析员/访客，越权返回 403 并记录拒绝审计

8. 口径透明：发射任务真实、账号与工单演示；未来排期不计入历史成功率

## 技术架构

| 项目 | 说明 |
| --- | --- |
| 编程语言 | Python 3.8+ |
| Web 框架 | Django 4.2 + Django 模板 |
| 数据库 | SQLite（Agency/RocketConfig/Pad/Launch/Profile/VerificationTask/AuditLog） |
| 数据 | Launch Library 2 API：885 条任务 / 285 条 detailed 明细 |
| 端口 | http://127.0.0.1:8900 |
| 演示账号 | admin/123456、analyst/123456、viewer/123456 |

## 目录结构

以下为完整交付版的结构（本仓库仅作设计展示）：

```
launch-recovery/
├── data/
│   └── raw/
├── 任务书/
│   └── 毕业设计任务书.docx
├── 开题报告/
│   └── 毕业设计开题报告.docx
├── 最终论文/
│   ├── 图/
│   │   ├── 图4-1_年度发射趋势.png
│   │   ├── 图4-2_芯级回收对比.png
│   │   ├── 图4-3_任务类型分布.png
│   │   ├── 图4-4_型号成功率对比.png
│   │   ├── 图4-5_失败归因.png
│   │   └── 图5-1_工单状态机.png
│   └── 基于Django的火箭发射与回收分析系统设计与实现.docx
├── 源码/
│   ├── data/
│   │   ├── raw/
│   │   ├── collection_log.json
│   │   └── launch109.sqlite3
│   ├── launches/
│   │   ├── data/
│   │   ├── migrations/
│   │   ├── static/
│   │   ├── templates/
│   │   ├── __init__.py
│   │   ├── admin.py
│   │   ├── apps.py
│   │   ├── engine.py
│   │   ├── models.py
│   │   └── views.py
│   ├── launchproj/
│   │   ├── __init__.py
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── reviews/
│   │   ├── migrations/
│   │   ├── templates/
│   │   ├── __init__.py
│   │   ├── apps.py
│   │   ├── models.py
│   │   └── …
│   └── …
└── …
```

## 数据与实验结论

- 清洗入库后为 885 条 Launch，其中已完成 751 条（Success 736 / Failure 11 / Partial Failure 4）、未来排期 134 条（TBD 131 / Go 2 / TBC 1），可识别芯级复用标记 153 条（其中 151 条属已完成发射，回收检验只用这 151 条）。
- 在图表之上新增独立 reviews 应用：Profile 三角色、VerificationTask 工单状态机（待派发→已派发→处理中→已完成，处理中可驳回）、AuditLog 审计流水；新建、派发、接手、完成、驳回全部留痕，越权与非法流转返回 403 且写 allowed=False 拒绝审计。
- 系统含 launches 七页与 reviews 四页，加登录 / 403 页，端口 8900。

## 交付内容

1. 完整 Django 源码 + 采集/播种脚本 + 原始数据 JSON + 采集日志
2. SQLite 库（885 任务 / 751 已完成 / 153 复用标记 / 10 工单 / 审计）
3. 任务书与开题报告（Word）
4. 毕业论文（Word 七章制 + 配图）
5. 二次开发说明（Word + md）
6. 19 张截图 + 封面 + 视频

## 常见问题

**发射任务数据哪来的？**

来自 The Space Devs 的 Launch Library 2 公开 API v2.2.0（ll.thespacedevs.com，免 key）。原 api.spacexdata.com 已于 2022 年永久下线，实测确认后改用本源。list 模式 9 页共 885 条 SpaceX 任务，另取最近 3 页 detailed 明细 285 条，共 12 次请求、0 失败，原始响应按页落盘，collection_log.json 可查。

**复用和着陆字段全都有吗？**

不是。Launch Library 2 的 list 模式不含 rocket.launcher_stage，只有 detailed 模式才有；匿名限流 15 次/小时，本项目取到最近 285 条明细，其中已完成且可识别复用标记 153 条。页面与论文都会标出样本量，不外推到全部 885 条。

**年度趋势为什么只到 2026 年？**

库里有 134 条 TBD/Go/TBC 的未来排期（最远 2029 年），它们不是已发生的发射。趋势、成功率与失败归因只统计 751 条已完成任务，未来排期单独显示，避免把任务计划当成历史业绩。

**统计结论怎么算出来的？**

年度趋势按已完成任务的年份分组；回收看板对全新芯级与复用芯级的着陆成功率做两独立比例 z 检验；型号对比对发射≥10 次的型号做成功率卡方独立性检验；结论文字由 engine.py 按当前数据库现算，换数据重跑即变。scipy 可用时优先用 scipy.stats，否则用文件内置的同公式手写实现。

**工单和账号是真的业务数据吗？**

不是。发射任务、机构、火箭型号、发射场与着陆记录来自公开接口原样落盘；账号、复核工单与审计里的业务动作是教学演示，用来展示增删改查、状态机、权限与留痕。两者在页面与文档里分开标注。

**能改哪些东西？**

配色在 源码/launches/static/launch/style.css 与 reviews/static 的 :root；文案在 源码/launches/templates 与 reviews/templates；统计算法在 源码/launches/engine.py；重新采集在源码目录跑 python3 collect.py --list --detailed-list；重建库 python3 seed.py --force 后跑 python3 reviews/seed_tasks.py；启动 python3 manage.py runserver 127.0.0.1:8900 --noreload --insecure。

## 截图

![](./01.png)
![](./02.png)
![](./03.png)
![](./04.png)
![](./05.png)
![](./06.png)
![](./07.png)
![](./08.png)
![](./09.png)
![](./10.png)
![](./11.png)
![](./12.png)
![](./13.png)
![](./14.png)
![](./15.png)
![](./16.png)
![](./17.png)
![](./18.png)
![](./19.png)
