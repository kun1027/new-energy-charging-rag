# RAG Project

这是一个面向扫地机器人知识库问答的 RAG 项目，包含向量检索、BM25/Hybrid 检索、Cross-Encoder 重排、Redis 精确缓存、语义缓存和 RAG MCP Server。

## 包含内容

- `rag/`: RAG 检索、生成、重排、语义缓存决策逻辑
- `service/`: 知识库文件注册、入库、更新服务
- `utils/`: 配置、日志、Redis、文档解析、Chroma 语义缓存等工具
- `model/`: 通义千问聊天模型和 DashScope Embedding 工厂
- `tasks/`: Celery 异步入库任务
- `mcp_servers/rag_mcp_server.py`: RAG MCP 工具服务
- `config/`: 已脱敏的示例配置
- `prompts/`: RAG 总结提示词，保留通用客服口径，不包含 Agent 工具调度规则
- `data/`: 示例数据目录，不包含真实业务数据

## 不应上传到 GitHub 的内容

- `.venv/`, `__pycache__/`, `.pytest_cache/`
- `.idea/`, `.vscode/`
- `chroma_db*`, `md5.text`, `logs/`, `tmp/`
- 真实知识库文档、客户数据、个人简历、渲染产物
- 真实 Redis/MySQL 密码、API Key、内网地址

## 快速开始

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
```

设置 `DASHSCOPE_API_KEY` 后，可以先把知识库文件放入 `data/`，再运行：

```powershell
python -m rag.vector_store
python -m rag.rag_service
```

启动 MCP Server：

```powershell
python -m mcp_servers.rag_mcp_server
```
