# Google Cloud：创建项目、Service Account 并获取 JSON Key（完整指南）

本文档用于协作者快速、规范地完成以下任务：

- 创建 Google Cloud 项目（Project）
- 创建 Service Account（服务账号）
- 为 Service Account 分配权限（IAM Roles）
- 生成并下载 JSON Key（供程序访问 GCP 资源，如 BigQuery / GDELT）

> ⚠️ 本文适用于 **2025 年当前 Google Cloud Console 界面**，流程基于官方文档与实际控制台验证。

---

## 一、前置条件

- 已拥有 Google 账号
- 已开通 Google Cloud（可正常访问 Cloud Console）
- 使用 **桌面浏览器**（Chrome / Edge / Firefox，推荐 Chrome）

---

## 二、创建 Google Cloud 项目（Project）

### 1️⃣ 打开 Cloud Console

访问：

```
https://console.cloud.google.com/
```

登录后，点击页面顶部的 **Project Selector（项目选择器）**。

---

### 2️⃣ 新建项目

1. 点击 **New Project / 新建项目**
2. 填写：
   - **Project name**：例如 `academic-empire`
   - **Location**：
     - 若不是 Workspace / 组织账号，通常选择 *No organization*
3. 点击 **Create**

> 项目创建完成后，请确保**当前控制台已切换到该项目**。

---

## 三、创建 Service Account（服务账号）

### 1️⃣ 进入 Service Accounts 页面

左侧菜单路径：

```
IAM & Admin → Service Accounts
````

---

### 2️⃣ 创建 Service Account

1. 点击 **Create Service Account**
2. 填写：
   - **Service account name**：如
     ```
     gdelt-bq-reader
     ```
   - **Service account ID**：自动生成（创建后不可更改）
3. 点击 **Create and continue**

---

## 四、为 Service Account 授权（关键步骤）

Service Account 本质是“程序使用的身份”，**必须授予权限才能访问资源**。

### ✅ 推荐最小权限组合（用于查询 GDELT / BigQuery）

在 **Grant this service account access** 步骤中添加：

- `BigQuery Data Viewer`

> 说明：

> - `BigQuery Data Viewer`：允许读取数据集和表
> - 符合 **最小权限原则（Least Privilege）**

点击 **Continue → Done**

---

## 五、生成并下载 JSON Key（最重要）

### 1️⃣ 打开 Service Account 详情页

路径：

````
IAM & Admin → Service Accounts → 点击你的 Service Account
````

### 2️⃣ 创建 Key

1. 切换到 **Keys** 标签页
2. 点击：

```
Add Key → Create new key
```



3. 选择 **JSON**
4. 点击 **Create**

浏览器会**自动下载一个 `.json` 文件**，例如：

````
project-id-xxxxxxxxxxxx.json
````

这就是程序中使用的 **Service Account JSON Key**。

---

## 六、验证 JSON Key 是否正确

用文本方式打开该 `.json` 文件，确认包含如下字段：

```json
{
  "type": "service_account",
  "project_id": "...",
  "private_key": "-----BEGIN PRIVATE KEY-----",
  "client_email": "...@....iam.gserviceaccount.com",
  "token_uri": "https://oauth2.googleapis.com/token"
}
````

✔ 出现以上字段说明 Key 有效。

---

## 七、安全注意事项（⚠️ 必读）

> **Service Account JSON Key = 长期有效的私钥**

请务必遵守以下规则：

* ❌ **不要上传到 GitHub 公共仓库**
* ❌ **不要提交到 Kaggle / Colab 公共 Notebook**
* ❌ **不要放入论文补充材料**

### 推荐安全做法

* 使用 **环境变量 / Secrets**
* 或在服务器 / CI 中使用 **Application Default Credentials**
* 定期轮换（删除旧 key，生成新 key）

---

## 八、常见问题（FAQ）

### Q1：JSON Key 丢了怎么办？

* 无法找回
* 解决方案：
  
  * 删除旧 key
  * 重新创建新 key

---

### Q2：一个 Service Account 可以有多个 Key 吗？

* 可以
* 但不推荐长期保留多个未使用的 key

---

### Q3：一定要用 Service Account 吗？

* 本地实验：可以用 `gcloud auth application-default login`
* 自动化 / Notebook / 服务器：**强烈推荐 Service Account**

---

## 九、下一步（供协作者）

拿到 JSON Key 后，协作者通常可以：

* 在 Python 中使用 `google-cloud-bigquery` 访问 GDELT
* 通过环境变量或 Secret 管理凭证
* 构建可复现的数据获取与分析流程

如需示例代码，请参考项目中对应的 `examples/` 或 `notebooks/` 目录。

---

**维护说明**
本文档用于协作与复现目的，如 Google Cloud 控制台 UI 发生变化，请以官方文档为准并及时更新本 README。


