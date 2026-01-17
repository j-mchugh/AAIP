# AAIP Verification Extensions

This document defines optional mechanisms to verify the authenticity of AAIP identity claims.

---

## Overview

The core AAIP identity string is **self-reported** and can be spoofed. For scenarios requiring trusted identification, these verification extensions provide cryptographic proof.

| Mechanism | Best For | Complexity |
|-----------|----------|------------|
| Signed Headers | Simple verification, HTTP | Low |
| JWT Assertions | Enterprise, IdP integration | Medium |
| mTLS / SPIFFE | Service-to-service | High |

---

## 1. Signed Headers

### 1.1 Concept

The agent signs its identity string with a private key. Servers verify against a published public key.

### 1.2 Headers

| Header | Purpose |
|--------|---------|
| `AI-Agent` | Identity string |
| `AI-Agent-Signature` | Signature of the identity string |
| `AI-Agent-Key-ID` | Key identifier for lookup (OPTIONAL) |

### 1.3 Signature Format

```
AI-Agent-Signature: <algorithm>=<base64-signature>
```

**Algorithms:**
- `ed25519` (recommended)
- `rsa-sha256`
- `ecdsa-sha256`

### 1.4 Example

```http
AI-Agent: OpenAI/GPT-5.2 (Atlas; 1.0) [aid=atlas-prod]
AI-Agent-Signature: ed25519=MEUCIQD...base64...
AI-Agent-Key-ID: openai-prod-2025
```

### 1.5 Verification Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Agent     │────▶│   Server    │────▶│  Key Store  │
│             │     │             │     │  (registry) │
│ Signs with  │     │ Verifies    │     │ Public keys │
│ private key │     │ signature   │     │ by key-id   │
└─────────────┘     └─────────────┘     └─────────────┘
```

### 1.6 Implementation (Python)

**Signing (agent side):**
```python
from nacl.signing import SigningKey
import base64

# Generate or load key
signing_key = SigningKey.generate()

# Sign identity
identity = "OpenAI/GPT-5.2 (Atlas; 1.0) [aid=atlas-prod]"
signature = signing_key.sign(identity.encode())
sig_b64 = base64.b64encode(signature.signature).decode()

headers = {
    "AI-Agent": identity,
    "AI-Agent-Signature": f"ed25519={sig_b64}",
    "AI-Agent-Key-ID": "atlas-prod-001"
}
```

**Verification (server side):**
```python
from nacl.signing import VerifyKey
import base64

# Get public key from registry (by key-id)
verify_key = get_public_key("myapp-prod-001")

# Verify
identity = request.headers["AI-Agent"]
sig_header = request.headers["AI-Agent-Signature"]
algorithm, sig_b64 = sig_header.split("=", 1)
signature = base64.b64decode(sig_b64)

try:
    verify_key.verify(identity.encode(), signature)
    print("Verified!")
except:
    print("Invalid signature")
```

---

## 2. JWT Assertions

### 2.1 Concept

The agent includes a JWT issued by a trusted identity provider (IdP), asserting its identity claims.

### 2.2 Header

```
AI-Agent-Assertion: <jwt>
```

### 2.3 JWT Claims

| Claim | Description |
|-------|-------------|
| `iss` | Issuer (IdP or vendor) |
| `sub` | Agent ID (`aid`) |
| `aud` | Intended audience (optional) |
| `iat` | Issued at |
| `exp` | Expiration |
| `ai_agent` | Full AAIP identity string |
| `ai_cap` | Capabilities (optional) |

### 2.4 Example JWT Payload

```json
{
  "iss": "https://auth.openai.com",
  "sub": "aid=atlas-prod",
  "aud": "https://api.example.com",
  "iat": 1705500000,
  "exp": 1705503600,
  "ai_agent": "OpenAI/GPT-5.2 (MyApp; 1.0) [aid=atlas-prod]",
  "ai_cap": "cap:execute;tools:web_search"
}
```

### 2.5 HTTP Example

```http
AI-Agent: OpenAI/GPT-5.2 (MyApp; 1.0) [aid=atlas-prod]
AI-Agent-Assertion: eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

### 2.6 Verification Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Agent     │────▶│   Server    │────▶│     IdP     │
│             │     │             │     │  (JWKS)     │
│ Obtains JWT │     │ Validates   │     │ Public keys │
│ from IdP    │     │ JWT claims  │     │ .well-known │
└─────────────┘     └─────────────┘     └─────────────┘
```

### 2.7 Implementation (Python)

**Verification (server side):**
```python
import jwt
import requests

def verify_agent_assertion(headers):
    assertion = headers.get("AI-Agent-Assertion")
    if not assertion:
        return None  # No assertion provided
    
    # Decode header to get issuer
    unverified = jwt.decode(assertion, options={"verify_signature": False})
    issuer = unverified["iss"]
    
    # Fetch JWKS from issuer
    jwks_url = f"{issuer}/.well-known/jwks.json"
    jwks = requests.get(jwks_url).json()
    
    # Verify JWT
    public_key = jwt.algorithms.RSAAlgorithm.from_jwk(jwks["keys"][0])
    verified = jwt.decode(assertion, public_key, algorithms=["RS256"])
    
    return verified["ai_agent"]  # Verified identity
```

---

## 3. mTLS / SPIFFE

### 3.1 Concept

For service-to-service communication, use mutual TLS with SPIFFE IDs to verify agent identity.

### 3.2 SPIFFE ID Format

```
spiffe://trust-domain/ai-agent/<vendor>/<aid>
```

**Example:**
```
spiffe://acme.com/ai-agent/openai/abc123
```

### 3.3 Integration with AAIP

The AAIP identity string MAY reference the SPIFFE ID:

```
AI-Agent: OpenAI/GPT-5.2 (MyApp; 1.0) [aid=atlas-prod] [spiffe=acme.com/ai-agent/openai/abc123]
```

### 3.4 Verification

```
┌─────────────┐                    ┌─────────────┐
│   Agent     │◀──── mTLS ────────▶│   Server    │
│             │                    │             │
│ Presents    │                    │ Validates   │
│ SVID cert   │                    │ SPIFFE ID   │
└─────────────┘                    └─────────────┘
```

The server extracts the SPIFFE ID from the client certificate and cross-references with the `AI-Agent` header.

---

## 4. Verification Levels

### 4.1 Trust Tiers

| Level | Mechanism | Trust |
|-------|-----------|-------|
| 0 - None | No verification | Advisory only |
| 1 - Signed | `AI-Agent-Signature` | Vendor-verified |
| 2 - Asserted | `AI-Agent-Assertion` (JWT) | IdP-verified |
| 3 - mTLS | SPIFFE / client cert | Infrastructure-verified |

### 4.2 Policy Recommendations

| Scenario | Minimum Level |
|----------|---------------|
| Analytics, logging | 0 (None) |
| Rate limiting | 0-1 |
| Access control | 1-2 |
| Financial transactions | 2-3 |
| Critical infrastructure | 3 |

---

## 5. Key Management

### 5.1 Public Key Distribution

| Method | Description |
|--------|-------------|
| JWKS endpoint | `/.well-known/jwks.json` |
| DNS TXT record | `_aaip-keys.vendor.com` |
| Registry API | Central AAIP registry |

### 5.2 Key Rotation

- Keys SHOULD be rotated periodically
- `AI-Agent-Key-ID` allows multiple active keys
- Old keys SHOULD remain valid for a transition period

---

## 6. Security Considerations

### 6.1 Replay Attacks

**Mitigation:**
- Include timestamp in signed content
- Use short-lived JWTs
- Bind to request (e.g., include URL in signature)

### 6.2 Key Compromise

**Mitigation:**
- Monitor for unusual activity
- Support key revocation
- Use hardware security modules (HSMs)

### 6.3 Privacy

Verification tokens MAY contain metadata. Ensure:
- No user identifiers in JWT claims
- Short expiration times
- Minimal claim sets

---

## 7. Quick Reference

| Mechanism | Header | Format |
|-----------|--------|--------|
| Signature | `AI-Agent-Signature` | `<algo>=<base64>` |
| Key ID | `AI-Agent-Key-ID` | `<key-identifier>` |
| JWT | `AI-Agent-Assertion` | `<jwt-token>` |
