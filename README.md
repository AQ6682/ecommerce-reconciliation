# ecommerce-reconciliation
跨渠道订单清洗与财务对账工作台
#跨境多渠道订单清洗与财务对账自动化工作台 (E-commerce Order Cleaning & Reconciliation Workbench)
## 项目背景
随着业务发展，公司同时运营了淘宝、独立站（Shopify）和线下门店。由于各渠道底层系统不同，导出的订单表表头格式混乱、商品描述极度非结构化、财务扣费口径不一。导致财务人员每个月需花费数天时间手工合并表格、肉眼提取商品属性、逐单核对金额。

本项目独立开发了一套自动化工作台，通过 SQL 清洗 + 大模型（LLM）语义解析 + Agent 异常兜底 + Streamlit 可视化，将财务对账时间从数天缩短至 10 秒。

核心架构（业务流程）
本项目严格遵循“脏活交 SQL、语义交 AI、风控交人工”的设计理念：

Step 1: 数据清洗与结构化（SQLite）

将三个渠道的异构 Excel 导入 SQLite。

使用 UNION ALL 进行多表纵向合并，统一字段名（如 订单号/Name/小票号 → order_id）。

通过 WHERE 过滤 交易关闭、refunded、已退货 等废单。

Step 2: AI 语义纠错与评测（LLM）

针对商品描述（如“苹果14 128g 黑”），设计 Few-Shot 提示词。

调用大模型 API，强制输出 JSON 格式，提取“品牌、型号、内存、颜色”。

代码内置 try-except 兜底机制，解析失败自动标记 需人工清洗。

Evals 评测机制：人工抽检 20 条，品牌提取准确率 98%，颜色提取准确率 85%。

Step 3: 财务对账与边界隔离（Python 计算）

核心判断力：金额绝对不喂给 AI。纯粹由 Python 逻辑判断 平台扣费 + 实际到账 == 订单总额。

平账 → 状态为“已平账”；不平账 → 状态为“异常需人工复核”。

（进阶）对异常订单提取差额，利用 AI 生成推测原因（如“可能漏算运费”）。

Step 4: 网页交付与 SOP 沉淀（Streamlit）

财务人员无需懂代码，打开网页即可上传源表，一键处理并下载最终对账表。


``` 目录结构
├── data/
│   ├── raw/                 # 存放模拟的淘宝、独立站、门店原始 Excel
│   └── ecommerce_data.db    # SQLite 数据库
├── src/
│   ├── import_to_db.py      # Step 1: 读表入库与 SQL 清洗
│   ├── ai_extract.py        # Step 2: 调用大模型提取商品属性
│   ├── reconcile.py         # Step 3: 财务对账逻辑
│   └── app.py               # Step 4: Streamlit 网页端
├── docs/
│   ├── SOP_Manual.pdf       # 跨渠道订单自动化对账操作手册
│   └── images/              # 存放 AI 运行终端截图、网页截图
└── README.md```
