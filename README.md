<img src="./terminal.svg" width="100%" alt="solano · Backend &amp; AI Systems · Java / Python / Kotlin">

我写 Java 后端，正在研究 AI 系统。这里记录从训练、推理、检索到落地应用的实验。

### 知问 · AI 技术答疑

**[▶ 在线提问 ↗](https://solano33.github.io/ai-labs/ask/)** &ensp; [完整源码](https://github.com/solano33/ai-labs/tree/master/projects/agent-qa-lab) &ensp; `Spring AI` · `LangChain` · `Ollama`

试着问「RAG 是什么」，再追问「那它需要重新训练吗」。展开答案就能核对原文，也可以带上自己的文本试一试。

### 从后端到大模型

**[▶ 进入 11 课交互课程](https://solano33.github.io/ai-labs/learn.html)** &ensp; 6 个项目，从一行日志学到两个本地 AI 应用。

| 项目 | 动手做什么 | 体验 |
|---|---|---|
| [Tiny Token Lab](https://github.com/solano33/ai-labs/tree/master/projects/tiny-token-lab) | 从中文分词开始，训练下一个 token 预测模型 | [分词与采样](https://solano33.github.io/ai-labs/learn.html#tokens) |
| [值班初诊台](https://github.com/solano33/ai-labs/tree/master/projects/spring-ai-triage) | 用 Spring AI 从日志定位证据，检查模型引用 | [实测回放](https://solano33.github.io/ai-labs/triage.html) |
| [需求验收工作台](https://github.com/solano33/ai-labs/tree/master/projects/langchain-spec-lab) | 用 LangChain 生成验收用例，核对规则覆盖 | [实测回放](https://solano33.github.io/ai-labs/spec.html) |

### AI 实验

**[▶ 打开 AI 交互实验手册 ↗](https://solano33.github.io/ai-labs/)** &ensp; 无需安装，直接在浏览器里动手试。

<a href="https://github.com/solano33/recall-gpt"><img align="left" width="46" src="./recall.svg" alt=""></a>**[Recall GPT](https://github.com/solano33/recall-gpt)**&ensp;`NumPy`&ensp;[运行模型 ↗](https://solano33.github.io/ai-labs/#recall-gpt)<br>
手写 Transformer，用[消融实验](https://github.com/solano33/recall-gpt/blob/master/ablation.csv)分析键值回忆。

<a href="https://github.com/solano33/paged-kv-java"><img align="left" width="46" src="./pages.svg" alt=""></a>**[Paged KV Java](https://github.com/solano33/paged-kv-java)**&ensp;`Java`&ensp;[调整分页 ↗](https://solano33.github.io/ai-labs/#paged-kv-java)<br>
分页 KV 缓存，用 [30 组实验](https://github.com/solano33/paged-kv-java/blob/master/results.csv)对比共享收益和尾页浪费。

<a href="https://github.com/solano33/runbook-rag"><img align="left" width="46" src="./search.svg" alt=""></a>**[Runbook RAG](https://github.com/solano33/runbook-rag)**&ensp;`Ollama`&ensp;[体验检索 ↗](https://solano33.github.io/ai-labs/#runbook-rag)<br>
用 [40 道中文排障题](https://github.com/solano33/runbook-rag/blob/master/questions.tsv)对比关键词、向量和混合检索。

### 开发工具

<a href="https://github.com/solano33/idea-quicklink-finder"><img align="left" width="46" src="./jump.svg" alt=""></a>**[QuickLink Finder](https://github.com/solano33/idea-quicklink-finder)**&ensp;`Kotlin`<br>
给方法或代码行取个短名，在 IntelliJ IDEA 里一键跳转。

<a href="https://github.com/solano33/timestamp-converter"><img align="left" width="46" src="./time.svg" alt=""></a>**[Timestamp Converter](https://github.com/solano33/timestamp-converter)**&ensp;`TS`<br>
在 Raycast 里互转时间戳和日期，支持 14 个时区。

### Java 源码与实验

<a href="https://github.com/solano33/mini-mybatis"><img align="left" width="46" src="./data.svg" alt=""></a>**[Mini MyBatis](https://github.com/solano33/mini-mybatis)**&ensp;`JDBC`<br>
用动态代理串起 [SQL 参数解析](https://github.com/solano33/mini-mybatis/blob/master/src/main/java/com/solano/mybatis/parse/GenericTokenParser.java)、查询和结果映射。

<a href="https://github.com/solano33/easy-arthas"><img align="left" width="46" src="./heap.svg" alt=""></a>**[Easy Arthas](https://github.com/solano33/easy-arthas)**&ensp;`Java Agent`<br>
连接运行中的 JVM，查看[堆、非堆和直接内存用量](https://github.com/solano33/easy-arthas/blob/master/src/main/java/com/solano/arthas/command/MemoryCommand.java)。

<a href="https://github.com/solano33/my-jdk-source-code"><img align="left" width="46" src="./pool.svg" alt=""></a>**[ThreadPoolExecutor](https://github.com/solano33/my-jdk-source-code)**&ensp;`JDK`<br>
从 [execute()](https://github.com/solano33/my-jdk-source-code/blob/master/src/main/java/com/wusu/wu/jdk/threadpool/ThreadPoolExecutor4SourceCode.java#L872-L904) 看新任务何时入队，何时触发拒绝策略。

**源码阅读** &ensp; [Spring 依赖注入](https://github.com/solano33/my-spring-reading/tree/master/spring-annotation/spring-annotation-autowired) &ensp; · &ensp; [MyBatis Mapper 代理](https://github.com/solano33/my-mybatis/blob/master/src/main/java/org/apache/ibatis/binding/MapperProxy.java)
