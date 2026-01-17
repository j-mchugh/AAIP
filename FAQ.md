# AAIP Frequently Asked Questions

Answers for developers, security teams, and standards folks.

---

## For Developers Building Agents

### Where do I attach this?

| Transport | Mechanism |
|-----------|-----------|
| HTTP | `AI-Agent` header |
| gRPC | `x-ai-agent` metadata |
| WebSocket | First message after handshake |
| MCP | `aiAgent` in client hello |
| SDK | Tool call metadata |

See [BINDINGS.md](BINDINGS.md) for details.

### If my agent doesn't browse the web, does this apply?

AAIP applies to any agent that interacts with external services—not just web browsing. If your agent calls APIs, connects to databases, or uses MCP servers, it can use AAIP.

For purely internal agents (only function calls, no external I/O), AAIP is optional but can still help with logging and debugging.

### What if my app doesn't know the model name or version?

Use special values:
- `unknown` — Value not available to introspect
- `redacted` — Intentionally withheld

```
AI-Agent: Vendor/unknown (MyApp; unknown)
```

### What's the minimal compliant string?

```
AI-Agent: Vendor/model (App; version)
```

Example:
```
AI-Agent: OpenAI/GPT-5.2 (Atlas; 1.0)
```

No capabilities, no agent ID, no delegation—just identity.

### What about proxies and CDNs that rewrite headers?

Recommendations:
- Proxies SHOULD preserve `AI-Agent` headers
- If transforming, add `X-Forwarded-AI-Agent`
- For signed headers, ensure the signature covers the original value

### How does this interact with User-Agent, robots.txt, etc.?

| Standard | Interaction |
|----------|-------------|
| `User-Agent` | Keep for runtime; `AI-Agent` supplements |
| `robots.txt` | AAIP doesn't replace; agents SHOULD still respect |
| API Keys | AAIP identifies; keys authorize |

### How do I handle version rotation for stable analytics?

Use the stable Agent ID (`aid=`):
```
AI-Agent: OpenAI/GPT-5.2 (MyApp; 1.0) [aid=myapp-prod]
AI-Agent: OpenAI/GPT-5.2 (MyApp; 2.0) [aid=myapp-prod]  # Same aid
```

The `aid` stays constant; version changes in the app context.

### What about multi-agent swarms?

Use delegation:
```
# Orchestrator
AI-Agent: OpenAI/GPT-5.2 (Orchestrator; 1.0) [aid=orch001]

# Sub-agent
AI-Agent: Anthropic/claude-4.5 (Worker; 1.0) [aid=work001] [delegated=orch001]
```

---

## For Security Teams

### How do we verify this isn't spoofed?

Use verification extensions (see [VERIFICATION.md](VERIFICATION.md)):

| Level | Mechanism |
|-------|-----------|
| Basic | Signed headers (`AI-Agent-Signature`) |
| Enterprise | JWT assertions from IdP |
| Service mesh | mTLS / SPIFFE |

### When can we trust this for policy decisions?

| Decision Type | Trust Level Needed |
|---------------|-------------------|
| Analytics | None (advisory) |
| Rate limiting | Low (optional signature) |
| Access control | Medium (JWT) |
| Financial | High (mTLS) |

**Never use unverified identity for security-critical decisions.**

### How do we detect "shadow AI"?

1. Monitor for `AI-Agent` headers in network logs
2. Compare against approved agent registry
3. Flag unknown/unexpected agent IDs
4. Baseline expected capability levels

### What about agents that don't use HTTP?

Monitor at the transport level:
- gRPC: `x-ai-agent` metadata
- Message queues: `x-ai-agent` header
- Internal: Application logs

### What should we log, and what's sensitive?

**Safe to log:**
- Vendor/model
- Application name/version
- Agent ID

**Potentially sensitive:**
- Detailed capability lists
- MCP server connections

**Never log:**
- User identifiers (should never be present)

### How do we prevent prompt injection risk?

AAIP headers are sent by the agent, not received. However:
- Don't trust capabilities for security decisions
- Don't use identity to bypass safety checks
- Validate all inputs regardless of claimed identity

### How should WAFs parse this?

Parse using the ABNF grammar. Key fields:
- `vendor/model` — Split on `/`
- `(app; version)` — Split on `; `
- `[aid=xxx]` — Extract after `aid=`

---

## For AI Researchers and Standards Folks

### What's the taxonomy of identities?

| Concept | AAIP Field | Meaning |
|---------|------------|---------|
| Model identity | `vendor/model` | The AI model |
| Application identity | `(app; version)` | The software |
| Agent identity | `aid=` | Stable identifier |
| Operator identity | `behalf=` | Org running the agent |

### How do we prevent vendor name collisions?

Options:
1. **Self-assertion** (current): Vendors claim names
2. **Registry** (future): IANA-style registration
3. **Domain prefix**: `openai.com/GPT-5.2`

### How do we support composability?

| Scenario | Mechanism |
|----------|-----------|
| Toolchains | Include in capabilities |
| Delegated agents | `delegated=<parent-aid>` |
| Sub-agents | Each has own identity + delegation |
| Retrieval tools | Part of `tools:` or `mcp:` |

### What's the threat model?

| Threat | Mitigation |
|--------|------------|
| Spoofing | Verification extensions |
| Information disclosure | Coarse capabilities by default |
| Tool abuse | Not addressed (orthogonal issue) |
| Phishing | Not addressed (orthogonal issue) |

### How do we represent identity outside HTTP?

See [BINDINGS.md](BINDINGS.md). The canonical string is the same; only the transport mechanism changes.

### What's the minimum disclosure principle?

1. Always: `vendor/model (app; version)`
2. Optional: `aid=` for stable identification
3. Discouraged unless needed: detailed capabilities
4. Use `redacted` for intentional omission

### How does this align with existing identity standards?

| Standard | Relationship |
|----------|--------------|
| OAuth 2.0 | Orthogonal (AAIP = identity, OAuth = authz) |
| OIDC | JWT assertions can use OIDC IdPs |
| SPIFFE | mTLS verification option |
| DIDs | Future: `aid` could be a DID |
| VCs | Future: `AI-Agent-Assertion` could be a VC |

---

## Quick Reference

| Question | Short Answer |
|----------|--------------|
| Minimal string? | `Vendor/model (App; ver)` |
| Unknown values? | Use `unknown` or `redacted` |
| Verification? | Signed headers or JWT |
| Multi-agent? | Use `delegated=<parent-aid>` |
| Non-HTTP? | Same format, different binding |
| Spoofing? | Use verification for trust |
