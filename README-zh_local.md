# DeepSeek-Researcher (Chinese Learner Version)

基于 [GPT-Researcher](https://github.com/assafelovic/gpt-researcher) v0.14.7 的中文适配版本 —— 一个 AI 驱动的自主研究 Agent，输入问题后自动搜索网页、分析信息并生成研究报告（支持 docx/pdf）。

---

## 与原项目的区别

| 组件 | 原项目 (GPT-Researcher) | 本适配版本 |
|---|---|---|
| LLM | OpenAI GPT-5.4 系列（默认） | **DeepSeek** (`deepseek-chat`) |
| 搜索 | Tavily（需付费 API Key） | **DuckDuckGo**（免费，无需注册） |
| Embedding | OpenAI `text-embedding-3-small` | **本地 HuggingFace** (`paraphrase-multilingual-MiniLM-L12-v2`) |
| 网络环境 | 需可访问 OpenAI / HuggingFace | **离线模式**，兼容中国网络环境 |

---

## 关于作者

> **我是一名正在学习 AI 项目的编程初学者。** 这个仓库是我学习和实践的开源记录，通过将 GPT-Researcher 适配为 DeepSeek + 中文友好环境来加深理解。代码中有很多不完善之处，欢迎指正。

---

## 特别感谢

衷心感谢原项目作者 **[Assaf Elovic](https://github.com/assafelovic)** 及 GPT-Researcher 社区的所有贡献者。没有他们优秀的开源工作，就不会有这个学习项目。原项目地址：

- GitHub: [https://github.com/assafelovic/gpt-researcher](https://github.com/assafelovic/gpt-researcher)
- 官网: [https://gptr.dev](https://gptr.dev)

---

## 快速开始

### 环境要求

- Python 3.11+
- Windows / Linux / macOS
- DeepSeek API Key（[获取地址](https://platform.deepseek.com)）

### 安装

```bash
# 1. 创建虚拟环境
python -m venv venv

# 2. 激活（Windows）
.\venv\Scripts\activate

# 3. 安装依赖（国内用户建议使用清华镜像）
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple

# 4. 补充安装（可选但推荐）
pip install ddgs -i https://pypi.tuna.tsinghua.edu.cn/simple

# 5. 配置环境变量
cp .env.example .env
# 编辑 .env，填入你的 DeepSeek API Key
```

### .env 核心配置

```env
OPENAI_API_KEY=sk-your-deepseek-key
OPENAI_BASE_URL=https://api.deepseek.com/v1
FAST_LLM=openai:deepseek-chat
SMART_LLM=openai:deepseek-chat
STRATEGIC_LLM=openai:deepseek-chat
RETRIEVER=duckduckgo
EMBEDDING=huggingface:sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
HF_HUB_OFFLINE=1
TRANSFORMERS_OFFLINE=1
```

### 启动

```bash
python main.py
```

打开浏览器访问 `http://localhost:8000`

---

## 踩过的坑（经验分享）

| 问题 | 原因 | 解决 |
|---|---|---|
| `ModuleNotFoundError: No module named 'ddgs'` | `duckduckgo_search` v8 将 `ddgs` 拆分为独立包 | `pip install ddgs` |
| 启动后长时间无响应 | HuggingFace 首次下载模型超时 | 用本地缓存模型 + `HF_HUB_OFFLINE=1` |
| `litellm` 安装失败 | 需要 Rust/Cargo 编译 | 不加 litellm（openai provider 不需要） |

---

## License

MIT（同原项目）
