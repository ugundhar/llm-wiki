# Transparent Proxy

**Type**: Network Component  
**Domain**: SAP BTP, Connectivity  
**Source**: APP FND Toolkit 4 (§Using Destinations - Transparent Proxy)

---

## Definition

The **Transparent Proxy** routes agent requests through the connectivity proxy service to reach on-premise systems and private network resources. Required for destinations with `ProxyType: OnPremise`.

## SDK Transparent Proxy Support

The SDK provides built-in transparent proxy support, making it easier to route requests through the connectivity proxy.

### Configuration Options

**1. Client-Level Default** (uses `APPFND_CONHOS_TRANSP_PROXY` env var):
```python
# Enable proxy by default
client = create_client(instance="default", use_default_proxy=True)

# All get methods now return TransparentProxyDestination
dest = client.get_instance_destination("my-destination")
dest = client.get_subaccount_destination("my-destination", 
    access_strategy=AccessStrategy.PROVIDER_ONLY)
dest = client.get_destination("my-api")
```

**2. Explicit Configuration**:
```python
# Configure proxy after client creation
client = create_client(instance="default")
client.set_proxy()  # Uses APPFND_CONHOS_TRANSP_PROXY env var
```

**3. Per-Request Override**:
```python
# Enable per-request
client = create_client(instance="default")
dest = client.get_instance_destination("my-destination", proxy_enabled=True)
```

## TransparentProxyDestination Structure

```python
# TransparentProxyDestination includes:
# - url: "http://connectivity-proxy.my-namespace"
# - headers: {"X-destination-name": "my-destination"}
```

The SDK returns a pre-configured destination object with:
- **url**: Points to the connectivity proxy gateway
- **headers**: Contains `X-destination-name` header for destination routing

## Direct Gateway Access

Alternative approach - directly access the transparent proxy gateway:

```bash
# Using Transparent Proxy Example
curl appfnd-destination-proxy.app-fnd-managed \
  -H "X-destination-name: destination-name"
```

## How It Works

1. Agent calls SDK `get_destination()` with proxy enabled
2. SDK returns `TransparentProxyDestination` with proxy URL and headers
3. Agent makes HTTP request to proxy URL with `X-destination-name` header
4. Proxy service retrieves destination configuration
5. Proxy routes request through Cloud Connector to on-premise system
6. Response flows back through proxy to agent

## Supported APIs

- ✅ V1 Admin API: `get_instance_destination`, `get_subaccount_destination`
- ✅ V2 Runtime API: `get_destination` (supports automatic token retrieval for OAuth2)

## Important Notes

⚠️ **Cloud-Only**: Transparent proxy is **only available in cloud mode** (not in local development)

⚠️ **Automatic Configuration**: When using SDK proxy support, destination configuration is retrieved by the proxy service automatically

⚠️ **OAuth2 Support**: V2 Runtime API (`get_destination`) supports proxy with automatic token retrieval for OAuth2 destinations

## Use Cases

- Accessing on-premise SAP S/4HANA systems
- Connecting to private network resources
- Routing through Cloud Connector for security
- [[principal-propagation.md|Principal propagation]] to on-premise systems

## Related Concepts

- [[btp-destinations.md]] - Configuration objects for external service connections
- [[principal-propagation.md]] - Forwarding user identity (requires transparent proxy for on-premise)
- [[cloud-connector.md]] - Connects BTP to on-premise systems

---

**Why It Matters**: Transparent proxy enables secure connectivity between cloud-based agents and on-premise enterprise systems without exposing those systems directly to the internet.
