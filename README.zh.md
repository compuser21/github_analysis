# GitHub 机器学习仓库分析

[English](README.md) | **简体中文**

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-150458.svg)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243.svg)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![Github](https://img.shields.io/badge/API-GitHub-black.svg)
![Data Cleaning](https://img.shields.io/badge/Focus-Data%20Analysis-red.svg)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)

## 📌 项目概述

本项目利用直接从 GitHub REST API 采集的数据，分析 **GitHub 上星标数最多的 100 个机器学习仓库**。

项目旨在探究：

* 机器学习领域的热门技术
* 仓库受欢迎程度的规律
* 社区参与度
* 仓库归属结构
* 机器学习生态中的主题分布

本项目展示了以下方面的实践技能：

* API 数据采集
* JSON 处理
* 数据清洗
* 特征工程
* 探索性数据分析（EDA）
* 数据可视化

---

## 📂 数据集

数据集采集自 GitHub REST API。

每个仓库包含以下信息：

* 仓库名称
* 描述
* 创建日期
* 编程语言
* 星标数（Stars）
* 复刻数（Forks）
* 未关闭的 Issue 数
* 主题标签（Topics）
* 仓库所有者
* 活跃度指标

数据集规模：

* 100 个仓库
* 16 个选定特征
* 0 条重复记录

---

## 🛠 使用的技术

| 工具             | 用途     |
| ---------------- | -------- |
| Python           | 编程     |
| Requests         | API 请求 |
| Pandas           | 数据处理 |
| NumPy            | 数值分析 |
| Matplotlib       | 数据可视化 |
| Jupyter Notebook | 分析环境 |

---

## 🔄 项目流程

```text
GitHub API
     ↓
JSON 数据
     ↓
数据清洗
     ↓
特征工程
     ↓
探索性数据分析
     ↓
可视化
     ↓
洞察
```

---

## 🧹 数据清洗

对数据集进行了以下检查：

* 缺失值
* 重复记录
* 数据类型一致性

结果：

✅ 未发现重复记录

✅ 仓库元数据干净

⚠️ 仅编程语言列存在缺失值

---

## ⚙️ 特征工程

构造了以下新指标：

### 仓库年龄

```python
days_passed
```

自仓库创建以来的天数。

### 日均星标数

```python
stars_per_day
```

归一化的受欢迎程度指标：

```text
stars / repository_age
```

借助该指标，可以更公平地比较新旧仓库。

---

## 📊 探索性数据分析

### 编程语言

机器学习生态中 Python 占据明显的主导地位。

主要语言：

* Python
* Jupyter Notebook
* C++
* JavaScript
* Go

---

### 仓库归属

分布情况：

* 个人用户仓库 → 56%
* 组织仓库 → 44%

这表明个人开发者和组织在开源机器学习开发中都扮演着重要角色。

---

### 已归档仓库

仅有 5% 的仓库已归档。

这表明大多数高星标的机器学习仓库仍在积极维护。

---

### 最热门的主题

出现频率最高的主题：

* machine-learning
* deep-learning
* python
* data-science
* tensorflow
* pytorch

这些结果反映出现代 AI 与深度学习技术的主导地位。

---

## 📈 可视化

### 主要编程语言

![主要编程语言](graphics/top_languages.png)

---

### 仓库归属分布

![仓库归属分布](graphics/owner_distribution.png)

---

### 星标数分布

![星标数分布](graphics/stars_distribution.png)

---

### 星标数与复刻数

![星标数与复刻数](graphics/stars_vs_forks.png)

---

### 星标数与 Issue 数

![星标数与 Issue 数](graphics/stars_vs_issues.png)

---

### 热门主题

![热门主题](graphics/top_topics.png)

---

## 🔍 关键洞察

### 1. Python 主导机器学习领域

在头部仓库中，Python 是使用最多的语言，且优势明显。

---

### 2. Jupyter 依然不可或缺

相当一部分仓库使用 Jupyter Notebook，凸显了它在实验和研究中的重要性。

---

### 3. 开源机器学习并非仅由组织掌控

56% 的仓库归个人开发者所有。

这体现了广大开发者社区的重要贡献。

---

### 4. 大多数成功项目保持活跃

仅有 5% 的仓库已归档。

热门机器学习项目往往能得到长期维护。

---

### 5. 深度学习主导现代 AI 仓库

以下主题在数据集中频繁出现：

* deep-learning
* tensorflow
* pytorch
* neural-network

---

### 6. 热门项目带来更多社区活动

以下两项指标的相关系数：

```text
星标数 ↔ 未关闭的 Issue 数
```

为：

```text
0.64
```

这表明受欢迎程度与社区参与度之间存在中等偏强的相关性。

---

## 📁 项目结构

```text
github-ml-analysis/
│
├── data/
│   └── repos_dataset.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── graphics/
│   ├── top_languages.png
│   ├── owner_distribution.png
│   ├── stars_distribution.png
│   ├── stars_vs_forks.png
│   ├── stars_vs_issues.png
│   └── top_topics.png
│
├── README.md
└── requirements.txt
```

---

## 🎯 结论

GitHub 上的机器学习生态高度集中于 Python 和深度学习技术。

组织和个人开发者都为成功的开源项目做出了重要贡献。

仓库的受欢迎程度与社区参与度密切相关，这凸显了积极开发与协作的重要性。

本项目展示了一套完整的数据分析流程，涵盖从 API 数据采集到洞察提炼的各个环节。

---

## 作者

- 李炤（compuser21）
- 志向：数据分析师 / 机器学习工程师
- 专注领域：数据分析、机器学习及实际数据项目
- [GitHub：@compuser21](https://github.com/compuser21)
