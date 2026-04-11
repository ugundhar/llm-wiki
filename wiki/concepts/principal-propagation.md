# Principal Propagation

**Type**: Security Pattern  
**Domain**: SAP BTP, Authentication  
**Source**: APP FND Toolkit 4 (§Principal Propagation)

---

## Definition

**Principal Propagation** allows an agent to forward the authenticated user's identity to downstream SAP services, so the target system enforces authorization based on the actual user—not just the agent's service account.

## Two Approaches

The implementation differs based on whether the destination is Internet-accessible or on-premise:

| Scenario | Authentication Type | Connection |
|----------|-------------------|------------|
| 🌐 **Internet** (cloud-to-cloud) | `OAuth2JWTBearer` | Direct |
| 🏢 **On-Premise** (via Cloud Connector) | `PrincipalPropagation` | Transparent Proxy required |

---

## 🌐 Internet Destinations (OAuth2JWTBearer)

For cloud-to-cloud scenarios with Internet-accessible APIs.

### How It Works

1. User authenticates → agent receives their JWT in the incoming request
2. Agent calls Destination Service V2 API (`get_destination`)
3. Destination Service performs JWT bearer token exchange (RFC 7523)
4. Target API receives a token scoped to the user's identity and applies their authorizations

### Destination Configuration (BTP Cockpit)

```json
{
  "Name": "app2app",
  "Type": "HTTP",
  "Description": "",
  "URL": "https://<app2 url>",
  "ProxyType": "Internet",
  "Authentication": "OAuth2JWTBearer",
  "clientId": "<app1 client id>",
  "clientSecret": "<app1 client secret>",
  "tokenServiceURL": "https://<SAP Cloud Identity Services tenant url>/oauth2/token",
  "tokenServiceURLType": "Dedicated",
  "tokenService.body.resource": "<app2 reference>"
}
```

### SDK Usage

```python
# Internet: Principal Propagation with OAuth2JWTBearer (cloud-to-cloud)
# The Destination Service V2 API exchanges the user's JWT for a target-system token

from application_foundation.destination import create_client

client = create_client(instance="destination-instance-name")

# V2 Runtime API - when the destination uses OAuth2JWTBearer,
# the Destination Service performs the token exchange automatically.
# The returned destination already contains the exchanged token in its headers.
dest = client.get_destination("my-cloud-api")

# Use dest.url and dest.headers to call the API on behalf of the user
import httpx
response = httpx.get(dest.url + "/path", headers=dest.headers)
```

The token exchange happens **automatically** - no additional code needed!

---

## 🏢 On-Premise Destinations (PrincipalPropagation)

For on-premise systems connected via Cloud Connector (e.g., S/4HANA PCE).

### Requirements

- ✅ Destination configured with `Authentication: PrincipalPropagation` and `ProxyType: OnPremise`
- ✅ Must be used with [[transparent-proxy.md|Transparent Proxy]] feature
- ✅ Requires SDK version `≥1.4.4`
- ✅ Cloud Connector properly configured between on-premise system and BTP

### SDK Usage

```python
# On-Premise: Forwarding Principal Propagation token via Transparent Proxy
from application_foundation.destination import (
    create_client, 
    AccessStrategy, 
    TransparentProxyHeader
)

client = create_client(instance="default", use_default_proxy=True)

dest = client.get_destination("my-onpremise-api")

# Set the user's JWT so the Transparent Proxy can forward identity
# to the on-premise system via Cloud Connector
dest.set_header(
    TransparentProxyHeader.AUTHORIZATION, 
    "Bearer <user-jwt-from-request>"
)
```

You must **manually set** the authorization header with the user's JWT.

---

## Agent Identity (Alternative)

For scenarios where the agent needs to authenticate using its **own identity** (instead of forwarding the user's identity), you can create and use an **agent identity**.

**Details**: [Agent User PoC How-To](https://github.tools.sap/AIAM/iam-for-agents/blob/main/Agent-User-PoC-How-To.md)

---

## Comparison: Internet vs On-Premise

| Aspect | Internet (OAuth2JWTBearer) | On-Premise (PrincipalPropagation) |
|--------|---------------------------|-----------------------------------|
| **Token Exchange** | Automatic by Destination Service | Manual header setting required |
| **Proxy Required** | No | Yes (Transparent Proxy) |
| **Use Case** | Cloud-to-cloud APIs | S/4HANA PCE, on-premise systems |
| **SDK API** | V2 Runtime API | V2 Runtime API + Transparent Proxy |
| **Min SDK Version** | Any | ≥1.4.4 |

---

## Related Concepts

- [[btp-destinations.md]] - Configuration objects storing connection details
- [[transparent-proxy.md]] - Required for on-premise principal propagation
- [[sap-ai-core.md]] - AI service that agents run on

---

**Why It Matters**: Principal propagation ensures downstream systems enforce the actual user's authorizations, not just the agent's service account permissions. Critical for compliance and security in enterprise scenarios.
