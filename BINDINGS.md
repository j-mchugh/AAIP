# AAIP Transport Bindings

This document defines how to use the AAIP identity format across different transport protocols.

---

## Overview

The AAIP canonical identity string is **transport-agnostic**. This document provides bindings for:

| Protocol | Mechanism |
|----------|-----------|
| HTTP | `AI-Agent` header |
| gRPC | `x-ai-agent` metadata |
| WebSocket | Initial handshake message |
| MCP | Client hello / capability exchange |
| SDK | Tool call metadata |

---

## 1. HTTP Binding

### 1.1 Headers

| Header | Purpose |
|--------|---------|
| `AI-Agent` | Identity string (REQUIRED) |
| `AI-Agent-Capabilities` | Capabilities (OPTIONAL) |
| `AI-Agent-Signature` | Verification signature (OPTIONAL) |
| `AI-Agent-Assertion` | JWT assertion (OPTIONAL) |

### 1.2 Examples

**Minimal:**
```http
GET /api/data HTTP/1.1
Host: example.com
User-Agent: Python/3.11 httpx/0.24
AI-Agent: OpenAI/GPT-5.2 (MyApp; 1.0)
```

**Full:**
```http
GET /api/data HTTP/1.1
Host: example.com
User-Agent: Python/3.11 httpx/0.24
AI-Agent: Anthropic/claude-4.5 (DataBot; 2.5) [aid=atlas-prod]
AI-Agent-Capabilities: cap:execute;tools:web_search,bash
AI-Agent-Signature: sha256=a1b2c3d4...
```

### 1.3 Interaction with User-Agent

| Header | Content |
|--------|---------|
| `User-Agent` | Underlying runtime (Python, Node, browser) |
| `AI-Agent` | AI agent identity |

Both SHOULD be present. `AI-Agent` supplements, does not replace, `User-Agent`.

### 1.4 Gateway Preservation

Proxies and API gateways SHOULD:
- Preserve `AI-Agent` headers unchanged
- Log agent identity for analytics
- Optionally add `X-Forwarded-AI-Agent` if transforming

### 1.5 Complete HTTP Exchange Example

**Example: Simple GET with identity + capabilities (no verification)**

**Client Request:**
```http
GET /api/data?query=widgets HTTP/1.1
Host: api.example.com
User-Agent: Python/3.12 httpx/0.27
Accept: application/json
AI-Agent: xAI/grok-4 (MyApp; 1.0) [aid=myapp-prod]
AI-Agent-Capabilities: cap:browse;tools:web_search
```

**Server Response:**
```http
HTTP/1.1 200 OK
Date: Sat, 17 Jan 2026 19:42:12 GMT
Content-Type: application/json
Content-Length: 62

{"result":"ok","data":["widget-a","widget-b","widget-c"]}
```

## 2. gRPC Binding

### 2.1 Metadata Keys

| Key | Purpose |
|-----|---------|
| `x-ai-agent` | Identity string |
| `x-ai-agent-capabilities` | Capabilities |
| `x-ai-agent-signature` | Verification |

### 2.2 Python Example

```python
import grpc

metadata = [
    ('x-ai-agent', 'OpenAI/GPT-5.2 (MyApp; 1.0) [aid=atlas-prod]'),
    ('x-ai-agent-capabilities', 'cap:execute;tools:web_search'),
]

with grpc.insecure_channel('localhost:50051') as channel:
    stub = MyServiceStub(channel)
    response = stub.MyMethod(request, metadata=metadata)
```

### 2.3 Go Example

```go
import "google.golang.org/grpc/metadata"

md := metadata.Pairs(
    "x-ai-agent", "OpenAI/GPT-5.2 (MyApp; 1.0) [aid=atlas-prod]",
    "x-ai-agent-capabilities", "cap:browse",
)
ctx := metadata.NewOutgoingContext(context.Background(), md)
response, err := client.MyMethod(ctx, request)
```

---

## 3. WebSocket Binding

### 3.1 Handshake

Include identity in the initial connection:

**Option A: Subprotocol**
```javascript
const ws = new WebSocket('wss://example.com/socket', [
  'aaip.OpenAI-gpt-5.MyApp-1.0'
]);
```

**Option B: First Message**
```javascript
const ws = new WebSocket('wss://example.com/socket');
ws.onopen = () => {
  ws.send(JSON.stringify({
    type: 'ai-agent-identity',
    identity: 'OpenAI/gpt-5 (MyApp; 1.0) [aid=atlas-prod]',
    capabilities: 'cap:browse'
  }));
};
```

### 3.2 Recommendation

Use **Option B (first message)** for richer identity. Subprotocol is limited in characters.

---

## 4. MCP Binding

### 4.1 Client Hello

Include identity in the MCP initialization:

```json
{
  "jsonrpc": "2.0",
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": {
      "name": "MyApp",
      "version": "1.0"
    },
    "aiAgent": {
      "identity": "OpenAI/GPT-5.2 (MyApp; 1.0) [aid=atlas-prod]",
      "capabilities": "cap:execute;mcp:github|slack"
    }
  },
  "id": 1
}
```

### 4.2 Tool Calls

Optionally include on each tool invocation:

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "read_file",
    "arguments": {"path": "/data/file.txt"},
    "_aiAgent": "OpenAI/GPT-5.2 (MyApp; 1.0) [aid=atlas-prod]"
  },
  "id": 2
}
```

---

## 5. SDK-Level Binding

### 5.1 Concept

When AI frameworks make tool calls, attach identity as metadata:

```python
# Pseudo-code for framework integration
tool_call = ToolCall(
    name="web_search",
    arguments={"query": "AAIP specification"},
    metadata={
        "ai_agent": "OpenAI/GPT-5.2 (MyApp; 1.0)",
        "ai_agent_capabilities": "cap:browse"
    }
)
```

### 5.2 LangChain Example

```python
from langchain.callbacks import BaseCallbackHandler

class AAIPCallback(BaseCallbackHandler):
    def __init__(self, identity: str, capabilities: str = None):
        self.identity = identity
        self.capabilities = capabilities
    
    def on_tool_start(self, tool, input_str, **kwargs):
        # Attach identity to tool context
        kwargs['metadata'] = kwargs.get('metadata', {})
        kwargs['metadata']['ai_agent'] = self.identity
        if self.capabilities:
            kwargs['metadata']['ai_agent_capabilities'] = self.capabilities

# Usage
callback = AAIPCallback(
    identity="OpenAI/GPT-5.2 (LangChain; 0.1.50) [aid=atlas-prod]",
    capabilities="cap:execute"
)
agent.run("Search for AAIP", callbacks=[callback])
```

### 5.3 Semantic Kernel Example

```csharp
// Attach to kernel context
kernel.Data["ai_agent"] = "Azure/openai-GPT-5.2 (MyApp; 1.0) [aid=enterprise-001]";
kernel.Data["ai_agent_capabilities"] = "cap:browse";
```

---

## 6. Internal / Non-HTTP Agents

For agents that never make external network requests:

| Scenario | Recommendation |
|----------|----------------|
| Internal function calls only | No binding needed; log identity internally |
| Message queues (Kafka, RabbitMQ) | Add to message headers/properties |
| Event buses | Include in event metadata |
| Database operations | Log with query context |

### 6.1 Message Queue Example

```python
# Kafka
producer.send('my-topic', value=data, headers=[
    ('x-ai-agent', b'OpenAI/GPT-5.2 (MyApp; 1.0)')
])

# RabbitMQ
channel.basic_publish(
    exchange='',
    routing_key='queue',
    body=data,
    properties=pika.BasicProperties(
        headers={'x-ai-agent': 'OpenAI/GPT-5.2 (MyApp; 1.0)'}
    )
)
```

---

## 7. Binding Summary

| Protocol | Key/Header | Identity | Capabilities | Verification |
|----------|------------|----------|--------------|--------------|
| HTTP | Header | `AI-Agent` | `AI-Agent-Capabilities` | `AI-Agent-Signature` |
| gRPC | Metadata | `x-ai-agent` | `x-ai-agent-capabilities` | `x-ai-agent-signature` |
| WebSocket | First msg | `identity` field | `capabilities` field | `signature` field |
| MCP | Client hello | `aiAgent.identity` | `aiAgent.capabilities` | `aiAgent.signature` |
| SDK | Metadata | `ai_agent` | `ai_agent_capabilities` | N/A |
| Message Queue | Headers | `x-ai-agent` | `x-ai-agent-capabilities` | N/A |
