# Milvus 测试数据 - RAG 知识库示例

> 创建日期：2026-03-26
> 用途：用于测试 POST /ingest 和 GET /search 接口
> 目标：3-5 条示例文档，覆盖不同主题，方便验证语义搜索效果

---

## 测试文档列表

### 文档 1：FastAPI 基础

```json
{
  "id": 1,
  "title": "FastAPI 应用创建流程",
  "author": "小 e",
  "date": "2026-03-24",
  "category": "后端框架",
  "context": "FastAPI 应用的创建流程包括：1) 导入 FastAPI 类并实例化 app；2) 使用路径装饰器如 @app.get() 定义路由；3) 编写异步处理函数（async def）；4) 使用 uvicorn 运行服务器。FastAPI 自动生成 /docs 交互式文档，支持请求体校验和类型提示。"
}
```

### 文档 2：Milvus 核心概念

```json
{
  "id": 2,
  "title": "Milvus 向量数据库核心概念",
  "author": "小 e",
  "date": "2026-03-25",
  "category": "向量数据库",
  "context": "Milvus 的核心概念包括：Collection 是存储表，Schema 定义字段结构（支持向量字段和标量字段），Entity 是表中的每一行数据。创建 Collection 时需要指定向量维度、索引类型（如 IVF_FLAT）和相似度度量方式（如 COSINE 余弦相似度）。"
}
```

### 文档 3：语义搜索原理

```json
{
  "id": 3,
  "title": "RAG 语义搜索完整链路",
  "author": "小 e",
  "date": "2026-03-25",
  "category": "RAG 原理",
  "context": "语义搜索的完整链路：用户输入文本 → Embedding 模型将文本转换为向量 → Milvus 接收向量并计算与库中向量的余弦相似度 → 返回相似度最高的 N 个结果。Embedding 模型内部处理 tokenizer 和词表查找，用户只需调用 encode() 接口。search() 用于向量检索，query() 用于标量条件过滤。"
}
```

### 文档 4：Milvus Schema 扩展限制

```json
{
  "id": 4,
  "title": "Milvus Schema 扩展规则与限制",
  "author": "小 e",
  "date": "2026-03-25",
  "category": "向量数据库",
  "context": "Milvus 的 Schema 可以在 Collection 创建后使用 add_collection_field 添加新字段，但只能添加标量字段（如 text、int、bool），不能添加向量字段。这是因为向量索引是预构建的，修改向量维度会导致索引失效。如果需要新增向量字段，必须创建新的 Collection。"
}
```

### 文档 5：FastAPI 异步编程

```json
{
  "id": 5,
  "title": "FastAPI 异步编程基础",
  "author": "小 e",
  "date": "2026-03-24",
  "category": "后端框架",
  "context": "FastAPI 使用 async def 定义异步处理函数，通过 await 关键字等待异步操作完成。异步编程适合 I/O 密集型任务，如数据库查询、HTTP 请求、文件读写。使用异步可以避免阻塞事件循环，提高并发性能。同步函数用 def 定义，异步函数用 async def 定义。"
}
```

---

## 测试用例

### 测试 1：向量检索（语义搜索）
**查询**："怎么创建 FastAPI 应用"
**预期结果**：文档 1（FastAPI 应用创建流程）应该排在最前面

### 测试 2：向量检索（概念理解）
**查询**："Milvus 的表结构是什么"
**预期结果**：文档 2（Milvus 核心概念）应该排在最前面

### 测试 3：混合检索（向量 + 标量过滤）
**查询**："语义搜索怎么工作的" + 过滤条件 `category == "RAG 原理"`
**预期结果**：文档 3 应该被返回

### 测试 4：标量查询
**查询**：`query(expr='category == "向量数据库"')`
**预期结果**：返回文档 2 和文档 4

### 测试 5：跨文档语义匹配
**查询**："异步和同步函数有什么区别"
**预期结果**：文档 5（FastAPI 异步编程）应该排在最前面

---

## 使用方式

### 方式 1：直接插入 Milvus
```python
from pymilvus import MilvusClient

client = MilvusClient(uri="your_uri", token="your_token")

docs = [
    {"id": 1, "vector": embedding_model.encode("FastAPI 应用的创建流程包括..."), "title": "FastAPI 应用创建流程", "author": "小 e", "category": "后端框架", "content": "..."},
    # ... 其他文档
]

client.insert(collection_name="knowledge_base", data=docs)
```

### 方式 2：通过 POST /ingest 接口
```bash
curl -X POST http://localhost:8000/ingest \
  -H "Content-Type: application/json" \
  -d '{
    "title": "FastAPI 应用创建流程",
    "author": "小 e",
    "category": "后端框架",
    "content": "FastAPI 应用的创建流程包括..."
  }'
```

### 方式 3：通过 GET /search 接口测试
```bash
curl "http://localhost:8000/search?query=怎么创建 FastAPI 应用&top_k=3"
```

---

## 预期返回格式

```json
{
  "results": [
    {
      "id": 1,
      "title": "FastAPI 应用创建流程",
      "author": "小 e",
      "category": "后端框架",
      "content": "FastAPI 应用的创建流程包括...",
      "score": 0.92
    },
    {
      "id": 5,
      "title": "FastAPI 异步编程基础",
      "author": "小 e",
      "category": "后端框架",
      "content": "FastAPI 使用 async def 定义异步处理函数...",
      "score": 0.78
    }
  ]
}
```

---

## 备注

- 所有文档的 embedding 需要使用**同一个模型**生成（确保维度一致）
- 测试时记录每条查询的响应时间和相似度分数
- 如果搜索结果不符合预期，检查 embedding 质量或考虑调整索引参数
