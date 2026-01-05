### GDELT 2.0 数据生态系统（每 15 分钟更新）

#### 1. GDELT 事件数据库核心表（.export.CSV.zip）

*   **目的/焦点：** **结构化事件记录**（Event Table），采用二元 CAMEO 事件分类法，量化“谁对谁做了什么”，是事件分析的核心基础表。
*   **关联性：** 是事件提及表（Mentions）的 **主表**，通过 `GlobalEventID` 形成 **1 对多** 的关系。
*   **关键属性：**
    *   **事件标识和时间：** `GlobalEventID`（全局唯一 ID）、`Day`/`Year`（事件发生日期）。
    *   **参与者属性：** `Actor1Code`/`Actor2Code`（CAMEO 码，描述地理、民族、宗教和角色）。
    *   **行动属性：**
        *   `EventCode`/`EventRootCode`（事件类型分类）。
        *   `QuadClass`（事件四分类：口头合作、物质合作、口头冲突、物质冲突）。
        *   **量化指标：** `GoldsteinScale`（-10 到 +10，衡量潜在冲突或合作影响）。
        *   **报道指标（兼容旧版）：** `NumMentions`, `NumArticles`, `NumSources`（仅基于首次报道时的数据）。
        *   **基本语调：** `AvgTone`（文章语气的平均值，-100 到 +100）。
    *   **地理位置：** `EventGeo_Fullname`, `EventGeo_Lat`/`EventGeo_Long`（事件发生地的经纬度）。

#### 2. GDELT 事件提及表（.translation.mentions.CSV.zip）

*   **目的/焦点：** **追踪事件的传播轨迹**，记录单一事件在每篇新闻报道中被**提及的详细元数据**。
*   **关联性：**
    *   **与事件表（Export）关联：** 通过 `GlobalEventID` 链接到它描述的核心事件。
    *   **与 GKG 关联：** 通过 **文档标识符** (`MentionIdentifier`) 关联到 GKG 记录的该文档的详细实体和情绪数据。
*   **关键属性（提及元数据）：**
    *   **事件引用：** `GlobalEventID`（事件 ID）。
    *   **时间戳：** `EventTimeDate`（事件首次记录时间）、`MentionTimeDate`（本次提及记录时间）。
    *   **文档信息：**
        *   `MentionType`/`MentionIdentifier`（文档来源和 URL/DOI/引用文本）。
        *   `MentionSourceName`（来源通用名称，如 TLD 或 "JSTOR"）。
    *   **提及上下文：**
        *   `SentenceID`（提及事件的句子编号）。
        *   `Actor1CharOffset`/`ActionCharOffset`（角色和行动在文章中的**字符偏移量**）。
        *   `InRawText`（是否在原始文本中找到，1=是，0=否）。
    *   **置信度和语调：**
        *   **`Confidence`（置信度）：** GDELT 提取事件的百分比置信度（10%到 100%），用于过滤复杂或模糊的提取结果。
        *   `MentionDocTone`（该特定文章的语气分数）。

#### 3. GDELT 全球知识图谱（.translation.gkg.csv.zip）

*   **目的/焦点：** **构建全球实体网络**，记录文章中的所有人物、组织、地点、主题和情绪，以及**计数信息**。
*   **关联性：** 通过 **文档标识符** (`V2DOCUMENTIDENTIFIER`) 关联到事件提及表（Mentions），从而将情绪和主题信息附加到特定的事件提及上。
*   **关键属性（多维元数据）：**
    *   **GKG 记录标识：** `GKGRECORDID`（记录的唯一 ID）。
    *   **文档标识：** `V2.1DATE` (文档发布日期)、`V2DOCUMENTIDENTIFIER`（URL/DOI/引用文本）。
    *   **计数信息：** `V1COUNTS`/`V2.1COUNTS`（记录预定义类别的**计数**，如抗议人数、死亡人数等，可能独立于 CAMEO 事件）。
    *   **主题/情绪：**
        *   `V1THEMES`/`V2ENHANCEDTHEMES`（主题列表，V2 版本包含字符偏移量）。
        *   **`V1.5TONE`：** 核心情绪维度（Tone, Positive Score, Negative Score, Polarity）。
        *   **`V2GCAM`：** **全球内容分析量度**（2,300 多个情绪和主题维度，包含多语言分析）。
    *   **实体和位置：**
        *   `V1LOCATIONS`/`V2ENHANCEDLOCATIONS`（地理位置列表，V2 包含 ADM2 编码和字符偏移量）。
        *   `V2ENHANCEDPERSONS`/`V2ENHANCEDORGANIZATIONS`（人物和组织名称，包含字符偏移量）。
        *   `V2.1ALLNAMES`（所有专有名称，如事件、立法等）。
    *   **非文本内容：** `V2.1SHARINGIMAGE`/`V2.1RELATEDIMAGES`/`V2.1SOCIALVIDEOEMBEDS`（图像和视频链接）。