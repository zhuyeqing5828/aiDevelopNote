
> **注意：本文档基于Spring AI 1.1.0-M3版本，该版本仍处于开发阶段，尚未稳定发布**

参考文档：https://docs.spring.io/spring-ai/reference/1.1/api/mcp/mcp-annotations-server.html

## 1. MCP概述

### 1.1 什么是MCP

**模型上下文协议（Model Context Protocol, MCP）** 是一个标准化协议，使AI模型能够以结构化方式与外部工具和资源进行交互。可以将其视为AI模型与现实世界之间的桥梁，允许它们通过一致的接口访问数据库、API、文件系统和其他外部服务。

### 1.2 MCP的核心价值

- **标准化交互**：提供统一的协议规范
- **多传输机制**：支持不同环境下的灵活部署
- **工具集成**：使AI能够访问和使用外部工具
- **资源管理**：支持URI-based的资源访问

## 2. MCP Java SDK架构

MCP Java实现采用三层架构，确保可维护性和灵活性：

### 2.1 客户端/服务器层（顶层）
- **McpClient**：管理客户端操作和服务器连接
- **McpServer**：处理服务器端协议操作和客户端请求

### 2.2 会话层（中间层）
- **McpSession**：核心会话管理接口
- **McpClientSession**：客户端特定会话实现
- **McpServerSession**：服务器端特定会话实现

### 2.3 传输层（底层）
- **McpTransport**：管理JSON-RPC消息序列化和反序列化
- 支持多种传输实现：STDIO、HTTP/SSE、Streamable-HTTP等

## 3. MCP服务器功能

MCP服务器为客户端提供工具、资源和能力，实现协议服务器端功能：

### 3.1 核心功能
- 服务器端协议操作实现
- 工具暴露和发现
- 基于URI的资源访问管理
- 提示模板提供和处理
- 与客户端的能力协商
- 结构化日志记录和通知

### 3.2 高级功能
- 并发客户端连接管理
- 同步和异步API支持
- 传输实现：Stdio、Streamable-HTTP、无状态Streamable-HTTP、SSE

## 4. Spring AI MCP服务器启动器

### 4.1 STDIO服务器
- **依赖**：`spring-ai-starter-mcp-server`
- **配置**：`spring.ai.mcp.server.stdio=true`

### 4.2 WebMVC服务器
- **依赖**：`spring-ai-starter-mcp-server-webmvc`
- **协议配置**：
  - SSE：`spring.ai.mcp.server.protocol=SSE` 或为空
  - Streamable-HTTP：`spring.ai.mcp.server.protocol=STREAMABLE`
  - Stateless Streamable-HTTP：`spring.ai.mcp.server.protocol=STATELESS`

### 4.3 WebFlux服务器
- **依赖**：`spring-ai-starter-mcp-server-webflux`
- **协议配置**：
  - SSE：`spring.ai.mcp.server.protocol=SSE` 或为空
  - Streamable-HTTP：`spring.ai.mcp.server.protocol=STREAMABLE`
  - Stateless Streamable-HTTP：`spring.ai.mcp.server.protocol=STATELESS`

## 5. Spring AI MCP服务器注解

Spring AI提供基于注解的方法处理，简化MCP服务器的创建。

### 5.1 核心注解
- `@McpTool`：创建MCP工具
- `@McpResource`：创建MCP资源
- `@McpPrompt`：创建MCP提示
- `@McpComplete`：完成操作

### 5.2 特殊参数
- `McpSyncServerExchange`：同步服务器交换
- `McpAsyncServerExchange`：异步服务器交换
- `McpTransportContext`：传输上下文
- `McpMeta`：元数据

### 5.3 关键特性
- **自动发现**：支持可配置的包包含/排除的注解扫描
- **Spring Boot集成**：与MCP Boot Starters无缝集成
- **JSON Schema生成**：自动为工具参数生成JSON Schema

## 6. 获取会话Session ID的方法

在MCP服务中，可以通过多种方式获取当前会话的session ID，这对于会话跟踪和状态管理非常重要。

### 6.1 使用特殊参数获取会话信息

#### 使用 `McpSyncServerExchange` 或 `McpAsyncServerExchange`

```java
@McpTool(name = "exampleTool", description = "示例工具")
public String exampleTool(
    @RequestParam String input,
    McpSyncServerExchange exchange  // 注入会话交换对象
) {
    // 获取会话ID
    String sessionId = exchange.getSessionId();

    // 获取其他会话信息
    McpSession session = exchange.getSession();
    McpTransportContext transportContext = exchange.getTransportContext();

    return "处理完成，会话ID: " + sessionId;
}
```

#### 使用 `McpTransportContext`

```java
@McpTool(name = "anotherTool", description = "另一个工具")
public String anotherTool(
    McpTransportContext transportContext  // 注入传输上下文
) {
    // 从传输上下文中获取会话信息
    String sessionId = transportContext.getSessionId();
    McpSession session = transportContext.getSession();

    return "当前会话ID: " + sessionId;
}
```

#### 使用 `McpMeta` 参数

```java
@McpTool(name = "metaTool", description = "元数据工具")
public String metaTool(
    McpMeta meta  // 注入元数据对象
) {
    // 获取会话相关的元数据
    String sessionId = meta.getSessionId();
    Map<String, Object> sessionMetadata = meta.getSessionMetadata();

    return "会话ID: " + sessionId;
}
```

### 6.2 直接访问会话对象

```java
@McpTool(name = "directSessionTool", description = "直接访问会话")
public String directSessionTool(McpSyncServerExchange exchange) {
    // 通过交换对象获取会话
    McpServerSession session = exchange.getSession();

    // 获取会话ID
    String sessionId = session.getId();

    // 获取会话属性
    Map<String, Object> attributes = session.getAttributes();

    return "会话ID: " + sessionId;
}
```

### 6.3 使用会话管理器

如果需要在整个应用中访问会话信息，可以使用会话管理器：

```java
@Component
public class SessionAwareService {

    @Autowired
    private McpSessionManager sessionManager;

    public String getCurrentSessionInfo() {
        // 获取当前线程的会话
        McpSession currentSession = sessionManager.getCurrentSession();

        if (currentSession != null) {
            String sessionId = currentSession.getId();
            return "当前会话ID: " + sessionId;
        }

        return "无活跃会话";
    }
}
```

### 6.4 完整示例

```java
@Service
public class SessionAwareMcpService {

    @McpTool(name = "getSessionInfo", description = "获取会话信息")
    public Map<String, Object> getSessionInfo(McpSyncServerExchange exchange) {
        Map<String, Object> sessionInfo = new HashMap<>();

        // 获取会话ID
        sessionInfo.put("sessionId", exchange.getSessionId());

        // 获取会话对象
        McpSession session = exchange.getSession();
        sessionInfo.put("sessionStatus", session.getStatus());
        sessionInfo.put("createdAt", session.getCreatedAt());

        // 获取传输上下文
        McpTransportContext transportContext = exchange.getTransportContext();
        sessionInfo.put("transportType", transportContext.getTransportType());
        sessionInfo.put("clientInfo", transportContext.getClientInfo());

        return sessionInfo;
    }

    @McpTool(name = "trackOperation", description = "跟踪操作")
    public String trackOperation(
        @RequestParam String operation,
        McpSyncServerExchange exchange
    ) {
        String sessionId = exchange.getSessionId();

        // 记录操作到会话属性中
        exchange.getSession().setAttribute(
            "lastOperation",
            operation + " at " + System.currentTimeMillis()
        );

        return String.format("操作 '%s' 已记录到会话 %s", operation, sessionId);
    }
}
```

### 6.5 注意事项

1. **会话生命周期**：会话ID在会话建立时生成，在会话结束时失效
2. **线程安全性**：确保在多线程环境中正确处理会话访问
3. **传输类型**：不同的传输类型（STDIO、HTTP、SSE）可能有不同的会话管理方式
4. **错误处理**：处理会话不存在或已断开的情况

## 7. 开发注意事项

### 7.1 版本状态
- 当前版本：Spring AI 1.1.0-M3
- 状态：开发中，尚未稳定
- 最新稳定版本：Spring AI 1.0.3

### 7.2 快速开始
对于MCP新手，建议从[Getting Started with MCP指南](https://docs.spring.io/spring-ai/reference/1.1/guides/getting-started-mcp.html)开始，了解快速介绍和动手示例。

### 7.3 资源链接
- [MCP Java SDK文档](https://modelcontextprotocol.io/sdk/java)
- [MCP规范](https://modelcontextprotocol.github.io/specification/)
- [Spring Initializer](https://start.spring.io) - 使用MCP支持引导AI应用程序

## 8. 总结

Spring AI的MCP服务器开发提供了强大的工具，使Spring开发者能够：
- 创建向更广泛的AI社区公开基于Spring的服务的MCP服务器
- 通过声明式编程模型简化开发
- 利用Spring Boot的自动配置和依赖注入
- 支持多种传输协议和部署模式
- 通过会话管理实现状态跟踪和会话隔离

通过MCP，Spring生态系统现在可以无缝地融入AI应用开发工作流，为构建下一代智能应用程序提供了坚实的基础。
