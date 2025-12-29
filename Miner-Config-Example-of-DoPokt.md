Take this as what is AN EXAMPLE, do not expect it be perfect. Review the schema and example, ask question on Discord.

```yaml
# Pocket RelayMiner Miner Configuration - PRODUCTION (Mainnet)
# This is the MINER component (stateful claim/proof submitter with leader election).

# ==============================================================================
# Redis Configuration (REQUIRED)
# ==============================================================================
redis:
  url: "redis://redis-standalone.redis.svc.cluster.local:6379/0"

  # Consumer name (auto-generated from hostname if not set)
  consumer_name: ""

  # Timeouts
  claim_idle_timeout_ms: 60000  # Reclaim idle messages after 60s (crashed consumer recovery)

  # Connection pool settings
  # Formula: pool_size = numSuppliers + 20 overhead
  # Configured for 1k suppliers: 1000 + 100 buffer = 1100
  pool_size: 1100
  min_idle_conns: 200
  pool_timeout_seconds: 4
  conn_max_idle_time_seconds: 300

# ==============================================================================
# Pocket Blockchain Connection (REQUIRED)
# ==============================================================================
pocket_node:
  query_node_rpc_url: "http://sauron.mainnet.svc.cluster.local:8081"
  query_node_grpc_url: "sauron.mainnet.svc.cluster.local:8082"
  grpc_insecure: true
  query_timeout_seconds: 10

# ==============================================================================
# Supplier Keys Configuration (REQUIRED)
# ==============================================================================
keys:
  keys_file: "/keys/supplier-keys.yaml"
  
# ==============================================================================
# Transaction Configuration (Claim/Proof Submission)
# ==============================================================================
# Conservative (explicit gas limit):
#   gas_limit: 600000
#   simulate_gas: false
#
# Automatic gas estimation (recommended for production):
#   gas_limit: 0
#   gas_adjustment: 1.7  # 70% safety margin
#
# Aggressive gas estimation (lower safety margin):
#   gas_limit: 0
#   gas_adjustment: 1.2  # 20% safety margin
transaction:
  gas_limit: 0
  gas_price: "0.000001upokt"
  gas_adjustment: 1.3  
  
default_service_factor: 0.05

# ==============================================================================
# Block Time Configuration
# ==============================================================================
block_time_seconds: 30  # Mainnet uses 30s blocks

block_health_monitor:
  enabled: true
  slowness_threshold: 2  # Alert if blocks > 45s

# ==============================================================================
# Balance and Stake Monitoring
# ==============================================================================
balance_monitor:
  enabled: true
  check_interval_seconds: 300
  balance_threshold_upokt: 10000

  # Stake health - alert based on missed proofs remaining until auto-unstake
  stake_warning_proof_threshold: 10   # Warn when < 10 missed proofs remaining
  stake_critical_proof_threshold: 3   # Critical when < 3 missed proofs remaining

# ==============================================================================
# Session Lifecycle Configuration
# ==============================================================================
session_lifecycle:
  max_concurrent_transitions: 60
  stream_discovery_interval_seconds: 1 # this should not affect - deprecated

# ==============================================================================
# Leader Election Configuration (HA Deployments)
# ==============================================================================
leader_election:
  leader_ttl_seconds: 30
  heartbeat_rate_seconds: 10

# ==============================================================================
# Processing Configuration
# ==============================================================================
deduplication_ttl_blocks: 10
batch_size: 1000
ack_batch_size: 50
hot_reload_enabled: true
cache_ttl: "24h"

# Pre-discovered applications (optional)
known_applications:
  # akash
  - pokt1clr8ds8n4wzdjj072pf77xcc9r2u2sx5ng4vdl
  # arb-one
  - pokt1mah7e8zyqs0p60qvwdydc7kaej5sm3sjs7um0a
  # arb-sepolia-testnet
  - pokt165uqhq43j7xqjnlv53kzsfjn55kecpg4ejyfns
  # atomone
  - pokt1vllag3vxelrj3a6sej3fvegdfp83rxyuqqyw9d
  # avax
  - pokt1jz6hcaz3pjrshw9atqelktuzf8zkklqr0jj2mn
  # avax-dfk
  - pokt10kp9w9pqljddhnu0g3gzv78kf5x03j59mpz8r8
  # base
  - pokt1sflq0twpgkch8sehp2cek97qsh5ew30haevnp8
  # base-sepolia-testnet 
  - pokt1h4fyphdtwmuclzv2v3djac854vu4mr3xml68xl
  # bera 
  - pokt1plxqkv8wacr3f003ldxwrhw7fvaz7axpppza7l
  # blast
  - pokt1f9sdjcmkel8jlwe8nqqha9tjpt2xtujmwkzuf2
  # boba 
  - pokt19y6magazg2aszyhh70946zu2u369zn0wr6cc2z
  # bsc 
  - pokt1pf3wvd7v5g5qk56j37uqqsq8t8vnhms5zghpfm
  # celo 
  - pokt1p0xj5903qjkgu3z02zv3kyhysnhemrhl39sf9g
  # cheqd 
  - pokt18ynk93780dsuvw7w7sjvd3qhxyekxdc003ws89
  # chihuahua 
  - pokt1rkuf37suddnmkpqu9h6qcm6sv9qas2j4q8ygy3
  # eth 
  - pokt185tgfw9lxyuznh9rz89556l4p8dshdkjd5283d
  # eth-holesky-testnet 
  - pokt10gllyfzmpnducmu5gmrw0gkqjakzuekwh7pkvw
  # eth-sepolia-testnet 
  - pokt1r9d46y7mmxcp5vcymk678j5grgvyaadht7lpzy
  # fantom 
  - pokt1zddhap9wxrhje3w5f6jqg8y6nqu3892rc6dsvk
  # fetch 
  - pokt1qfa4mw0gnz5z7h7qjh6e70n0rlh5u6kjlud8uq
  # fraxtal 
  - pokt1l6hsp6vz8q3ezwxu5al6p625dng62hx2mnur5l
  # fuse 
  - pokt1xqaeh4zg6tnqzz0elzt4ka2yua2p29wa660yhj
  # giwa-sepolia-testnet 
  - pokt1nh89hmsztcsghkumcnqwu7zepxdw9m8kcp20cv
  # gnosis 
  - pokt1tc3djktgtf5zfhjtcl8rek8hl4fe3srgznk080
  # harmony 
  - pokt14ppfp3zf7hfashh7339lp3prykt8pla2vm335y
  # hyperliquid 
  - pokt1dy7w4ne4z8tnqcrw45u8cm86t3hvuqu3q7wr7m
  # ink 
  - pokt10yx6pzshqavuqv246hk35vpj6smj9as48jfz37
  # iotex 
  - pokt17w6jtw7q02398afx7urfgma3mwv5wtw9nm7a48
  # jackal 
  - pokt1xezjt6pu270qqltkjcdln6yvreqdndj759u5ge
  # juno 
  - pokt1cc5uu5srj3y795z8kmtpxtc5jn92hu4jspl02u
  # kaia 
  - pokt1f6kfcya0fwnsp4f2yl7a2jd2cs34ryujqg4e43
  # kava 
  - pokt1kfy3sq7c9mq9zc5ydhxjjd9nr8z5hkf0helr76
  # linea 
  - pokt1y34stz2tyv9p708w7rkwgk260mh8zve2pk8mq2
  # mantle 
  - pokt193ze5pfrqxfpathc5dvse77x9nx6dg479ml04g
  # metis 
  - pokt1q6e98skv3gf8rzktpukrhdytxj423h7fw0tltj
  # moonbeam 
  - pokt1r23gqd6j5y5zd3h50wxrh7grcc2lvznhhqdrhc
  # moonriver 
  - pokt1muxt0xcv8kyt42ueal04vwkn6yjynln4ys30td
  # near 
  - pokt1vvwzl7lru3w4v4mx7rsljttky5yej2x872naeg
  # oasys 
  - pokt1kyfjlk3m5asqfzhs0hmqfvk2t3c2ewzzvvc4ga
  # op 
  - pokt19xeme2s0756y7j5gpwa2sy5wg7pw6n5wjxegxa
  # op-sepolia-testnet 
  - pokt1vmm5n6nhes97wels7ghnwnnr8cfkpsxasa7aj3
  # opbnb 
  - pokt1r5ru40u25yk076h2ap9aelyvh9e5p0snh0zlez
  # osmosis 
  - pokt1na0axuvhfxgnan44dhx0z6vs2497p6wdddqa4h
  # persistence 
  - pokt163xsceep0g62lydsmmxauqey0mpd4t5vvs7f5h
  # pocket 
  - pokt1c4n0dggdpwj5stslst8x2e567qcm50wyntlym5
  # poly 
  - pokt1hufj6cdgu83dluput6klhmh54vtrgtl3drttva
  # poly-amoy-testnet 
  - pokt14tg8v3hns5tjefnmqs9u98jqjp6mw6wmwwmuh2
  # poly-zkevm 
  - pokt1lnn36w4qqmdkjzettk9ur4z6dlk980pqz4yz85
  # radix 
  - pokt1zkazzm2qqehz3srhn3m087kqvwkf7u3jmqfrhy
  # scroll 
  - pokt1mnksy95vxs9q2d2ltknxtp8lrldg9ze99l2484
  # sei 
  - pokt17p3dhr5hs7f2pckh5ke38z87k8uu3cshvf0w98
  # seda 
  - pokt19gmy9xqm2e2elsmafs07qnwry64avrp9jvu3ew
  # shentu 
  - pokt10gzpmu48s579aa4j2mjc3zpdh8zsymta6n3khv
  # solana 
  - pokt1xd8jrccxtlzs8svrmg6gukn7umln7c2ww327xx
  # sonic 
  - pokt17ft6k8g5w8qzp69243x7xdny87u6kqxtzymkp2
  # stargaze 
  - pokt12ufw600ue7gkv6nnm4xu7asxu664unlukzy74u
  # sui 
  - pokt19qd4zcvjvrrtc02lttz24pwdeqejyulja5hh5g
  # taiko 
  - pokt1gqm2u07aw4s9rgw6xcr8nlewrtqjp22qd2t63u
  # tron 
  - pokt1vnd8yuudjrfhpmt222rcjwha4zfyy4xy6adwfm
  # unichain 
  - pokt1deuzszpnen6rd9lvc8c5yflsvmjeclgvz55ryu
  # xrplevm 
  - pokt1gwxwgvlxlzk3ex59cx7lsswyvplf0rfhunxjhy
  # xrplevm-testnet 
  - pokt1alpg8glk3gxvrj554sugqnt9d88gqc43hvdzff
  # zklink-nova 
  - pokt17m9t940fcq3gf70rldwzatax0szunck0x7srdg
  # zksync-era 
  - pokt1lp90s0ra44fpmk2eqp73x6wqgvrwhc57qhwrdk

# ==============================================================================
# Observability Configuration
# ==============================================================================
metrics:
  enabled: true
  addr: ":9090"

pprof:
  enabled: true
  addr: "0.0.0.0:6060"

logging:
  level: "debug"
  format: "json"
  output: "stdout"
  async: true
  async_buffer_size: 100000
```