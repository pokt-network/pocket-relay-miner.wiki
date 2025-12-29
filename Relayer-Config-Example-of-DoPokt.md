Take this as what is AN EXAMPLE, do not expect it be perfect. Review the schema and example, ask question on Discord.

```yaml
# Pocket RelayMiner Relayer Configuration - PRODUCTION (Mainnet)
# This is the RELAYER component (stateless HTTP/WebSocket/gRPC/Streaming proxy).

listen_addr: "0.0.0.0:8080"

# ==============================================================================
# Redis Configuration (REQUIRED)
# ==============================================================================
redis:
  url: "redis://redis-standalone.redis.svc.cluster.local:6379/0"

  # Connection pool settings
  pool_size: 320
  min_idle_conns: 80
  pool_timeout_seconds: 4
  conn_max_idle_time_seconds: 300

# ==============================================================================
# Pocket Blockchain Connection (REQUIRED)
# ==============================================================================
pocket_node:
  query_node_rpc_url: "http://sauron.mainnet.svc.cluster.local:8081"
  query_node_grpc_url: "sauron.mainnet.svc.cluster.local:8082"
  grpc_insecure: true

# ==============================================================================
# Supplier Keys Configuration (REQUIRED)
# ==============================================================================
keys:
  keys_file: "/keys/supplier-keys.yaml"

# ==============================================================================
# Validation and Request Defaults
# ==============================================================================
default_validation_mode: eager
default_request_timeout_seconds: 10
default_max_body_size_bytes: 104857600  # 100MB
# ==============================================================================
# Observability Configuration
# ==============================================================================
metrics:
  enabled: true
  addr: "0.0.0.0:9090"

pprof:
  enabled: true
  addr: "0.0.0.0:6060"

health_check:
  enabled: true
  addr: "0.0.0.0:8081"

# ==============================================================================
# Relay Meter (Rate Limiting)
# ==============================================================================
relay_meter:
  enabled: true
  redis_key_prefix: "ha"
  fail_behavior: "open"
  cache_ttl: 24h

# ==============================================================================
# HTTP Transport Settings
# ==============================================================================
http_transport:
  max_idle_conns: 10000
  max_idle_conns_per_host: 2000
  max_conns_per_host: 10000
  idle_conn_timeout_seconds: 90
  dial_timeout_seconds: 5
  tls_handshake_timeout_seconds: 10
  response_header_timeout_seconds: 30
  expect_continue_timeout_seconds: 1
  tcp_keep_alive_seconds: 30
  disable_compression: true

# ==============================================================================
# HTTP Timeout Profiles
# ==============================================================================
timeout_profiles:
  fast:
    request_timeout_seconds: 30
    response_header_timeout_seconds: 30
    dial_timeout_seconds: 5
    tls_handshake_timeout_seconds: 10

# ==============================================================================
# Cache Warmup
# ==============================================================================
cache_warmup:
  enabled: true
  persist_discovered_apps: true
  warmup_concurrency: 10
  warmup_timeout_seconds: 5

# ==============================================================================
# Logging Configuration
# ==============================================================================
logging:
  level: "info"
  format: "json"
  output: "stdout"

# ==============================================================================
# Service Configurations
# ==============================================================================
services:
  base:
    default_backend: jsonrpc
    timeout_profile: fast
    backends:
      jsonrpc:
        url: "http://base-example.com"
      websocket:
        url: "ws://base-poktscan-ws.example.com"

  arb-one:
    default_backend: jsonrpc
    timeout_profile: fast
    backends:
      jsonrpc:
        url: "http://arb-example.com"
```