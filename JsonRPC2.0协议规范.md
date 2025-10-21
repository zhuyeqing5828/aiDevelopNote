## 概述

JSON-RPC 2.0 是一个轻量级的远程过程调用协议，使用 JSON 格式进行数据交换。该协议与传输无关，可以在 socket、HTTP 等多种传输协议上使用。

## 基本概念

### 请求对象

客户端向服务端发送请求，包含以下成员：

| 成员       | 类型                   | 描述          |
| -------- | -------------------- | ----------- |
| jsonrpc  | String               | 必须为 "2.0"   |
| method   | String               | 要调用的方法名     |
| params** | Array 或 Object       | 可选的参数值      |
| id*      | Number、String 或 Null | 请求ID，用于匹配响应 |
>* id 若为Number 推荐使用整数.不建议使用 Null 作为id. 当id 为定义是为客户端向服务端发送的通知. 
>** 参数传递方式参考[参数传递方式](#参数传递方式)

**示例：**
```json
{
  "jsonrpc": "2.0",
  "method": "subtract",
  "params": [42, 23],
  "id": 1
}
```

### 响应对象

服务端返回的响应，包含以下成员：

| 成员      | 类型                   | 描述        |
| ------- | -------------------- | --------- |
| jsonrpc | String               | 必须为 "2.0" |
| result  | Any                  | 成功时的方法返回值 |
| error   | Object               | 失败时的错误信息  |
| id      | Number、String 或 Null | 对应请求的ID   |

**成功响应示例：**

```json
{
  "jsonrpc": "2.0",
  "result": 19,
  "id": 1
}
```


### 错误对象

错误响应包含的 error 对象结构：

| 成员      | 类型     | 描述        |
| ------- | ------ | --------- |
| code    | Number | 错误码       |
| message | String | 错误描述      |
| data    | Any    | 可选的附加错误信息 |

**错误响应示例：**

```json

{
  "jsonrpc": "2.0",
  "error": {
    "code": -32601,
    "message": "Method not found"
  },
  "id": 1
}
```



## 标准错误码

| 错误码              | 含义               | 描述           |
| ---------------- | ---------------- | ------------ |
| -32700           | Parse error      | 无效的JSON      |
| -32600           | Invalid Request  | 不是有效的请求对象    |
| -32601           | Method not found | 方法不存在或不可用    |
| -32602           | Invalid params   | 无效的方法参数      |
| -32603           | Internal error   | 内部JSON-RPC错误 |
| -32000 to -32099 | Server error     | 服务端定义的错误     |

## 参数传递方式

### 位置参数（按顺序）

```json
{
  "jsonrpc": "2.0",
  "method": "subtract",
  "params": [42, 23],
  "id": 1
}
```

### 命名参数（按名称）

```json
{
  "jsonrpc": "2.0",
  "method": "subtract",
  "params": {"minuend": 42, "subtrahend": 23},
  "id": 3
}
```

## 通知请求

通知是不需要响应的请求，ID 必须**未定义**：



```json
{
  "jsonrpc": "2.0",
  "method": "update",
  "params": [1,2,3,4,5]
}
```

## 批量操作

可以批量发送多个请求：

```json
[
  {"jsonrpc": "2.0", "method": "sum", "params": [1,2,4], "id": "1"},
  {"jsonrpc": "2.0", "method": "notify_hello", "params": [7]},
  {"jsonrpc": "2.0", "method": "subtract", "params": [42,23], "id": "2"}
]
```


服务端返回批量响应（按任意顺序）：

``` json
[
  {"jsonrpc": "2.0", "result": 7, "id": "1"},
  {"jsonrpc": "2.0", "result": 19, "id": "2"}
]
```


## 兼容性说明

- JSON-RPC 2.0 与 1.0 版本不兼容
    
- 建议在 HTTP 传输时使用 `Content-Type: application/json`
    
- 服务端应该对不理解的字段保持静默
    

## 完整示例

### 成功调用

**请求：**

```json

{"jsonrpc": "2.0", "method": "subtract", "params": [42, 23], "id": 1}
```

**响应：**

```json

{"jsonrpc": "2.0", "result": 19, "id": 1}
```

### 错误调用

**请求：**

```json

{"jsonrpc": "2.0", "method": "foobar", "id": "1"}
```
**响应：**
```json

{
  "jsonrpc": "2.0",
  "error": {"code": -32601, "message": "Method not found"},
  "id": "1"
}
```
---

_此文档基于 [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification) 整理_