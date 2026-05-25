# AI-Powered Data Analytics System
# AI 智能数据分析系统

> 上传任意 CSV，自动完成数据概览、缺失值检测、分布分析、相关性热力图、KPI 汇总、用户分层、机器学习预测与商业洞察，一个 Notebook 跑通全流程。
>
> Upload any CSV and automatically run 8 analysis modules — from data overview to ML prediction and business insights — all in one Notebook.

---

## ✨ 项目亮点 | Highlights

- **零配置上手**：只需修改一行 `file_path`，其余模块自动适配任意列名与数据类型。
  **Zero config**: change one line (`file_path`), all modules auto-adapt to any schema.

- **8 大分析模块一键执行**：数据概览 → 缺失值 → 分布 → 相关性 → KPI → 用户分层 → ML 预测 → 商业洞察，顺序运行，结果即时可视化。
  **8 modules, one call**: data overview → missing values → distributions → correlation → KPIs → segmentation → ML → business insights.

- **内置 K-Means 用户分层**：自动识别数值列，无需手动指定特征，输出聚类散点图与各簇人数。
  **Built-in K-Means segmentation**: auto-detects numerical columns, outputs scatter plot and cluster counts.

- **随机森林预测**：交互式输入目标列与特征列，自动二分类 + 特征重要性排名。
  **Random Forest prediction**: interactive target/feature input, binary classification + feature importance chart.

- **商业洞察自动输出**：逐列计算高于均值的记录占比，直接对接业务运营指标。
  **Auto business insights**: calculates above-average record ratio per column for operational use.

---

## 📦 环境依赖 | Requirements

本项目在 **Kaggle Notebook** 环境中运行，所有依赖已预装。
This project runs on **Kaggle Notebook** with all dependencies pre-installed.

本地运行请先安装 / For local use:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

---

## 🚀 快速开始 | Quick Start

**Step 1** — 上传你的 CSV 文件 / Upload your CSV file

**Step 2** — 修改第 4 个 Cell 中的路径 / Update the file path in Cell 4:

```python
file_path = 'your_file.csv'   # 替换为你的文件路径 / replace with your path
df = pd.read_csv(file_path)
```

**Step 3** — 运行全部 Cell / Run all cells:

```
Kaggle: Run All  |  本地: Kernel → Restart & Run All
```

---

## 🧭 分析模块说明 | Module Reference

| 模块 Module | 函数 Function | 输出 Output |
|-------------|---------------|-------------|
| 数据概览 Overview | `data_overview(df)` | 行列数、列名、缺失值、数据类型、统计摘要 |
| 缺失值分析 Missing Values | `missing_value_analysis(df)` | 缺失值柱状图，无缺失时打印提示 |
| 数值分布 Distribution | `numerical_analysis(df)` | 每列直方图 + KDE 曲线 |
| 相关性热力图 Correlation | `correlation_heatmap(df)` | Pearson 相关系数热力图 |
| KPI 汇总 KPIs | `generate_kpis(df)` | 每列总和 / 均值 / 最大值 / 最小值 |
| 用户分层 Segmentation | `customer_segmentation(df)` | K-Means 3 簇聚类散点图 + 各簇计数 |
| ML 预测 Prediction | `simple_ml_prediction(df)` | 随机森林准确率 + 特征重要性图 |
| 商业洞察 Insights | `business_insights(df)` | 各列高于均值记录的占比 |

一次性运行全部模块 / Run all at once:

```python
run_full_analysis(df)
```

---

## 📁 项目结构 | Project Structure

```
ai-powered-data-analytics-system.ipynb   # 主 Notebook / Main Notebook
README.md                                # 项目说明 / Project docs
your_data.csv                            # 待分析文件（自备）/ Your CSV (bring your own)
```

---

## ❓ 适用场景 | Use Cases

- 拿到新数据集，需要快速摸清数据质量与分布
  Quickly profile a new dataset for quality and distribution

- 业务分析作品集，展示端到端数据分析能力
  Portfolio project demonstrating end-to-end data analysis

- 学习 pandas + sklearn + matplotlib 组合使用方式
  Learning pandas + sklearn + matplotlib in combination

- 需要用户分层参考，辅助运营决策
  Customer segmentation reference for operational decisions

---

## ⚠️ 已知限制 | Known Limitations

- `business_insights` 函数中存在一处语法错误（`* 100` 后缺少右括号），运行前需手动修复：
  There is a syntax error in `business_insights` (`* 100` missing closing parenthesis), fix before running:

```python
# 修复前 / Before
percentage = (high_count / len(df)) * 

# 修复后 / After
percentage = (high_count / len(df)) * 100
```

- `simple_ml_prediction` 使用交互式 `input()`，在非交互式环境（如批量运行）中需替换为直接赋值。
  `simple_ml_prediction` uses interactive `input()`; replace with direct assignment for non-interactive runs.

---

## 🛠️ 本地开发 | Local Development

```bash
# 克隆仓库 / Clone the repo
git clone https://github.com/your-username/ai-powered-data-analytics-system.git
cd ai-powered-data-analytics-system

# 安装依赖 / Install dependencies
pip install numpy pandas matplotlib seaborn scikit-learn

# 启动 Notebook / Launch Notebook
jupyter notebook ai-powered-data-analytics-system.ipynb
```

---

## 🤝 贡献 | Contributing

欢迎提 Issue 或 PR，例如：
Issues and PRs welcome, e.g.:

- 新增分析模块（时序分析、异常检测）/ Add new modules (time series, anomaly detection)
- 修复已知 Bug / Bug fixes
- 适配更多文件格式（Excel、JSON）/ Support more formats (Excel, JSON)

---

## 📝 License | 许可证

MIT — 自由使用与修改，保留原始署名即可。
MIT — Free to use and modify; keep original attribution.

## 作者 | author
麦恒铟
hengyinmai
