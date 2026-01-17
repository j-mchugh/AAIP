# AI Agent Identification Protocol (AAIP) Specification

**Version:** 2.0.0  
**Status:** Proposed Standard

---

## 1. Introduction

### 1.1 Purpose

The AI Agent Identification Protocol (AAIP) defines a standard format for AI agents to identify themselves when interacting with services, APIs, and other systems. The protocol is **transport-agnostic**—the same identity format works across HTTP, gRPC, WebSocket, MCP, and SDK-level integrations.

### 1.2 Scope

This specification covers:
- **Core Identity Format**: A canonical string format for agent identification
- **Capabilities Declaration**: Optional disclosure of agent capabilities
- **Transport Bindings**: How to use the format in different protocols (see [BINDINGS.md](BINDINGS.md))
- **Verification Extensions**: Optional authenticity mechanisms (see [VERIFICATION.md](VERIFICATION.md))

### 1.3 Motivation

The proliferation of AI agents has created challenges for service operators:

| Challenge | Description |
|-----------|-------------|
| **Identification** | Distinguishing AI traffic from human traffic |
| **Access Control** | Applying policies based on agent type |
| **Analytics** | Tracking AI usage patterns |
| **Security** | Detecting unauthorized or malicious agents |
| **Optimization** | Tailoring responses for AI consumers |

**Not all AI agents make network requests**—some operate locally, use internal functions, or communicate through proprietary protocols. AAIP applies specifically to agents that interact with external services, regardless of the transport mechanism.

**AI agents are not always autonomous**—they may be human-directed, semi-autonomous, or fully autonomous. AAIP applies to all points on this spectrum.

### 1.4 Design Principles

1. **Transport-Agnostic**: One format, multiple bindings
2. **Layered**: Identity separated from capabilities
3. **Minimal by Default**: Start with identity, add capabilities when appropriate
4. **Verifiable (Optional)**: Authenticity can be cryptographically proven
5. **Extensible**: New fields without breaking existing parsers
6. **Privacy-Conscious**: Never include user identifiers

---

## 2. Terminology

Per [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119): MUST, SHOULD, MAY, etc.

| Term | Definition |
|------|------------|
| **AI Agent** | An AI system that interacts with external services, whether human-directed, semi-autonomous, or fully autonomous |
| **Vendor** | Organization that created/provides the AI model (e.g., OpenAI, Anthropic) |
| **Model** | Specific AI model identifier (e.g., GPT-5.2, claude-4.5-opus) |
| **Application** | Client software orchestrating the agent (e.g., LangChain, custom app) |
| **Agent ID (aid)** | Stable, opaque identifier for analytics and allowlists |
| **Capability** | A function or integration available to the agent |

### 2.1 Special Values

| Value | Meaning | Use Case |
|-------|---------|----------|
| `unknown` | Value not available to the agent | Model name not introspectable |
| `redacted` | Intentionally withheld | Privacy or security concern |

---

## 3. Core Identity Format

### 3.1 Canonical String

```
<vendor>/<model> (<application>; <version>) [aid=<agent-id>]
```

**Examples:**
```
OpenAI/GPT-5.2 (MyApp; 1.2.0)
Anthropic/claude-4.5-opus (LangChain; 0.1.50) [aid=langchain-demo]
Google/gemini-3-pro-preview (DataBot; 2.0) [aid=vertex-prod]
```

### 3.2 Components

#### 3.2.1 Vendor/Model (REQUIRED)

**Format:** `<vendor>/<model>`

| Field | Rules |
|-------|-------|
| Vendor | 1-32 chars, alphanumeric + hyphen + period |
| Model | 1-32 chars, alphanumeric + hyphen + period |

**Examples:**
```
OpenAI/GPT-5.2
Anthropic/claude-4.5-opus
Google/gemini-3-pro-preview
Meta/llama-3-70b
CustomAI/internal-v2
Vendor/unknown        # Model not available
```

#### 3.2.2 Application Context (REQUIRED)

**Format:** `(<application>; <version>)`

| Field | Rules |
|-------|-------|
| Application | 1-64 chars, alphanumeric + hyphen + underscore |
| Version | 1-32 chars, any format (semver, date, `unknown`, `redacted`) |

**Examples:**
```
(LangChain; 0.1.50)
(MyBot; 2025.01)
(EnterpriseAgent; unknown)
(InternalTool; redacted)
```

#### 3.2.3 Agent ID (OPTIONAL)

**Format:** `[aid=<opaque-id>]`

| Field | Rules |
|-------|-------|
| Agent ID | 1-64 chars, alphanumeric + hyphen + underscore |

**Purpose:**
- Stable identifier across versions
- Enables analytics, allowlists, incident response
- Tied to application, NOT to individual users
- MAY be verifiable against a registry

**Examples:**
```
[aid=langchain-demo]
[aid=mycompany-bot-prod]
[aid=a1b2c3d4e5f6]
```

---

## 4. Capabilities Layer

Capabilities are OPTIONAL and separate from identity. When disclosed, use coarse levels by default.

### 4.1 Capability Levels

| Level | Meaning | Examples |
|-------|---------|----------|
| `cap:readonly` | Read-only access, no execution | Search, retrieve, summarize |
| `cap:browse` | Web browsing, API calls | Navigate, click, form fill |
| `cap:execute` | Code execution, file modification | Bash, Python, file I/O |

### 4.2 Detailed Capabilities

When more granularity is safe:

| Key | Description | Example Values |
|-----|-------------|----------------|
| `tools` | Built-in capabilities | `web_search`, `code_exec`, `file_io` |
| `mcp` | MCP server integrations | `github`, `slack`, `gdrive` |
| `plugins` | Plugin integrations | `zapier`, `wolfram` |

### 4.3 Format

**Coarse (recommended):**
```
cap:readonly
cap:browse
cap:execute
```

**Detailed (when safe):**
```
tools:web_search,code_exec
mcp:github|slack
```

**Combined:**
```
cap:execute;tools:web_search,bash;mcp:github
```

---

## 5. Delegation and Multi-Actor

### 5.1 On Behalf Of (OPTIONAL)

When an agent acts on behalf of an organization (not individual users):

```
behalf=<tenant-id>
```

**Rules:**
- MUST be an opaque tenant/org identifier
- MUST NOT contain user identifiers
- Max 64 chars

### 5.2 Delegated By (OPTIONAL)

When an agent is invoked by another agent:

```
delegated=<parent-aid>
```

**Example (sub-agent):**
```
OpenAI/GPT-5.2 (SubAgent; 1.0) [aid=sub123] [delegated=parent456]
```

---

## 6. Complete Format

### 6.1 Full Syntax

```
AI-Agent: <vendor>/<model> (<app>; <ver>) [aid=<id>] [behalf=<tenant>] [delegated=<parent>]
AI-Agent-Capabilities: <cap-level>[;<detailed-caps>]
```

### 6.2 Examples

**Minimal:**
```
AI-Agent: OpenAI/GPT-5.2 (MyApp; 1.0)
```

**With Agent ID:**
```
AI-Agent: Anthropic/claude-4.5 (DataBot; 2.5) [aid=atlas-prod]
```

**Full identity + capabilities:**
```
AI-Agent: OpenAI/GPT-5.2 (LangChain; 0.1.50) [aid=enterprise-001] [behalf=acme-corp]
AI-Agent-Capabilities: cap:execute;tools:web_search,bash;mcp:github
```

**Delegation chain:**
```
AI-Agent: Google/gemini-3-pro-preview (SubAgent; 1.0) [aid=sub001] [delegated=parent999]
AI-Agent-Capabilities: cap:readonly
```

---

## 7. Grammar (ABNF)

```abnf
ai-agent        = identity [SP capabilities]
identity        = vendor-model SP app-context *[SP extension]
vendor-model    = vendor "/" model
vendor          = 1*32(ALPHA / DIGIT / "-" / ".")
model           = 1*32(ALPHA / DIGIT / "-" / ".")
app-context     = "(" app-name "; " app-version ")"
app-name        = 1*64(ALPHA / DIGIT / "-" / "_")
app-version     = 1*32(VCHAR) / "unknown" / "redacted"

extension       = aid-ext / behalf-ext / delegated-ext
aid-ext         = "[aid=" agent-id "]"
behalf-ext      = "[behalf=" tenant-id "]"
delegated-ext   = "[delegated=" agent-id "]"
agent-id        = 1*64(ALPHA / DIGIT / "-" / "_")
tenant-id       = 1*64(ALPHA / DIGIT / "-" / "_")

capabilities    = cap-level *(";" cap-detail)
cap-level       = "cap:" ("readonly" / "browse" / "execute")
cap-detail      = cap-key ":" cap-values
cap-key         = "tools" / "mcp" / "plugins" / 1*16(ALPHA / "_")
cap-values      = cap-value *("," cap-value)
cap-value       = 1*32(ALPHA / DIGIT / "_")
```

### 7.1 Parsing Rules

1. Unknown extensions SHOULD be ignored (forward compatibility)
2. Field order within extensions is flexible
3. Case: vendor/model SHOULD be preserved as provided
4. Max total length: 1024 characters

---

## 8. Security Considerations

### 8.1 Self-Reporting Limitations

> **Critical**: This protocol relies on self-reporting. The identity string can be:
> - Omitted by non-compliant agents
> - Spoofed by malicious actors
> - Inaccurate due to misconfiguration

**Recommendations:**
- Treat as advisory, not authoritative
- Use for traffic classification, not security boundaries
- Pair with verification for high-stakes decisions

### 8.2 Information Disclosure

Disclosing capabilities may increase risk:
- Attackers can target specific tools
- Detailed capability lists aid reconnaissance

**Recommendations:**
- Use coarse `cap:` levels by default
- Omit detailed tools in high-risk contexts
- Never include user-specific data

### 8.3 Verification

For trusted identification, use verification extensions (see [VERIFICATION.md](VERIFICATION.md)):
- Signed headers
- JWT assertions
- mTLS / SPIFFE

### 8.4 Privacy

1. MUST NOT include user identifiers
2. MUST NOT include personal data
3. `behalf=` MUST be tenant/org level only
4. Consider `redacted` for sensitive fields

---

## 9. Interaction with Existing Standards

| Standard | Interaction |
|----------|-------------|
| `User-Agent` | Keep for underlying runtime; `AI-Agent` supplements |
| `From` | Can coexist for operator contact info |
| `robots.txt` | AAIP does not replace; agents SHOULD respect |
| `ai.txt` (proposed) | Future AI-specific policy file |
| OAuth/OIDC | Orthogonal; AAIP is identity, not auth |
| API Keys | AAIP identifies agent; keys authorize access |

---

## 10. Registry Considerations

### 10.1 Vendor Registry

A registry of known vendors MAY be established to:
- Prevent name collisions
- Enable verification
- Provide public keys for signatures

### 10.2 Agent ID Namespace

Agent IDs SHOULD be globally unique. Recommendations:
- Prefix with vendor domain: `openai-7H3K2`
- Use UUID format: `a1b2c3d4-e5f6-...`
- Register with central authority (future)

---

## 11. References

- [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) - Requirement keywords
- [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) - HTTP Semantics
- [RFC 5234](https://www.rfc-editor.org/rfc/rfc5234) - ABNF
- W3C Agent Protocol Community Group
- IETF AI Agent Identity Requirements (draft)
