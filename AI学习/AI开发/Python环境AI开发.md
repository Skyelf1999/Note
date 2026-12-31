# AI模型管理

### 本地模型管理ollama

> 在使用时，请先在本地启动ollama服务，例如：
>
> - windows：`ollama serve`
> - Linux：`sudo systemctl start ollama`

##### 基础API

- 查看可用模型：`ollama.list()`

	```python
	# 输出Ollama管理的模型
	def ollamaPrintModels():
	    response = ollama.list()
	
	    print("-" * 60)
	    print(f"已下载的模型列表 (共 {len(response.models)} 个)")
	    print("-" * 60)
	
	    for i, model in enumerate(response.models, 1):
	        # 格式化时间
	        modified_time = model.modified_at.strftime("%Y-%m-%d %H:%M:%S")
	
	        # 转换文件大小为GB
	        size_gb = model.size / (1024 ** 3)
	
	        print(f"\n[{i}] 模型名称: {model.model}")
	        # print(f"   • 最后修改: {modified_time}")
	        print(f"   • 文件大小: {size_gb:.2f} GB")
	        # print(f"   • 模型格式: {model.details.format}")
	        # print(f"   • 模型系列: {model.details.family}")
	        print(f"   • 参数量级: {model.details.parameter_size}")
	        # print(f"   • 量化级别: {model.details.quantization_level}")
	        # print(f"   • 摘要哈希: {model.digest[:16]}...")
	
	    print("\n")
	```

- 创建client对象：`client = ollama.Client(host='http://localhost:11434')`

	> 与模型的对话交互都由client实现

	- 列出可用模型：`client.list()`

	- 显示指定模型的信息：`client.show('模型名')`
	
	- 显示正在运行的模型：`client.ps()`

##### AI对话

- **对话消息类Message**

	- **角色**：`role: str`

	- **对话内容**：`content: Optional[str] = None`

	- 思考过程：`thinking: Optional[str] = None`

		> 只有在思考可用时展示

	- 图片：`images: Optional[Sequence[Image]] = None`

		> 用于多模态模型

	- 可用的工具：`tool_name: Optional[str] = None`

		```python
		# 和可用工具相关的对象
		class ToolCall(SubscriptableBaseModel):
		"""
		Model tool calls.
		"""
		
		class Function(SubscriptableBaseModel):
		  """
		  Tool call function.
		  """
		
		  name: str
		  'Name of the function.'
		
		  arguments: Mapping[str, Any]
		  'Arguments of the function.'
		
		function: Function
		'Function to be called.'
		
		tool_calls: Optional[Sequence[ToolCall]] = None
		"""
		Tools calls to be made by the model.
		  """
		```

- **对话**：`client.chat`

	```python
	modelName = 'deepseek-coder:6.7b'
	
	# messages参数是一个列表，其中每个字典至少包含role、content两个字段
	# role：user、assistant、system
	msgList = [ {'role':'user', 'content':'请介绍下自己'} ]
	
	# 获取AI回复
	response = client.chat(model=modelName, messages=msgList)
	
	# 输出回复
	print(response['message']['content'])
	```

	- 必要参数：

		- ai模型名称`model:str` 

		- 消息内容列表 `[ {'role':'user', 'content':'请介绍下自己'} ]`

			> 通过该参数，传递历史消息

	- 返回值response：ChatResponse类对象

		- 消息对象：`response['message'] : Message`

			> 主要成员：角色role、回复内容content

			```python
			class Message(SubscriptableBaseModel):
			  """
			  Chat message.
			  """
			
			  role: str
			  "Assumed role of the message. Response messages has role 'assistant' or 'tool'."
			
			  content: Optional[str] = None
			  'Content of the message. Response messages contains message fragments when streaming.'
			
			  thinking: Optional[str] = None
			  'Thinking content. Only present when thinking is enabled.'
			
			  images: Optional[Sequence[Image]] = None
			  """
			  Optional list of image data for multimodal models.
			
			  Valid input types are:
			
			  - `str` or path-like object: path to image file
			  - `bytes` or bytes-like object: raw image data
			
			  Valid image formats depend on the model. See the model card for more information.
			  """
			
			  tool_name: Optional[str] = None
			  'Name of the executed tool.'
			
			  class ToolCall(SubscriptableBaseModel):
			    """
			    Model tool calls.
			    """
			
			    class Function(SubscriptableBaseModel):
			      """
			      Tool call function.
			      """
			
			      name: str
			      'Name of the function.'
			
			      arguments: Mapping[str, Any]
			      'Arguments of the function.'
			
			    function: Function
			    'Function to be called.'
			
			  tool_calls: Optional[Sequence[ToolCall]] = None
			  """
			  Tools calls to be made by the model.
			  """
			```

- 示例

	```python
	# 创建ollama的client对象
	if 'ollamaClient' not in st.session_state: st.session_state['aiClient'] = ollama.Client(host='http://localhost:11434')
	
	# 通过Ollama获取本地大模型回答
	def getResponseByOllama(msg: str) -> ollama.ChatResponse:
	    modelName = st.session_state['modelName']   # 'deepseek-r1:1.5b'
	    msgList = [{'role': 'user', 'content': msgStr}]
	    print(f"发送内容：{msg}；\n\t\t等待{modelName}回复中………………………………")
	    
	    response = st.session_state['aiClient'].chat(model=modelName, messages=msgList)
	    return response
	```
	



### OpenAI

> OpenAI、langchain都支持 **通过api_key调用云端大模型**
>
> 各种调用示例可查询：https://bailian.console.aliyun.com/cn-beijing/?spm=5176.29619931.J_SEsSjsNv72yRuRFS2VknO.2.74cd10d7jEOgb6&tab=model#/model-market
>
> 基本流程：获取Clinet，调用模型，处理结果

##### 使用环境变量保存API

> 配置后，使用openai库时，不必再定义api_key

- windows：在环境变量-用户变量中新建`OPENAI_API_KEY`
- mac
	- `open .zshrc`
	- `export OPENAI_API_KEY="xxxxx"`

##### 基本调用

- 获取客户端：`client = OpenAI(api_key='', base_url='https://dashscope.aliyuncs.com/compatible-mode/v1')`

	- api_key：若配置了环境变量，可省略

	- base_url：模型服务商（OpenAI、阿里云、腾讯云等）的API接入地址

		> 若要使用本地ollama管理的模型，可修改为：http://localhost:11434/v1

- 调用模型：`client.chat.completions.create -> ChatCompletion | Stream[ChatCompletionChunk]`

  ```python
  '''
  	model：模型名
  	
  	messages:list
      	每条消息具有role、content两个字段
          role：system设定ai行为、上下文、规则，assistant代表ai回答，user为用户
          【可通过messages传递历史消息】
          【可通过system情景化ai】
          
      stream控制返回值是否是流式输出
  		True：返回Stream[ChatCompletionChunk]类型
  		False：返回ChatCompletion类型
  '''
  response = client.chat.completions.create(
      model="qwen-max",	# 可调用本地ollama管理的模型
      messages=[
          {"role": "system", "content": "You are a helpful assistant."},
          {"role": "user", "content": "你是谁？"},
      ],
      stream=True，
      temperature = 1.2
  )
  ```

- 处理结果

	- 对于流式输出Stream[ChatCompletionChunk]

	  ```python
	  '''
	  	print参数
	  	end：每一段之间用什么分隔
	  	flush：是否立刻刷新缓冲区
	  '''
	  # 内容：流式输出每个返回对象的.choices[0].delta.content
	  for chunk in response:
	      print(chunk.choices[0].delta.content, end="", flush=True)
	  ```
	
	- 对于普通返回ChatCompletion类型
		<img src="./Python%E7%8E%AF%E5%A2%83AI%E5%BC%80%E5%8F%91.assets/image-20260211120309227-1798435916688-1.png" alt="image-20260211120309227" style="zoom: 67%;" />

------







# Agent开发框架 Langchain

### 简介

<img src="./Python%E7%8E%AF%E5%A2%83AI%E5%BC%80%E5%8F%91.assets/image-20260213091547361-1798435916688-2.png" alt="image-20260213091547361" style="zoom:30%;" />

<img src="./Python%E7%8E%AF%E5%A2%83AI%E5%BC%80%E5%8F%91.assets/image-20261229174219992.png" alt="image-20261229174219992" style="zoom:100%;" />

##### 主要支持：简化Agent开发，自定义Agent的各个模块

- 大预言模型LLM
- 聊天模型：应用范畴的划分，专为对话功能优化的LLM
- 文本嵌入模型：将文本转换为向量

##### 主要依赖

```python
# 基础包langchain，新版本中部分内容在langchain_classic中
from langchain_classic.chains import ConversationChain
from langchain_classic.memory import ConversationBufferMemory

# 社区支持包langchain_community，提供更多第三方模型的调用
from langchain_community.llms import Tongyi

# ollama支持包，支持调用ollama管理的本地模型
import langchain-ollama

# 对各个模型的兼容SDK
import langchain-deepseek
import langchain-openai
import langchian-anthropic
```

##### 环境变量保存API

- 在环境变量-用户变量中新建`API_KEY`
- 获取：`api_key = os.getenv("API_KEY")`



### 基础Agent功能

> 文档：https://docs.langchain.com/oss/python/langchain/overview

##### 工具定义

> 输入、输出都是str的函数

##### 创建Agent

- 获取第三方模型

	```python
	from langchain_community.llms import Tongyi
	
	modelName = "qwen-max"  # plus,turbo,max
	api_key = os.getenv("OPENAI_API_KEY")
	modelOnline = Tongyi(model=modelName, api_key=api_key)
	```

- 获取本地Ollama管理的模型

	```python
	from langchain.agents import create_agent
	from langchain_ollama import ChatOllama
	
	# 定义Agent工具方法（部分模型不支持）
	def get_weather(city: str) -> str:
	    """Get weather for a given city."""
	    return f"It's always sunny in {city}!"
	
	
	print("创建agent")
	'''
		1. 简单创建时，直接传入"ollama:本地模型名称"
		2. 显示控制参数，使用 ChatOllama
	'''
	# model = "ollama:deepseek-r1:1.5b"
	model = ChatOllama(
	    model="deepseek-r1:1.5b",
	    base_url="http://localhost:11434",
	    temperature=0,
	    # 可选：让支持 reasoning 的模型单独返回思考内容
	    # reasoning=True,
	)
	
	agent = create_agent(
	    model=model,
	    # 有些模型不支持tools
	    # tools=[get_weather],
	    system_prompt="你是我的问答助手",
	)
	```
	

##### 向Agent发送消息

- **支持的 <u>input</u> 参数类型**

  > 无论是阻塞式还是流式，都需要 `input` 这个参数，传递主要的对话内容
  
  - 基本格式：dict
    ```python
    input = {
        # 消息列表
        # 元素：{"role":"角色", "content":"内容"}
        "messages": [
            {"role": "user", "content": "你是谁"}
        ]
    }
    ```
    
  - 身份`role`：system、assistant、user

- 阻塞式输出：`res:str = model.invoke()`

  - 参数
    ```python
    def invoke(
            self,
            input: InputT | Command | None,
            config: RunnableConfig | None = None,
            *,
            context: ContextT | None = None,
            stream_mode: StreamMode = "values",
            print_mode: StreamMode | Sequence[StreamMode] = (),
            output_keys: str | Sequence[str] | None = None,
            interrupt_before: All | Sequence[str] | None = None,
            interrupt_after: All | Sequence[str] | None = None,
            durability: Durability | None = None,
            control: RunControl | None = None,
            version: Literal["v1", "v2"] = "v1",
            **kwargs: Any,
        ) -> dict[str, Any] | Any:
    ```

  - 示例
    ```python
    inputDict = {
        # 消息列表
        "messages": [
            {"role": "user", "content": "你是谁"}
        ]
    }
    result = agent.invoke( input=inputDict )
    print(result["messages"][-1].content_blocks[-1]["text"])
    # 您好！我是由中国的深度求索（DeepSeek）公司开发的智能助手DeepSeek-R1。如您有任何任何问题，我会尽我所能为您提供帮助。
    ```

- 流式输出：`model.stream()`

  - 参数
    ```python
    def stream(
            self,
            input: InputT | Command | None,
            config: RunnableConfig | None = None,
            *,
            context: ContextT | None = None,
            stream_mode: StreamMode | Sequence[StreamMode] | None = None,
            print_mode: StreamMode | Sequence[StreamMode] = (),
            output_keys: str | Sequence[str] | None = None,
            interrupt_before: All | Sequence[str] | None = None,
            interrupt_after: All | Sequence[str] | None = None,
            durability: Durability | None = None,
            control: RunControl | None = None,
            subgraphs: bool = False,
            debug: bool | None = None,
            version: Literal["v1", "v2"] = "v1",
            **kwargs: Unpack[DeprecatedKwargs],
        ) -> Iterator[dict[str, Any] | Any]
    ```

  - 示例
    ```python
    response = modelOllama.stream(input=input)
    
    for chunk in response:
        print(chunk, end="|",flush=True)
    
    # ||||您好|！|我是|由|中国的|深度|求|索|（|Deep|Seek|）|公司|开发|的|智能|助手|Deep|Seek|-R|1|。|有关|模型|和|产品的|详细|内容|请|参考|官方|文档|。||
    ```

    


------





# Agent底层框架 LangGraph

> 比LangChain更加底层的开发框架
>
> 实现的依赖关系：Deep Agents --> LangChain --> LangGraph







# 简易对话应用开发streamlit

##### 示例程序

> 通过 `streamlit hello` 启动，代码循环执行

##### 基础方法

- 查看版本：`streamlit.__version__`

##### 内容绘制

> 需要在终端中，通过 `streamlit run 文件名.py` 运行
>
> 绘制内容按顺序从上到下（除了chat_input）

![image-20260204110147496](./Python%E7%8E%AF%E5%A2%83AI%E5%BC%80%E5%8F%91.assets/image-20260204110147496-1798435916689-3.png)

- 标题：`st.title("标题")`

- 基本段落内容：`st.write("段落内容")`

- 分割线：`st.divider()`

- **聊天框**：`msg = st.chat_input("请输入文本：")`

	> 默认渲染在最底部
	>
	> **输入完内容后按enter，会重新执行python代码**

- **聊天信息**：`st.chat_message('身份').markdown('内容')`

	- 身份：user、assistant、ai、human

- 等待提示

	```python
	with st.spinner("等待中……"): # 当以下内容时间间隔过长时，显示提示内容，否则渲染以下内容
	    # 通过Ollama获取大模型回答
	            # time.sleep(2)
	            modelName = st.session_state['modelName']
	            msgList = [{'role': 'user', 'content': msgStr}]
	            response = st.session_state['aiClient'].chat(model=modelName, messages=msgList)
	            role = response['message']['role']
	            answer = "[回复{}]\t你输入的内容为：{}".format(chatCount(),response['message']['content'])
	            st.chat_message(role).markdown(answer)
	```

##### 状态保存

> streamlit会循环执行python文件，因此无法用全局变量等方式保存状态、数据

- 数据结构：`st.session_state`

	> 字典

	- 存：`st.session_state['key'] = value`
	- 取：`st.session_state['key']`

- 使用示例：显示历史消息

	```python
	# 显示历史消息
	def showHistoryMessage():
	    history = st.session_state['historyMessage']
	    for msg in history:  # msg = {'role':role, 'message':msg}
	        st.chat_message(msg['role']).markdown(msg['message'])
	```

------







# AI模型使用

### 开发经验

##### 基本对话步骤



### 提示词prompt

##### json数据格式

- json对象：key是字符串，value可以是数字、字符串、列表、json对象或数组

	> json中，字符串必须用双引号

	```json
	{
	    "age": 11,
	    "name": "xxx",
	    "list": ["1", "2", "3"],
	    "obj": {"身高":100, "体重":70}
	}
	```

- json数组：[{}, {}, {}, ...]

##### 通过提示词进行简单预训练

- 可通过提供给模型简单的案例和其分类，进行情景化训练
- 用符号突出重点：[]、{}、'''内容'''

##### 典型任务1：特征提取与分类

- 基本思路：通过示例对模型进行简单的工作训练，再进行任务

- **信息提取**：让模型提取数据信息，**用特定格式回复**（比如json）

- 实现示例

	```python
	# 示例数据，用于预训练
	exampleClass = ['分类1', '分类2', ...]
	exampleData = [
	    {"question":"", "answer": {}或list },
		...
	]
	
	messages = []	# 保存对话内容
	
	# 初始化模型设定
	messages.append(
	    {
			'role':'system', 
	     	'content':f'你是……我给你信息，你将信息内容按照{exampleClass分类}，并以json字符串输出，若部分内容无法分类，则类别归为"无法分类"'
	    }
	)
	
	
	# 载入示例数据
	for data in exampleData:
		messages.append({'role':'user', 'content':data['question']})
		messages.append(
	 		{
				'role':'user', 
	          	'content': json.dumps(data['answer'], ensure_ascii=False)
			}
		)
	
	    
	# 新的问题
	newQuestions = ["问题1", "问题2", ...]
	
	
	#循环调用api，向模型提问
	for q in newQuestions:
	    response = client.chat.completions.create(
	   	 	model="qwen-max",
	    	messages=messages + [ {'role':'user', 'content':f'按照之前的示例，请总结信息：{q}'} ]
	    )
	    print(response.choices[0].message.content)
	```


##### 典型任务2：文本匹配



