> 参考教程：
>
> [1]: https://www.bilibili.com/video/BV14aNReMEpE/?spm_id_from=333.337.search-card.all.click&amp;vd_source=459e821b7a47255ab53f9ea758996b77	"deepseek本地部署教程—deepseek+ollama+chatbox—windows电脑deepseek本地私有化运行"
> [2]: https://www.bilibili.com/video/BV1tW42197za/?spm_id_from=333.1391.0.0&amp;vd_source=459e821b7a47255ab53f9ea758996b77	"超详细的WSL教程：Windows上的Linux子系统"
> [3]: https://www.bilibili.com/video/BV1h1VbzHER2?spm_id_from=333.788.videopod.episodes&amp;vd_source=459e821b7a47255ab53f9ea758996b77&amp;p=109	"黑马程序员Python+AI大模型零基础到项目实战，涵盖Python、Linux、LangChain、Ollama等，从大模型私有化部署到搭建聊天机器人一套通关"
>
> 



# 大模型基础理论

### 大模型

##### 大模型特点

- 规模、参数量大
- 预训练数据集广泛
- 适应性、灵活性
- 计算资源需求大

##### 大模型分类

- 大语言模型LLM

- 多模态模型：计算机视觉模型、音频处理模型……

  > 同时处理来自**不同感知通道**的数据（文本、图像、音频、视频）

##### 训练阶段

- 预训练：补全
- 监督微调 SFT
- 基于反馈的强化学习 RLHF

##### 训练思想与方法

- zero-shot思想：训练阶段不存在与测试阶段完全相同的类别，但模型可用已有知识推广到新类别上
- few-shot思想：学习一定类别的大量数据后，对于新的类别，只需少样本学习
  <img src="AI模型基础.assets/image-20260211152654805.png" alt="image-20260211152654805" style="zoom:40%;" /> 

##### 工作流程 

- 分词化 Tokenization 与词表映射：将文本元素转化为token id的组合

- 生成文本：根据给出的文本，**按照概率预测** 下一个token

  > 自回归：根据概率最大原则不断生成，直到输出特殊token或输出长度达到阈值

##### 常用大模型

|                      |                                    |
| -------------------- | ---------------------------------- |
| qwen-max             | 阿里通义千问2.5系列llm             |
| qwen3-max            | Qwen3，聊天模型                    |
| qwen-plus            | Qwen3，可切换思考、非思考模式      |
| qwen-turbo           | Qwen3，参数量更少                  |
| deepseek-r1:1.5b、8b | ds本地蒸馏模型                     |
| deepseek-coder:6.7b  | ds本地蒸馏模型，更擅长回答编程问题 |



### AI Agent 智能体

> 基于LLM，但 **能够感知环境、自主决策、联网搜索最新的数据**

<img src="./AI模型基础.assets/image-20261231110944695.png" alt="image-20261231110944695" style="zoom:50%;" />

##### 功能构成

![image-20261231225527173](./AI模型基础.assets/image-20261231225527173.png)

- 记忆：执行任务的上下文
- 规划
  - 子任务拆解：思维链CoT、思维树技术ToT（加上BFS、DFS）
  - 任务反思与改进
- 工具：为Agent配备工具API，如计算器、搜索工具、代码执行器等
- 行动
- 工作流程：感知、规划、行动、观察

##### 框架与策略分析

- Plan-and-execute
  - 特点：先规划，然后执行，适用于复杂项目管理、多步决策


- Self-Ask

- Thinking and Self-Refection

- 增强框架ReAct

  > https://react-lm.github.io/
  >
  > 推理+行动（搜索）



### RAG

##### 基本概念

- LLM大模型缺陷：知识过时、缺失，幻觉问题（生成看似合理但错误的结果），数据安全性
- 解决方案：增强生成技术RAG，**检索外部文档提升质量**
- 工作流程：将用户问题与检索出的外部资料一并提供给模型
  ![image-20260213094659163](AI模型基础.assets/image-20260213094659163.png)
  ![image-20260213095440272](AI模型基础.assets/image-20260213095440272.png)
  - 索引
    - 提取文本，切分为标准长度的文本块chunk
    - 进行嵌入**向量化embedding**，存储于向量数据库vector database
  - 检索：将用户输入**向量化**，通过相似度匹配，从数据库中**检索出最相关的chunk**
  - 生成：将检索到的chunk与用户输入，**共同构成生成用的prompt**，输入LLM进行生成

##### 文本向量化

- 基本概念：将文字的**语义信息**，转换为**固定长度的数字列表**，使模型能够理解含义并进行相似度计算
  <img src="AI模型基础.assets/image-20260213135110517.png" alt="image-20260213135110517" style="zoom:33%;" />

  - 维度：维度越高，向量中的数字越多，特征越细致

- 余弦相似度算法：
  $$
  \cos<\overrightarrow{a},\overrightarrow{b}>={{\displaystyle\frac{\overrightarrow{a}\bullet\overrightarrow{b}}{\left|\left|a\right|\right|\times\left|\left|b\right|\right|}}}
  $$
  





