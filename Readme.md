# Amazon 套利分析助手（Amazon Arbitrage Scout）

一个轻量级的 AI 驱动 Amazon 套利分析服务，基于 FastAPI、异步 SQLAlchemy、Keepa API 以及大语言模型（LLM）构建。

该项目允许 Amazon 卖家：

* 从 Keepa 导入 ASIN 商品数据
* 计算商品利润率（ROI）和可售性指标
* 使用自然语言查询库存数据
* 通过多轮对话 AI 助手进行套利分析

---

# Installation

## Docker

```bash
docker compose up --build
```

---

## Local Development

```bash
pip install -r requirements.txt
```

Run API:

```bash
uvicorn app.main:app --reload
```

---

# Run ETL

```bash
python etl.py
```

This will:

1. Read `data/sample_asins.csv`
2. Fetch Keepa product data in batch
3. Compute eligibility + ROI
4. Upsert records into database



---

# 功能特性

## ETL 数据处理管道

* 从 CSV 文件读取 ASIN 和供应商成本
* 批量从 Keepa API 获取商品数据
* 计算以下指标：

  * ROI（投资回报率）
  * 是否符合上架条件（eligibility）
  * 失败原因（filter_failed reason）
* 支持幂等 upsert 写入 SQLite 数据库

---

## 可售性（Eligibility）规则引擎

实现以下规则：

| 规则 | 说明                                       |
| -- | ---------------------------------------- |
| 1  | referral_fee_pct > 0（有平台佣金）              |
| 2  | sales_rank ≤ 100000 或 monthly_sold ≥ 100 |
| 3  | buybox ≥ 10                              |
| 4  | amazon_buybox_pct ≤ 80                   |
| 5  | monthly_sold 为空 或 monthly_sold ≥ 100     |

---

## 自然语言查询系统

支持示例：

* “显示 ROI 大于 25% 的可售 ASIN”
* “按 ROI 排名前 5 的 ASIN”
* “为什么 B006JVZXJM 不可售？”
* “当前最佳套利机会是什么？”

系统流程：

1. 使用 LLM 将自然语言转换为 SQL
2. 进行 SQL 安全校验
3. 执行 SQL 查询
4. 再次使用 LLM 对结果进行结构化总结

---

## 多轮对话（Stateful Chat）

支持：

* 多轮条件筛选
* 指代消解（如“这些”“它们”）
* 话题重置
* 用户条件持续记忆
* 非相关问题后的上下文恢复

---

# 技术栈

* Python 3.11
* FastAPI
* 异步 SQLAlchemy
* SQLite
* Keepa 商品 API
* OpenAI / DeepSeek 大模型 API

---

# 项目结构

```text
app/
├── main.py
├── api/
│   ├── upc.py
│   ├── eligibility.py
│   ├── ask.py
│   └── chat.py
│
├── db/
│   ├── models.py
│   ├── session.py
│   └── crud.py
│
├── services/
│   ├── keepa_service.py
│   ├── roi_service.py
│   ├── eligibility_service.py
│   ├── llm_service.py
│   ├── sql_guard.py
│   └── chat_memory.py
│
└── schemas/
    ├── request.py
    └── response.py

etl.py
docker-compose.yml
requirements.txt
README.md
REPORT.md
```


