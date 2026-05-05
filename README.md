# 🌍 AI Travel Planner Agent（AI旅行规划助手）

一个基于 LLM 的智能旅游规划系统，支持用户通过自然语言输入需求，自动完成**任务拆解 → 工具调用 → 行程生成 → 结果优化**的完整闭环。

---

## 🚀 项目亮点

* ✅ 自研 Agent 架构（未依赖 LangChain）
* ✅ 支持多工具调用（天气 / 路线 / 酒店等）
* ✅ 具备任务拆解（Planner）能力
* ✅ 支持多轮对话（Memory）
* ✅ 引入结果反思机制（Reflection）
* ✅ 可扩展为复杂任务系统（如理财、客服等）

---

## 🧠 核心能力

用户输入：

> 帮我规划一个北京三日游，并告诉我天气情况和预算估算

系统自动完成：

1. 拆解任务（规划 + 天气 + 预算）
2. 调用天气 API
3. 调用计算工具（预算估算）
4. 生成完整旅行方案
5. 对结果进行合理性优化

---

## 🏗 系统架构

```
User Input
    ↓
Planner（任务拆解）
    ↓
Router（工具选择）
    ↓
Tools（天气 / 计算 / 未来可扩展）
    ↓
Aggregator（结果整合）
    ↓
Reflection（结果优化）
    ↓
Final Output
```

---

## 📦 项目结构

```
ai_agent_project/
│
├── app.py                 # Web入口（Streamlit）
├── agent/
│   ├── core.py            # Agent主流程
│   ├── planner.py         # 任务拆解
│   ├── router.py          # 工具路由
│   ├── memory.py          # 上下文记忆
│   ├── reflection.py      # 结果优化
│
├── tools/
│   ├── weather.py         # 天气查询
│   ├── calculator.py      # 预算计算
│
├── llm/
│   └── client.py          # LLM封装
│
├── config.py
└── requirements.txt
```

---

## ⚙️ 技术栈

* Python
* OpenAI API（Function Calling）
* Streamlit（Web UI）
* 自研 Agent 架构（Planner + Router + Memory + Reflection）
* RAG

---

## ▶️ 快速启动

```bash
pip install -r requirements.txt
streamlit run app.py
```

---

## 🧪 示例输入

```
帮我规划一个上海两日游，并告诉我天气和大概预算
```

---

## 📈 可扩展方向

* 🔹 接入真实旅游 API（酒店 / 景点）
* 🔹 引入向量数据库（RAG）
* 🔹 支持复杂任务流（DAG）
* 🔹 前后端分离（FastAPI + React）
* 🔹 多Agent协作（Planner / Executor / Critic）

---

## 💡 项目总结

本项目核心不在于“调用API”，而在于：

👉 将 LLM 从“问答工具”升级为“任务执行系统”

实现了从单轮对话到多步骤任务执行的关键跃迁。

---

