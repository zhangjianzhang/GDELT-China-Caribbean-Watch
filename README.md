

# GDELT Data Analysis Project: China-CARICOM Relations

本仓库旨在提供一套基于 GDELT (Global Database of Events, Language, and Tone) 的数据分析工作流。项目当前主要关注 **中国 (China)** 与 **加勒比共同体 (CARICOM)** 国家之间的事件数据挖掘与新闻原文重构。

仓库包含完整的工具链：从 Google BigQuery 数据查询、基础数据清洗、到基于 `gdeltnews` 的新闻原文恢复，以及相关的官方 Codebook 文档。

## 📂 目录结构 (Directory Structure)

```text
.
├── Codes/                     # 核心代码与脚本
│   ├── bigquery_example.ipynb          # 使用 Google BigQuery 查询 GDELT 数据的示例
│   ├── recover-gdelt-news-text.ipynb   # 核心功能：根据 URL 恢复新闻原文的 Notebook
│   ├── 创建GoogleQuery密钥.md           # 设置 Google Cloud BigQuery 访问权限的教程
│   ├── CHN-BHS-2025.csv                # 示例输入数据
│   └── CHN-CARICOM-1900-2025-full-text.csv # 包含恢复原文的输出结果示例
├── Data/                      # 数据集与辅助映射表
│   ├── CHN-CARICOM-1900-2025.csv       # 1900-2025年中国与加共体国家的事件全量数据
│   ├── Country_Code_CAMEO.csv          # 国家 CAMEO 代码映射表
│   └── 15个加共体国家CAMEO代码.xlsx - Sheet1.csv # 特定区域国家代码表
├── Docs/                      # 官方文档与参考手册
│   ├── CAMEO-Codes.pdf                 # CAMEO 事件编码手册 (核心参考)
│   ├── GDELT-Event_Codebook-V2.0.pdf   # GDELT Event 数据库字段说明
│   └── GDELT数据库说明.pdf              # GDELT 总体介绍
├── GDELT数据库字段含义及数据样例.xlsx   # 常用字段的中文对照与样例
├── GDELT数据库简介.pdf
└── database.md                        # 数据库简要说明文档

```

## 🛠️ 环境准备 (Prerequisites)

本项目的代码主要基于 **Python 3.x** 和 **Jupyter Notebook**。在开始之前，请确保安装以下依赖库。

### 1. 核心依赖

* `pandas`: 数据处理
* `google-cloud-bigquery`: 连接 GDELT BigQuery 数据库，`pip install google-cloud-bigquery`
* `gdeltnews`: **(关键依赖)** 用于恢复新闻原文，`!pip install gdeltnews`


### 2. Google Cloud 配置

如果需要运行 `Codes/bigquery_example.ipynb` 从源头查询数据，你需要配置 Google Cloud 凭证：

1. 参考 `Codes/创建GoogleQuery密钥.md` 文档。
2. 获取 `.json` 格式的密钥文件。
3. 在代码中设置环境变量 `SERVICE_ACCOUNT_INFO`。

## 🚀 使用指南 (Usage Workflow)

### 第一步：理解数据结构

GDELT 的字段非常复杂，建议在分析前查阅以下资源：

* **字段含义**：查看根目录下的 `GDELT数据库字段含义及数据样例.xlsx`，里面详细解释了 `GLOBALEVENTID`, `SQLDATE`, `EventCode`, `GoldsteinScale` 等核心字段。
* **事件编码**：查阅 `Docs/CAMEO-Codes.pdf` 理解 `EventCode`（如 `042` 代表 "Make a visit"）。

### 第二步：获取数据 (BigQuery)

使用 `Codes/bigquery_example.ipynb`。
该 Notebook 展示了如何编写 SQL 语句，从 GDELT 的 BigQuery 数据库（`gdelt-bq.gdeltv2.events`）中筛选特定国家（中国和巴哈马）在特定时间段的数据。

### 第三步：恢复新闻原文 (Text Reconstruction)

使用 `Codes/recover-gdelt-news-text.ipynb`。
这是本仓库的核心功能之一。GDELT 原始数据仅包含 URL，不包含正文。该 Notebook 利用 `gdeltnews` 包和 GDELT 的 Web NGrams 数据集重建新闻全文。

**输入**：包含 `SOURCEURL` 和 `DATEADDED` 字段的 CSV 文件（如 `Data/CHN-CARICOM-1900-2025.csv`）。
**输出**：增加了 `TEXT` 字段的新 CSV 文件（如 `Codes/CHN-CARICOM-1900-2025-full-text.csv`）。

**注意**：

* 代码中包含自动下载 GDELT 对应时间片数据、过滤域名、精准匹配 URL 路径的逻辑。
* 支持断点续传和错误日志记录。

## 📊 数据集说明 (Datasets)

* **CHN-CARICOM-1900-2025.csv**: 包含了中国与加共体成员国之间的交互事件，包含Event数据库的全部字段，下面是一些常用字段：
* `Actor1`: 事件发起方
* `Actor2`: 事件接收方
* `AvgTone`: 新闻的情感平均分（负数代表负面，正数代表正面）
* `SOURCEURL`: 新闻链接



## 🤝 贡献与协作

1. **提交代码**：请确保 Notebook 运行结果已被清除，保持文件整洁。
2. **数据更新**：如果是上传新的 CSV 数据，请尽量保持与现有文件字段一致。
3. **文档维护**：如发现 Codebook 有更新，请同步更新 `Docs/` 目录。

## 📝 引用 (References)

* GDELT Project: [https://www.gdeltproject.org/](https://www.gdeltproject.org/)
* CAMEO Conflict and Mediation Event Observations Event and Actor Codebook.

---

**Maintainer**: zjzhang
**Last Updated**: 2026-01-05