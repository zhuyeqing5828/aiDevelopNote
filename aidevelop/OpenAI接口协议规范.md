
## 概述
OpenAI API提供了一系列RESTful接口，用于访问各种AI模型能力，包括文本生成、图像生成、语音处理等。市场上绝大部分AI服务提供商都会提供对该接口协议的兼容支持.

## 基础信息
- **协议类型**: HTTPS
- **认证方式**: Bearer Token
- **基础URL**: `https://api.openai.com/v1`

## 认证
添加如下请求头:  
```bash
Authorization: Bearer YOUR_API_KEY
```
> YOU_API_KEY 为令牌,需要相关AI服务方提供  
> 不同AI服务放可能额外的认证需求

## 响应头信息(通常用于追踪和测试)
### API 元信息
* openai-organization: 请求关联的组织ID
* openai-processing-ms: API请求处理耗时（毫秒）
* openai-version: 本次请求使用的REST API版本（当前为2020-10-01）
* x-request-id: 本次API请求的唯一标识符（用于问题排查）

### 速率限制信息

* x-ratelimit-limit-requests: 请求次数限制总量
* x-ratelimit-limit-tokens: Token数量限制总量
* x-ratelimit-remaining-requests: 剩余可用请求次数
* x-ratelimit-remaining-tokens: 剩余可用Token数量
* x-ratelimit-reset-requests: 请求次数限制重置时间
* x-ratelimit-reset-tokens: Token数量限制重置时间

## 主要接口

### 1. 聊天对话接口
**端点**: `POST /chat/completions`

**请求参数**:
```json
{
  "model": "gpt-4",
  "messages": [
    {"role": "system", "content": "系统提示"},
    {"role": "user", "content": "用户输入"}
  ],
  "temperature": 0.7,
  "max_tokens": 1000,
  "stream":false
}
```

**响应示例**:
```json
{
  "id": "chatcmpl-xxx",
  "object": "chat.completion",
  "created": 1677652288,
  "model": "gpt-4",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "回复内容"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 10,
    "completion_tokens": 20,
    "total_tokens": 30
  }
}
```

重要参数说明:
* message.role 该会话角色,支持如下四种角色
    * *system**: 设置AI的行为模式和知识边界
    - **user**: 提供用户输入和问题
    - **assistant**: 记录AI的历史回复
    - **tool**: 提供外部工具执行结果
* ***temperature**：
    - 低值(0.1-0.3): 确定性输出，适合代码生成
    - 中值(0.5-0.7): 平衡创造性和一致性
    - 高值(0.8-1.2): 创造性输出，适合故事生成

* ***max_tokens**： 控制生成文本的最大长度
* stream : 如果设置为 true 将会以 SSE（server-sent events）的形式以流式发送消息增量。消息流以 `data: [DONE]` 结尾。
```json
data: {"id": "chatcmpl-123", "object": "chat.completion.chunk", "created": 1677652288, "model": "gpt-4", "choices": [{"index": 0, "delta": {"role": "assistant"}, "finish_reason": null}]}

data: {"id": "chatcmpl-123", "object": "chat.completion.chunk", "created": 1677652288, "model": "gpt-4", "choices": [{"index": 0, "delta": {"content": "人工"}, "finish_reason": null}]}

data: {"id": "chatcmpl-123", "object": "chat.completion.chunk", "created": 1677652288, "model": "gpt-4", "choices": [{"index": 0, "delta": {"content": "智能"}, "finish_reason": null}]}

data: {"id": "chatcmpl-123", "object": "chat.completion.chunk", "created": 1677652288, "model": "gpt-4", "choices": [{"index": 0, "delta": {"content": "的"}, "finish_reason": null}]}

data: {"id": "chatcmpl-123", "object": "chat.completion.chunk", "created": 1677652288, "model": "gpt-4", "choices": [{"index": 0, "delta": {"content": "发展"}, "finish_reason": null}]}

data: {"id": "chatcmpl-123", "object": "chat.completion.chunk", "created": 1677652288, "model": "gpt-4", "choices": [{"index": 0, "delta": {"content": "历史"}, "finish_reason": null}]}

data: {"id": "chatcmpl-123", "object": "chat.completion.chunk", "created": 1677652288, "model": "gpt-4", "choices": [{"index": 0, "delta": {"content": "可以"}, "finish_reason": null}]}

data: {"id": "chatcmpl-123", "object": "chat.completion.chunk", "created": 1677652288, "model": "gpt-4", "choices": [{"index": 0, "delta": {"content": "追溯"}, "finish_reason": null}]}

data: {"id": "chatcmpl-123", "object": "chat.completion.chunk", "created": 1677652288, "model": "gpt-4", "choices": [{"index": 0, "delta": {"content": "。"}, "finish_reason": null}]}

data: {"id": "chatcmpl-123", "object": "chat.completion.chunk", "created": 1677652288, "model": "gpt-4", "choices": [{"index": 0, "delta": {}, "finish_reason": "stop"}]}

data: [DONE]
```

### 2.多轮聊天对话
  需要在请求参数 messages 中保留之前的对话记录,请求结构示例如下:
```json 
{
  "model": "gpt-4",
  "messages": [
    {
      "role": "system",
      "content": "你是一个有帮助的助手"
    },
    {
      "role": "user",
      "content": "你好"
    },
    {
      "role": "assistant",
      "content": "你好！有什么可以帮助你的吗？"
    },
    {
      "role": "user",
      "content": "今天天气怎么样？"
    },
    {
      "role": "assistant",
      "content": "我无法获取实时天气信息，请查看天气预报应用。"
    },
    {
      "role": "user",
      "content": "那你能做什么？"
    }
  ],
  "temperature": 0.7,
  "max_tokens": 500
}
```
响应示例与单轮响应示例类似
### 3.包含工具调用的聊天对话

请求示例
```json
{
  "model": "gpt-4",
  "messages": [
    {
      "role": "system",
      "content": "你是一个有帮助的助手，可以使用工具来获取信息"
    },
    {
      "role": "user",
      "content": "北京今天的天气怎么样？"
    },
    {
      "role": "assistant",
      "content": null,
      "tool_calls": [
        {
          "id": "call_123",
          "type": "function",
          "function": {
            "name": "get_weather",
            "arguments": "{\"city\": \"北京\"}"
          }
        }
      ]
    },
    {
      "role": "tool",
      "tool_call_id": "call_123",
      "content": "{\"city\": \"北京\", \"temperature\": \"25°C\", \"condition\": \"晴朗\"}"
    },
    {
      "role": "assistant",
      "content": "北京今天天气晴朗，温度25°C，是个好天气。"
    },
    {
      "role": "user",
      "content": "那上海呢？"
    }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "获取指定城市的天气信息",
        "parameters": {
          "type": "object",
          "properties": {
            "city": {
              "type": "string",
              "description": "城市名称"
            }
          },
          "required": ["city"]
        }
      }
    }
  ],
  "tool_choice": "auto",
  "temperature": 0.7,
  "max_tokens": 1000
}
```

响应示例
```json
{
  "id": "chatcmpl-9A...",
  "object": "chat.completion",
  "created": 1712345678,
  "model": "gpt-4",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": null,
        "tool_calls": [
          {
            "id": "call_abc123",
            "type": "function",
            "function": {
              "name": "get_weather",
              "arguments": "{\"city\": \"北京\"}"
            }
          }
        ]
      },
      "finish_reason": "tool_calls"
    }
  ],
  "usage": {
    "prompt_tokens": 85,
    "completion_tokens": 25,
    "total_tokens": 110
  }
}
```

其中 tool_calls 定义了方法调用要求,一次响应可以要求多个方法调用.
## 错误码
| 状态码 | 说明 |
|--------|------|
| 400 | 请求参数错误 |
| 401 | 认证失败 |
| 429 | 请求频率限制 |
| 500 | 服务器内部错误 |

## 使用限制
- 请求频率限制：根据API密钥类型不同
- Token限制：每个模型有最大token限制
- 并发请求：通常允许一定数量的并发请求

## 最佳实践
1. 合理设置temperature参数控制输出随机性
2. 使用max_tokens限制响应长度
3. 实现错误重试机制
4. 监控token使用量控制成本

## 相关链接
- [官方文档](https://platform.openai.com/docs/api-reference)
- [API密钥管理](https://platform.openai.com/account/api-keys)
