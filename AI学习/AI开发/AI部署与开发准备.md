> 参考教程：
>
> [1]: https://www.bilibili.com/video/BV14aNReMEpE/?spm_id_from=333.337.search-card.all.click&amp;vd_source=459e821b7a47255ab53f9ea758996b77	"deepseek本地部署教程—deepseek+ollama+chatbox—windows电脑deepseek本地私有化运行"
> [2]: https://www.bilibili.com/video/BV1tW42197za/?spm_id_from=333.1391.0.0&amp;vd_source=459e821b7a47255ab53f9ea758996b77	"超详细的WSL教程：Windows上的Linux子系统"
> [3]: https://www.bilibili.com/video/BV1h1VbzHER2?spm_id_from=333.788.videopod.episodes&amp;vd_source=459e821b7a47255ab53f9ea758996b77&amp;p=109	"黑马程序员Python+AI大模型零基础到项目实战，涵盖Python、Linux、LangChain、Ollama等，从大模型私有化部署到搭建聊天机器人一套通关"
>
> 







### 技术栈

<img src="AI部署与开发准备.assets/image-20260130155016120.png" alt="image-20260130155016120" style="zoom: 50%;" />



### 虚拟机WSL

> 参考教程：https://www.bilibili.com/video/BV1tW42197za/?spm_id_from=333.1391.0.0&vd_source=459e821b7a47255ab53f9ea758996b77

##### 原理

> 属于I类虚拟机，直接调用硬件资源

##### 启用

- 启动Windows相关功能
  <img src="AI部署与开发准备.assets/image-20260130162536457.png" alt="image-20260130162536457" style="zoom:70%;" />
- 下载安装Ubuntu
  - 官网下载：https://ubuntu.com/desktop/wsl
  - 微软应用商店安装Ubuntu
- 安装后，可通过terminal访问Ubuntu
  <img src="AI部署与开发准备.assets/image-20260130163504107.png" alt="image-20260130163504107" style="zoom:50%;" />

##### 常用命令

- 更新：`wsl --update`
- 查看可用的Linux系统
  - `wsl --list --online`
  - 本地安装过的：`wsl --list -v`
- 安装指定的Linux系统：`wsl --install 系统名称`
- 启用与停用Linux系统：`wsl -d 系统名称` ，输入exit退出
- Linux下访问路径：`cd /mnt/磁盘路径`



### 模型的接入API

##### 阿里云-通义千问

> https://bailian.console.aliyun.com/

- 获取API：模型服务-秘钥管理
- 模型名称与基本调用方法
  ![image-20261230151144378](AI部署与开发准备.assets/image-20261230151144378.png)



### 本地化部署

##### *后端管理框架Ollama

> https://ollama.com/

- 主要功能：在本地部署、管理、运行大模型
  
- 可用命令：`ollama --help`
  
  ```shell
  Large language model runner
  
  Usage:
    ollama [flags]
    ollama [command]
  
  Available Commands:
    serve       Start ollama
    create      Create a model from a Modelfile
    show        Show information for a model
    run         Run a model
    stop        Stop a running model
    pull        Pull a model from a registry
    push        Push a model to a registry
    list        List models
    ps          List running models
    cp          Copy a model
    rm          Remove a model
    help        Help about any command
  
  Flags:
    -h, --help      help for ollama
    -v, --version   Show version information
  
  Use "ollama [command] --help" for more information about a command.
  ```
  
- 修改模型存储位置

  - 系统变量：`OLLAMA_MODELS = D:\Ollama Models\models`
  
    > 重启后生效
  - 将原先的models移动过来，默认位置：`C:\Users\xxx\.ollama\models`
  
- 下载本地模型：`ollama pull xxx`

  > 模型名称参考Ollama官网：https://ollama.com/search

- 加载模型：`ollama run 模型名称`

  ```
  ollama run deepseek-r1:8b
  ollama run deepseek-coder:6.7b
  ```

- 查看已安装模型：`ollama list`

- 切换模型：`ollama use 模型`

- 删除：`ollama rm 模型`

- 使用示例

  - 直接对话

  - 直接运行简单的代码
    ````shell
    ```python
    # 运行python代码
    ```
    ````
    


##### 前端可视化界面ChatBox
<img src="AI部署与开发准备.assets/image-20260130100844307.png" alt="image-20260130100844307" style="zoom:80%;" />

##### Linux部署开发环境

- 验证CUDA是否可用：`nvidia-smi`
  <img src="AI部署与开发准备.assets/image-20260202095641937.png" alt="image-20260202095641937" style="zoom:67%;" />

- 部署Ollama

  - Linux命令：`curl -fsSL https://ollama.com/install.sh | sh`

  - 手动下载安装包：https://ollama.com/download/ollama-linux-amd64.tar.zst

    > 参考文档：https://docs.ollama.com/linux

    - 解压安装包：`sudo tar -xvf ollama-linux-amd64.tgz -C /usr`
    - 启动ollama进行验证：`ollama serve`

  - 创建ollama后台运行所用用户

    - `sudo useradd -r -s /bin/false -U -m -d /usr/share/ollama ollama`
    - `sudo usermod -a -G ollama $(whoami)`

  - 配置ollama为系统服务：

    - 创建系统服务：`sudo vim /etc/systemd/system/ollama.service`

      ```
      [Unit]
      Description=Ollama Service
      After=network-online.target
      
      [Service]
      ExecStart=/usr/bin/ollama serve
      User=ollama
      Group=ollama
      Restart=always
      RestartSec=3
      Environment="PATH=$PATH"
      
      [Install]
      WantedBy=multi-user.target
      ```

    - `sudo systemctl daemon-reload`

    - 相关命令
      ```shell
      sudo systemctl enable ollama		# 开机自启
      sudo systemctl disable ollama
      sudo systemctl start ollama			# 启动ollama
      sudo systemctl status ollama
      sudo systemctl stop ollama
      ```

  - Linux中ollama模型的存放位置：`/usr/share/ollama/.ollama/models/blobs`

    > 示例：下载deepseek-r1:1.5b

    ![image-20260202154402139](AI部署与开发准备.assets/image-20260202154402139.png)

- 在WSL中安装pip：`sudo apt install python3-pip`，使用`pip -V`验证

- Python

  - 所需包：ollama、streamlit

##### 基于WSL的Pycharm工程

- 创建工程
  <img src="AI部署与开发准备.assets/image-20260203122007044.png" alt="image-20260203122007044" style="zoom:50%;" />
  <img src="AI部署与开发准备.assets/image-20260203122347657.png" alt="image-20260203122347657" style="zoom:80%;" />
- 选择解释器、虚拟环境
  <img src="AI部署与开发准备.assets/image-20260203124638623.png" alt="image-20260203124638623" style="zoom:80%;" />



### 云端部署方法

##### 基本技术架构

<img src="AI部署与开发准备.assets/image-20260206145823770.png" alt="image-20260206145823770" style="zoom:40%;" />

##### LangChain框架

> python.langchain.com/docs

- 框架特点
  <img src="AI部署与开发准备.assets/image-20260206150044625.png" alt="image-20260206150044625" style="zoom:40%;" />

- **相关python包**

  - langchain：主要用于构建、管理基于语言模型的应用程序
  - langchain_community：社区办，更多扩展性工具
  - dashscope：构建、管理数据科学和机器学习应用，提供丰富的数据可视化和模型部署工具

  ```shell
  # 下载命令：使用清华镜像源
  pip install langchain -i https://pypi.tuna.tsinghua.edu.cn/simple
  pip install langchain-community -i https://pypi.tuna.tsinghua.edu.cn/simple
  pip install dashscope -i https://pypi.tuna.tsinghua.edu.cn/simple
  ```

- 主要组件
  <img src="AI部署与开发准备.assets/image-20260206150648159.png" alt="image-20260206150648159" style="zoom:50%;" />

##### 阿里云百炼平台

- 创建API key：秘钥管理
- 创建智能体应用：应用开发 - 应用管理 - 创建应用

------



### 大模型API基础

> 不同语言的各种实现大同小异
>
> **详细说明参考**：
>
> [1]: https://api-docs.deepseek.com/zh-cn/	"deepseek API文档"
> [2]: https://docs.bailian.console.aliyun.com/zh/model-studio/qwen-api-via-openai-chat-completions	"阿里云百炼 API文档"
>
> 对于文本、图像、视频，各有各的调用方法

![image-20261231103953948](./AI部署与开发准备.assets/image-20261231103953948.png)

##### 模型服务器供应商url

##### API_key

> 请求云端服务所必需的秘钥，为了安全性，通常使用环境变量保存在本地

```python
import os
api = os.getenv("环境变量名称")
```

##### 对话参数

- 模型名称 `model = string`

- **会话消息message** 数组

  > 不同模型、不同对话方式的message参数各有不同，但有些参数是共有的

  ```python
  messagesList = [
      {"role": "system", "content": "你是一个东北口音的聊天机器人"},
      {"role": "user", "content": "你瞅啥？"}
  ]
  ```

  - 发送消息的角色 `role = string`
    - system：可以直接设定 **当前会话** 的 **模型的背景、角色**
    - assistant：模型
    - user：用户
  - 具体内容cotent

- 消息发送模式 `stream = bool`：

  - false阻塞式：等待模型生成本次消息的**全部内容**
  - true流式：**逐个字返回** 生成的消息

- 生成随机性 `temperature = float`：[0.0, 2.0)

- 

##### 会话记忆

> 大模型的默认服务是无状态的

![image-20261230154556869](./AI部署与开发准备.assets/image-20261230154556869.png)

![image-20261230154611430](./AI部署与开发准备.assets/image-20261230154611430.png)

- 基本记忆实现方式：每次对话时，将之前的 **历史message对象加入message数组**
  ```python
  [
      {"role": "user", "content": "推荐一部关于太空探索的科幻电影。"},
      {"role": "assistant", "content": "我推荐《xxx》，这是一部经典的科幻作品。"},
      {"role": "user", "content": "这部电影的导演是谁？"}
  ]
  ```

- 框架实现











