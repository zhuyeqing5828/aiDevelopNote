# MCP 协议规范和解释
## 定义 
MCP (Model Communication Protocol) 是一种用于AI模型通信的开放协议，旨在标准化不同AI模型和服务之间的交互方式。<br>
MCP协议定义了消息格式、传输机制和安全要求，促进了AI生态系统的互操作性和扩展性。  
MCP 在AI与组件通信的关系如下![MCP组件关联图](mcp-simple-diagram.jpg)
## 术语与定义
* Host: 运行AI模型的服务器或服务。控制管理调用客户端示例
* CLient: 每个客户端由主机创建并维护一个隔离的服务器连接
* Server: 服务器提供专门的上下文和功能(如 资源,工具,提示)
他们之间的关系如下图所示 ![MCP组件关联图](mcp-components-relation.jpg)
其客户端与服务端通信时序如下![MCP通讯时序图](MCP时序图.jpg)

## 设计原则
MCP 建立在几个关键的设计原则之上，这些原则决定了其架构和实现:  
* 服务器应该非常容易构建  
* 服务器应该高度可组合
* 服务器仅接受必要的上下文信息,服务器之间互相隔离
*

## 协议消息格式
MCP使用[JsonRPC2.0](JsonRPC2.0协议规范.md) 作为消息封装协议,在此基础上做如下调整:  
* 必须使用UTF-8 编码
* id 不能为null  
* 在一个 session 中,id 必须唯一  
* 参数名 \_meta 为保留参数,允许其在交互中附加额外的元数据,其结构为Object,其属性遵循如下规则:  
    * 参数名由 前缀(可选)+名称 组成
	* 前缀(可选): 一些列由"." 分隔的标签,以"/"结尾  
	* 标签 : 必须以字母开头和结尾（结尾也可以是数字），内部可以包含字母、数字或连字符"-".  
	* 保留前缀 : 以 modelcontextprotocol 或 mcp 开头的标签
	* 名称: 由字母,数字,下划线"__",连字符"-",点"."组成,必须以字母或数字开头或结尾

## 协议生命周期
> 原文链接 https://modelcontextprotocol.io/specification/2025-06-18/basic/lifecycle  

MCP 协议生命周期分为三个阶段: 初始化(initilize), 操作(operation), 关闭(shutdown). 具体阶段参考如下:

```mermaid  theme={null}
sequenceDiagram
    participant Client as 客户端
    participant Server as 服务器

    Note over Client,Server: 初始化阶段
    activate Client
    Client->>+Server: 初始化请求
    Server-->>Client: 初始化响应
    Client--)Server: 已初始化通知

    Note over Client,Server: 操作阶段
    rect rgb(200, 220, 250)
        note over Client,Server: 正常协议操作
    end

    Note over Client,Server: 关闭阶段
    Client--)-Server: 断开连接
    deactivate Server
    Note over Client,Server: 连接已关闭
```

#### 核心要点:
1. 严格的顺序性：必须按初始化→操作→关闭的顺序执行
2. 协商驱动：所有功能基于双方协商的能力
3. 版本兼容性：支持灵活的版本协商机制
4. 健壮性设计：包含超时、错误处理和优雅关闭机制

#### 初始化
必需的首个交互，包含三个步骤：
1. 客户端发送初始化请求：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {
      "roots": {"listChanged": true},
      "sampling": {},
      "elicitation": {}
    },
    "clientInfo": {
      "name": "ExampleClient",
      "title": "Example Client Display Name", 
      "version": "1.0.0"
    }
  }
}
```
2. 服务器响应初始化请求：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2024-11-05",
    "capabilities": {
      "prompts": {"listChanged": true},
      "resources": {"subscribe": true, "listChanged": true},
      "tools": {"listChanged": true},
      "logging": {}
    },
    "serverInfo": {
      "name": "ExampleServer",
      "title": "Example Server Display Name",
      "version": "1.0.0"
    },
    "instructions": "Optional instructions for the client"
  }
}
```
3. 客户端发送已初始化通知：
```json
{
  "jsonrpc": "2.0",
  "method": "initialized"
}
```
参数解读:
* capabilities 客户端或服务端可提供的能力:具体能力列表如下:

| 类别      | 能力             | 描述          |
| ------- | -------------- | ----------- |
| **客户端** | `roots`        | 提供文件系统根目录   |
|         | `sampling`     | 支持 LLM 采样请求 |
|         | `elicitation`  | 支持服务器征询请求   |
|         | `experimental` | 非标准实验性功能    |
| **服务器** | `prompts`      | 提供提示模板      |
|         | `resources`    | 提供可读资源      |
|         | `tools`        | 暴露可调用工具     |
|         | `logging`      | 结构化日志消息     |
|         | `completions`  | 参数自动补全      |
其中 若 `"listChanged":true` 则当发生变更时会通知对方

## 协议传输方式
> 原文链接 https://modelcontextprotocol.io/specification/2025-06-18/basic/transports

MCP 使用 JSON-RPC 编码消息，必须采用 UTF-8 编码。当前定义两种标准传输机制:    
* stdio (基于标准输入输出流通信)  
* Streamable HTTP (基于HTTP的流式通信)  
同时也支持自定义传输方式  
### stdio 基于标准输入输出流通信.
#### 工作方式：
* 客户端将 MCP 服务器作为子进程启动  
* 服务器从 stdin 读取 JSON-RPC 消息，向 stdout 写入消息  
* 消息通过换行符分隔，不能包含嵌入的换行符  
* stderr 可用于日志记录，客户端可选择处理  
#### 约束条件：
* 服务器不得向 stdout 写入非 MCP 消息内容
* 客户端不得向 stdin 写入非 MCP 消息内容
### 通信协议时序图
``` mermaid  theme={null}
sequenceDiagram
    participant Client as 客户端
    participant Server Process as 服务器进程

    Client->>+Server Process: 启动子进程
    loop 消息交换
        Client->>Server Process: 写入标准输入
        Server Process->>Client: 写入标准输出
        Server Process--)Client: 在标准错误上输出可选日志
    end
    Client->>Server Process: 关闭标准输入，终止子进程
    deactivate Server Process
```
### Streamable HTTP 基于HTTP的流式通信.
#### 核心要点
* 服务其要做必要的验证避免非授权的访问  
* 初始话成功后客户端必须在每个请求中包含 `Mcp-Session-Id`
* 客户端可以通过POST请求发送通知或请求,服务器可以通过单一HTTP响应或SSE流响应  
* 客户端也可以通过GET请求发送请求,服务器必须通过SSE流响应
* 单一请求请求响应格式为 application/json,SSE流格式为 text/event-stream  
* 当一个`Mcp-session-Id`持有多个SSE 链接时,服务器一个通知/响应只能发送到其中一个链接 
* 默认支持OAUTH2.0,也可以支持其他认证机制
#### 通信时序图
```mermaid  theme={null}
sequenceDiagram
    participant Client as 客户端
    participant Server as 服务器

    note over Client, Server: 初始化阶段

    Client->>+Server: POST 初始化请求
    Server->>-Client: 初始化响应<br>Mcp-Session-Id: 1868a90c...

    Client->>+Server: POST 已初始化通知<br>Mcp-Session-Id: 1868a90c...
    Server->>-Client: 202 已接受

    note over Client, Server: 客户端请求
    Client->>+Server: POST ... 请求 ...<br>Mcp-Session-Id: 1868a90c...

    alt 单一HTTP响应
      Server->>Client: ... 响应 ...
    else 服务器打开SSE流
      loop 当连接保持打开时
          Server-)Client: ... 来自服务器的SSE消息 ...
      end
      Server-)Client: SSE事件: ... 响应 ...
    end
    deactivate Server

    note over Client, Server: 客户端通知/响应
    Client->>+Server: POST ... 通知/响应 ...<br>Mcp-Session-Id: 1868a90c...
    Server->>-Client: 202 已接受

    note over Client, Server: 服务器请求
    Client->>+Server: GET<br>Mcp-Session-Id: 1868a90c...
    loop 当连接保持打开时
        Server-)Client: ... 来自服务器的SSE消息 ...
    end
    deactivate Server
```
## capabilities 能力列表
### Client 客户端
#### roots 根目录
MCP Roots 提供标准化方式，让客户端向服务器暴露文件系统"根目录"。Roots 定义了服务器在文件系统中操作的边界，使服务器能够了解它们可以访问哪些目录和文件。  
支持变更后通知  
> 参考文档 https://modelcontextprotocol.io/specification/2025-06-18/client/roots/
#### Sampling 采样
该能力允许服务端请求客户端发起AI会话.会话消息格式类似于OpenAI的ChatCompletion请求.
>参考文档 https://modelcontextprotocol.io/specification/2025-06-18/client/sampling/
#### Elicitation 征询
该能力允许服务端向使用客户端的用户发起询问请求,以获取所需的信息.  
相关请求信息由用户输入,服务端**不要** 请求敏感信息,终端界面要告知请求信息的服务和用途.  
一次征询请求可以包含多个问题,每个问题可以有不同的类型(文本,选择,文件等).
>参考文档 https://modelcontextprotocol.io/specification/2025-06-18/client/elicitation/
### Service 服务端
#### Prompts 提示模板
MCP Prompts 能力允许服务器向客户端公开可用的提示模板列表.该列表用于用户界面,帮助用户选择和填充提示模板.  
eg:
```shell
> /code_view print("helloWord")
------
Please review this Python code: " print("helloWorld")"
------
(Ai response....)
```
> 参考文档 https://modelcontextprotocol.io/specification/2025-06-18/server/prompts/
#### Resources 资源
MCP Resources 能力允许服务器向客户端公开可用的资源列表.资源可以是文件,数据库架构等特定信息  
每个资源都有一个唯一的URI标识
服务端可通过 `resources.subcribe:true` 声明支持单个资源变更后通知客户端  
可通过 `resources/templates/list` 获取资源模板列表,客户端可使用模板列表用于会话补全  
> 参考文档 https://modelcontextprotocol.io/specification/2025-06-18/server/resources/
#### Tools 工具
MCP Tools 能力允许服务器向客户端公开可用的工具列表.工具的能力由服务端提供,客户端可以调用这些工具来执行特定任务. 
工具被设计为模型使用,意味着米熊可以自动发现并调用工具,而不需要用户手动触发.  
> 参考文档 https://modelcontextprotocol.io/specification/2025-06-18/server/tools
### 通用能力
#### Logging 日志
MCP Logging 能力允许客户端和服务器交换结构化日志消息.这些日志消息可以包含调试信息、错误报告和其他诊断数据.  
日志消息可以按不同的级别分类,如 info、warning、error 等. 
> 参考文档 https://modelcontextprotocol.io/specification/2025-06-18/server/utilities/logging
#### Completions 参数自动补全
MCP Completions 能力允许服务器向客户端公开可用的参数补全,以帮助用户更高效地填写请求参数.
> 参考文档 https://modelcontextprotocol.io/specification/2025-06-18/server/utilities/completion
#### Pagination 分页
MCP Pagination 能力允许客户端和服务器处理分页数据,以支持大数据集的高效传输和显示.
> 参考文档 https://modelcontextprotocol.io/specification/2025-06-18/server/utilities/pagination

> 参考文档 https://modelcontextprotocol.io/specification/2025-06-18
